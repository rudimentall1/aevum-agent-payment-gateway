# AevumPay — Agent Instructions

- Read `README.md`, `docs/ARCHITECTURE.md`, gateway docs, and tests before changing payment, nonce, authorization, settlement, or reconciliation behavior.
- Preserve fail-closed authorization, exact signed-transaction-byte handling, nonce reservation/reuse invariants, and receipt-based confirmation.
- Keep the Verigate authorization boundary distinct from on-chain EIP-712 payment enforcement.
- The advisory structural scan is defined in `.github/workflows/architecture-audit.yml` and documented in `docs/ARCHITECTURE-QUALITY.md`.
- The pilot scans the Python gateway only. Solidity contracts are not scanned.
- Treat findings as review prompts; do not refactor transaction or settlement flows mechanically to silence diagnostics.
- Do not add a blanket allowlist or use `--update-allow` without a reviewed and documented exception.
- This scan is not a security or contract audit and does not replace pytest, PostgreSQL integration tests, Foundry tests, or live network verification.
