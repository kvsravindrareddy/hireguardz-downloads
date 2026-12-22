# HireGuardz.ai Binary Downloads (`hireguardz-downloads`)

Public release artifact host for **HireGuardz.ai** candidate verification packages served via GitHub Releases CDN (`AGENT_CDN_BASE_URL`).

## What is hosted here
Only compiled, unsealed desktop installers (no source code, no credentials, no customer/session data) are published under tagged **GitHub Releases** (e.g. `v1.0.0`):

- `HireGuardz-Agent-macos-arm64.zip`
- `HireGuardz-Agent-macos-x64.zip`
- `HireGuardz-Agent-windows-x64.exe`
- `HireGuardz-Agent-windows-x64.zip`
- `HireGuardz-Agent-linux-x64`
- `HireGuardz-Agent-linux-x64.zip`
- `HireGuardz-Agent-linux-arm64`
- `HireGuardz-Agent-linux-arm64.zip`
- `SHA256SUMS.txt`

## Publishing a new release
From the private `hireguardz` source repository:

```bash
cd agent
npm run build:all
npm run export:releases
gh release create v1.0.0 dist/release/* --repo kvsravindrareddy/hireguardz-downloads --title "HireGuardz Agent v1.0.0" --notes-file dist/release/SHA256SUMS.txt
```

Then configure the backend deployment (`deployment/.env`):

```env
AGENT_CDN_BASE_URL=https://github.com/kvsravindrareddy/hireguardz-downloads/releases/download/v1.0.0
```
