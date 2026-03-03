# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

EasyClaw is an Electron desktop app wrapping OpenClaw (AI agent runtime). It's a pnpm monorepo (Turborepo) with apps (`desktop`, `panel`, `wecom-relay`), packages, and extensions. See `README.md` for full structure.

### Prerequisites

- **Node.js >= 24** (enforced in `engines`)
- **pnpm 10.6.2** (enforced in `packageManager`)
- Vendor OpenClaw runtime must be cloned and built before workspace install — see `scripts/setup-vendor.sh`

### Key commands

All standard commands are documented in `README.md` → Scripts section. Quick reference:

| Task | Command |
|---|---|
| Build all | `pnpm build` |
| Lint | `pnpm lint` |
| Test | `pnpm test` |
| Format check | `pnpm format` |
| Dev (full) | `pnpm dev` |
| Desktop only | `pnpm --filter @easyclaw/desktop dev` |
| Panel only | `pnpm --filter @easyclaw/panel dev` |

### Non-obvious caveats

- **Vendor setup**: The OpenClaw vendor at `vendor/openclaw/` is gitignored. It must be cloned and built via `scripts/setup-vendor.sh` before `pnpm install`. If missing, the gateway will not start.
- **Native module dual-ABI**: `better-sqlite3` is compiled for both Node.js and Electron ABIs via `scripts/rebuild-native.sh` (runs as postinstall). If you see `NODE_MODULE_VERSION` mismatch errors, run `bash scripts/rebuild-native.sh --force`.
- **Hardlink fix**: The postinstall also runs `scripts/fix-vendor-hardlinks.sh` to break pnpm hardlinks in vendor extensions that OpenClaw's security checks would reject.
- **Electron on headless Linux**: The desktop app requires a display. Use `DISPLAY=:1` (Xvfb is pre-configured in Cloud VMs). DBus errors in the Electron log (`Failed to call method: org.freedesktop.DBus.NameHasOwner`) are harmless on headless Linux.
- **Panel dev server**: Runs on port 5180 (Vite HMR). The Electron app serves the built panel on port 3210. In dev mode, set `PANEL_DEV_URL=http://localhost:5180` (the desktop dev script does this automatically).
- **`@easyclaw/updater` test**: One test (`getPlatformKey > returns 'mac' on darwin`) fails on Linux because the function only supports macOS/Windows. This is expected on Linux VMs.
- **pnpm build warnings**: The `@rolldown/binding-darwin-arm64` dependency is listed for macOS cross-compilation; it installs as a no-op on Linux. The `pnpm approve-builds` warning about `@discordjs/opus` can be ignored — it's handled by `pnpm.onlyBuiltDependencies` in root `package.json`.
