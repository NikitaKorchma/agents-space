# Security

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub: **Security → Report a vulnerability** on
[the repository](https://github.com/NikitaKorchma/agents-space/security/advisories/new). Do not
open a public issue. You will get an answer within a week; a fix is released as soon as it is
ready, and you are credited unless you prefer otherwise.

Only the latest release gets security fixes.

## How the app protects you

- The server listens on `127.0.0.1` only. A phone reaches it only through Tailscale, after you
  pair it; routes with credentials and private data refuse remote access.
- Secrets (API keys, integration tokens, database passwords) live in the macOS Keychain only.
- Agents get read-only access to your integrations and databases.
- The app is signed with Developer ID, uses the hardened runtime and is notarized by Apple.

## Updates

An update is installed only when both checks pass:

1. the downloaded archive matches its signature, made with the project's update key (minisign;
   the public key is built into the app);
2. the unpacked app is signed with Developer ID by the same team and has the same identifier as
   the installed one (`codesign -R`).

The installation waits until no agent is working, keeps the previous version and puts it back
if the new one cannot be installed or started.

**Rolling back** is possible only until the new version first opens: on its first start it may
migrate the database. Before every migration the app copies the database to
`~/Library/Application Support/agents-workplace/backups/before-migration-<time>.db` (kept 30
days). To go back after that, quit the app, install the previous DMG from GitHub Releases and
replace `agents-workplace.db` with that copy.
