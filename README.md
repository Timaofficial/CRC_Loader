# CRC Loader

**Proprietary admin system for Roblox** — ranks, commands, security, transfer, Open Cloud and server-side Explorer.

> © 2026 CyberRealm Creators. All Rights Reserved.
> License: [Proprietary](LICENSE) — see `LICENSE` before use.
> Repository: https://github.com/Timaofficial/CRC_Loader

---

## Features

- **Ranks** — Moderators 100, Admins 200, HeadAdmins 300, Creators 900, built-in Root 1000 (owner/group owner only, not listed in `Ranks`, not grantable via `Users`; any rank ≥1000 is replaced by Root). Group ranks via `GetRankInGroup`, auto-rank for owner/group owner, StudioAutoCreator.
- **Commands** — `help`, `whoami`, `creator`, `speed`, `jump`, `heal`, `respawn`, `kick`, `to`, `bring`, `freeze`, `dex`, `announce`, `shutdown`; hierarchy targets, rate-limit, trust hooks, `CommandExecuted` / `CommandDenied` events.
- **Security** — password protection, attempt limit, lockout, `RequireForChat`; API `SetPassword / Lock / Unlock / LockAll / IsEnabled / IsUnlocked`.
- **Transfer** — activation codes for copies in foreign places, Discord webhook (encrypted in `Vault`), unified `Store`, chat `:activate CODE` / `:code CODE`.
- **TestGuard** — Studio playtest code guard from `Store`, printed to Output, unlocked via `:testcode CODE` or `_G.CRC.TestGuard.Unlock`; inactive in published games.
- **Open Cloud** — API key via Creator Hub Secrets (`HttpService:GetSecret`), `x-api-key` sent on the server only; scopes `group:read` / `group:write`; commands `cloud`, `clouduser`, `cloudusergroups`, `cloudgroup`, `cloudroles`, `cloudmember` (100+), `setrole` (300+); `ResolveRole` / `SetRole`, pagination, Extensions.
- **ServerNewDex** — `dex` command (300+), server DataModel mirror, Explorer `View: Client` / `View: Server`, Script Viewer with `CodeCache`.
- **Client UI** — `ScreenGui + ModuleScript` format; built-in Panel, Console (command bar with prefix autocomplete), Topbar (TopbarPlus icon, live player counter); hotkeys `ToggleKey` (F2) and `ConsoleKey` (F3).
- **MainModule package** — `Loader` loads the published MainModule (asset `97351371812135`) first; `MODULE_ID = 0` switches to local dev mode; `PackageBump` updates the build stamp for publishing.
- **Unified Store** — one encrypted DataStore (`CRC_Core_v1`) with migration and cleanup of previous names.
- **Creator Confirmation License** — embedded `Node`, `CreatorUserIds`, `CreatorGroupIds`.

---

## Setup

1. Place `CRC_Loader` into `ServerScriptService`.
2. Configure `Config.Settings` (ranks, password, storage, transfer).
3. For Open Cloud: add the API key as a Secret in Creator Hub (`CRC_OpenCloud_ApiKey` or `OpenCloud.SecretName`), enable `Allow HTTP Requests`.
4. Publish the MainModule package (asset `97351371812135`) so `Loader` can load it.
5. Publish / run in Studio.

---

## API (short)

**Client:** `Print`, `Execute`, `Unlock/Activate`, `RefreshSession`, `GetSession`, `GetRank`, `IsAdmin`, `IsLocked`, `OnNotice`, `OnShutdown`, `Help`, `Shared`.

**Server:** ranks/permissions, `RegisterCommand`, `ExecuteCommand`, `Notify/Broadcast/On`, `Cloud.*`, `Security.*`, `Transfer.*`, `TestGuard.*`, `CreatorConfirmed`.

---

## License

Proprietary — All Rights Reserved. See [LICENSE](LICENSE).
Unauthorized copying, distribution or bypass of technical measures is prohibited.
