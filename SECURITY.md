# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in `libpaymos` (`build2-paymos`), please disclose it responsibly by emailing **security@paymos.io**.

Please include:

- A clear description of the issue and potential impact.
- Minimal C++ inputs or build configuration details to reproduce the issue.
- The library version/commit, compiler version, `build2` toolchain version, and target platform (Linux, macOS, Windows MSVC/MinGW).

Do **not** open a public GitHub issue for undisclosed security vulnerabilities.

## Security Guarantees in This Library

- **Zero external runtime dependencies:** Self-contained FIPS 180-4 SHA-256, RFC 2104 HMAC-SHA256, RFC 4648 Base64, and constant-time comparison minimize supply-chain risk across all platforms.
- **Memory hygiene:** SHA-256 and HMAC-SHA256 states wipe key material and working buffers via volatile memory clearing on `Finalize()` and destruction.
- **Fail-closed webhook verification:** `paymos::VerifyWebhook` enforces strict `X-Webhook-Signature` parsing (`t={unix},v1={64-lower-hex}[,v1=...]`), non-short-circuiting constant-time digest comparison across primary and optional `previous_secret`, overflow-safe replay bounds (`max_age_seconds=300`, `max_future_skew_seconds=60`), and uniform failure reporting.
- **Secret handling:** Never hardcode live Paymos signing secrets (`sk_live_*`, `sk_test_*`), payout keys (`rk_live_*`), or webhook secrets (`whsec_*`) in source files or unencrypted logs. Pass diagnostic strings through `paymos::RedactSecrets` before writing to logs or telemetry sinks.
- **Strict input validation:** `SignRequest`, `CanonicalizeQuery`, `ValidateCheckoutUrl`, `BuildCreateInvoiceJson`, and `ParseProblemDetailsJson` reject control characters, newline injection, path traversal, and malformed payloads fail-closed.
