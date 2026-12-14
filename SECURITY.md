# Security Policy

## Supported Versions

Only the latest revision (`HEAD`) on the `main` branch is actively maintained. Older snapshots and archived KiCad backup zips are provided for historical reference only.

## Reporting a Vulnerability

Please **do not** open a public issue for security vulnerabilities.

Report privately via GitHub: **Security → Report a vulnerability** (Private Vulnerability Reporting) on this repository. Include:

- Affected commit or design revision
- Reproduction steps or technical details
- Impact assessment (confidentiality / integrity / availability)

You can expect an initial acknowledgement within 7 days. Confirmed issues will be addressed on a priority basis and credited in the release notes (unless you prefer anonymity).

## Scope Notes

- **Secrets & firmware credentials:** Never commit secrets (`.env`, Wi-Fi SSIDs/passwords, API keys, or certificates) when contributing firmware or tooling for the ESP32 Wi-Fi variant. If a secret is committed, rotate it immediately — removing it from git history alone is not sufficient.
- **Workstation metadata:** Do not commit KiCad lock files (`*.lck`, `~*.lck`), local project state (`*.kicad_prl`), or footprint caches (`fp-info-cache`), which can expose local hostnames, usernames, or filesystem paths.
- **Hardware & electrical safety:** This policy covers repository and software/firmware security issues. For electrical safety considerations when assembling or testing a 16-cell series battery emulator, see the Safety section in [`README.md`](README.md).
