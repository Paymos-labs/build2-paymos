# `libpaymos` — Paymos C++17 SDK for `build2`

Zero-dependency C++17 `build2` library package (`libpaymos`) for [Paymos](https://paymos.io) crypto payment signing, webhook verification, invoice payload building, RFC 9457 `ProblemDetails` parsing/building, secret redaction, and domain catalog validation.

Compiles cleanly with the C++17 standard library only — zero external runtime dependencies — across Linux (GCC, Clang), macOS (Apple Clang), and Windows (MSVC, MinGW), supporting both static and shared libraries (including automatic Windows DLL symbol export) as well as `-fno-exceptions -fno-rtti`.

## Features

- **Zero third-party runtime dependencies:** Pure C++17 standard library only — no OpenSSL, no libcurl, no external JSON libraries.
- **Self-contained cryptography:** FIPS 180-4 SHA-256, RFC 2104 HMAC-SHA256, RFC 4648 Base64, constant-time byte comparison, and volatile key-material wiping on finalization and destruction.
- **Canonical Paymos wire contract:**
  - Single shared Merchant API host: `https://api.paymos.io` for both Production (`pk_live_*` / `rk_live_*`) and Sandbox (`pk_test_*` / `rk_test_*`).
  - Request signing (`Authorization: HMAC-SHA256 {api_key}:{base64}` + `X-Request-Timestamp: {unix}`) with RFC 3986 query canonicalization and empty-body hash semantics (`""` when the request body is empty).
  - Fail-closed `X-Webhook-Signature` verification (`t={unix},v1={64-lower-hex}[,v1=...]`) with constant-time comparison, asymmetric replay protection (`max_age_seconds=300`, `max_future_skew_seconds=60`), and optional `previous_secret` zero-downtime key rotation.
- **Canonical Paymos domain catalog:**
  - Exact 9 `InvoiceStatus` states (`awaiting_client`, `awaiting_payment`, `confirming`, `underpaid_waiting`, `paid`, `paid_over`, `underpaid`, `expired`, `cancelled`).
  - Strict separation between the **4 stablecoins** (`USDT`, `USDC`, `USD1`, `DAI` — 2 invoice decimal places) and **gold-backed `XAUT`** (6 invoice decimal places).
  - **13 mainnet deposit networks** and **11 withdrawal networks** (`NEAR` and `SUI` are deposit-only).
  - Exact **45 ISO 4217 fiat currencies** and minor units (`0` for `JPY`, `KRW`, `VND`, `CLP`; `3` for `BHD`, `KWD`; `2` for the remaining 39).
- **Defensive utilities:**
  - Strict Hosted Checkout URL builder and validator (`https://checkout.paymos.io/invoice/{id}` and `https://pay.paymos.io/i/{id}`).
  - Safe RFC 8259 JSON escaping and `POST /v1/invoices` payload builder (supports optional line-item `products`).
  - Linear-time `O(N)` `RedactSecrets` log scrubber (zero regex backtracking).
  - Zero-dependency RFC 9457 `ProblemDetails` builder, strict parser, and single-line formatter.

## About Paymos

[Paymos](https://paymos.io) is a **custodial** crypto payment processor with unified double-entry merchant balances per asset:

- **Incoming processing fee:** **1.0%** standard per settled incoming transfer (floored/rounded down; configurable 0–100% payer pass-through), reduced down to **0.3%** on request for high-volume merchants (see [Paymos Pricing](https://paymos.io/pricing)).
- **Withdrawals:** **0%** Paymos withdrawal commission (disclosed subsidised network fee only).
- **Supported assets:** **4 stablecoins (`USDT`, `USDC`, `USD1`, `DAI`) and gold-backed `XAUT`**.
- **Networks:** 13 mainnet deposit networks (`TRC20`, `ERC20`, `BEP20`, `POLYGON`, `ARBITRUM`, `OPTIMISM`, `BASE`, `TON`, `AVAX`, `SOL`, `NEAR`, `SUI`, `PLASMA`) and 11 withdrawal networks (`NEAR` and `SUI` are deposit-only).

## Usage

Add `libpaymos` to your project's `manifest`, adjusting the version constraint as appropriate:

```
depends: libpaymos ^1.0.0
```

Import the library in your `buildfile`:

```
import libs = libpaymos%lib{paymos}

exe{my-service}: {hxx cxx}{**} $libs
```

Include the header in your C++17 source files:

```cpp
#include <libpaymos/Paymos.h>
```

## Importable Targets

This package provides the following importable target:

```
lib{paymos}
```

- `lib{paymos}` builds as static (`liba{paymos}`) and/or shared (`libs{paymos}`) according to your `build2` configuration (`config.bin.lib`). On Windows MSVC, DLL symbols are exported automatically via `def{paymos}`; on MinGW, symbols are exported with `-Wl,--export-all-symbols`.

## Quick Start

### 1. Build an Invoice Payload & Sign a Request (`https://api.paymos.io`)

```cpp
#include <libpaymos/Paymos.h>

paymos::CreateInvoiceRequest req;
req.project_id = "prj_1";
req.amount = "47.00";
req.currency = "USD";
req.external_order_id = "order-001";
req.products.push_back({"Studio Pro", "One-month access", 2, "24.50"});

std::string body, err;
if (!paymos::BuildCreateInvoiceJson(req, body, err)) {
    // handle validation error
}

paymos::SignedHeaders headers;
if (paymos::SignRequest("POST", paymos::kPathInvoices, "", body,
                        unix_now, api_key, api_secret, headers, err)) {
    // Send HTTP POST to https://api.paymos.io/v1/invoices with:
    //   Authorization:       headers.authorization
    //   X-Request-Timestamp: headers.request_timestamp
    //   Content-Type:        application/json
}
```

When `body` is empty (`""`, e.g. `GET /v1/time` or `POST /v1/invoices/{id}/cancel`), the canonical signing string `{timestamp}\n{UPPERCASE_METHOD}\n{path}\n{query}\n{body_hash}` uses the empty string `""` for `body_hash` (never `sha256("")`).

### 2. Verify Incoming Webhooks (`X-Webhook-Signature`)

```cpp
#include <libpaymos/Paymos.h>

paymos::WebhookVerifyOptions opts;
opts.now_timestamp = unix_now;
opts.max_age_seconds = paymos::kDefaultWebhookMaxAgeSeconds;             // 300s
opts.max_future_skew_seconds = paymos::kDefaultWebhookMaxFutureSkewSeconds; // 60s
opts.previous_secret = previous_webhook_secret; // optional zero-downtime rotation

if (!paymos::VerifyWebhook(raw_body, x_webhook_signature, active_webhook_secret, opts)) {
    paymos::ProblemDetails problem;
    problem.title = "Unauthorized";
    problem.status = 401;
    problem.detail = "Invalid webhook signature.";
    problem.code = "invalid_webhook_signature";
    // Return HTTP 401 with Content-Type: application/problem+json; charset=utf-8
    const std::string response_json = paymos::BuildProblemDetailsJson(problem);
}
```

### 3. Validate Hosted Checkout URLs, Statuses, Assets, Networks & Currencies

```cpp
#include <libpaymos/Paymos.h>

if (auto invoice_id = paymos::ExtractCheckoutInvoiceId(payment_url)) {
    // Verified https://checkout.paymos.io/invoice/{id} or https://pay.paymos.io/i/{id}
}

paymos::IsStablecoin("USDT");        // true  (AssetDecimals -> 2)
paymos::IsGoldBackedAsset("XAUT");   // true  (AssetCategory::GoldBacked, AssetDecimals -> 6)
paymos::IsDepositNetwork("NEAR");    // true
paymos::IsWithdrawalNetwork("NEAR"); // false (NEAR and SUI are deposit-only)
paymos::FiatMinorUnits("JPY");       // 0
paymos::FiatMinorUnits("KWD");       // 3
paymos::FiatMinorUnits("USD");       // 2
```

### 4. Parse RFC 9457 `ProblemDetails` & Redact Logs

```cpp
#include <libpaymos/Paymos.h>

paymos::ProblemDetails problem;
if (paymos::ParseProblemDetailsJson(http_response_body, http_status, problem)) {
    // Parsed text fields are automatically redacted and stripped of ANSI/control bytes
    const std::string safe_log = paymos::FormatProblemDetails(problem);
}

const std::string safe_line = paymos::RedactSecrets(raw_debug_message);
```

## Supported Currencies & Networks

- **5 Supported Assets:** 4 stablecoins (`USDT`, `USDC`, `USD1`, `DAI` — 2 decimals) and gold-backed `XAUT` (6 decimals).
- **13 Deposit Networks:** `TRC20`, `ERC20`, `BEP20`, `POLYGON`, `ARBITRUM`, `OPTIMISM`, `BASE`, `TON`, `AVAX`, `SOL`, `NEAR`, `SUI`, `PLASMA`.
- **11 Withdrawal Networks:** Same set excluding deposit-only `NEAR` and `SUI`.
- **45 ISO 4217 Fiat Currencies:**
  - **0 decimals (4):** `JPY`, `KRW`, `VND`, `CLP`
  - **3 decimals (2):** `BHD`, `KWD`
  - **2 decimals (39):** `AED`, `ARS`, `AUD`, `BDT`, `BMD`, `BRL`, `CAD`, `CHF`, `CNY`, `CZK`, `DKK`, `EUR`, `GBP`, `GEL`, `HKD`, `HUF`, `IDR`, `ILS`, `INR`, `LKR`, `MMK`, `MXN`, `MYR`, `NGN`, `NOK`, `NZD`, `PHP`, `PKR`, `PLN`, `RUB`, `SAR`, `SEK`, `SGD`, `THB`, `TRY`, `TWD`, `UAH`, `USD`, `ZAR`

## Building & Testing

```bash
# Configure, build, and test with GCC
bdep init -C ../build-gcc @gcc cc config.cxx=g++
b
b test

# Configure, build, and test with Clang
bdep init -C ../build-clang @clang cc config.cxx=clang++
bdep update @clang
bdep test @clang

# Create source distribution archive
b dist config.dist.root=../dist config.dist.archives=tar.gz
```

## Documentation & Links

- [Paymos](https://paymos.io)
- [Pricing](https://paymos.io/pricing)
- [API Overview](https://paymos.io/docs/overview)
- [Server SDKs](https://paymos.io/docs/server-sdks)
- [Webhooks Overview](https://paymos.io/docs/webhooks)
- [Webhook Verification Guide](https://paymos.io/docs/webhooks/verify)
- [Supported Currencies & Networks](https://paymos.io/docs/supported-currencies)
- [Testing & Sandbox](https://paymos.io/docs/testing)
- [API Error Codes](https://paymos.io/docs/errors/codes)

## Security & License

- Security disclosures: see [SECURITY.md](SECURITY.md) (`security@paymos.io`).
- License: [MIT](LICENSE) — Copyright (c) 2026 Paymos Labs.
