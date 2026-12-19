# CRC Loader

**Proprietary admin system for Roblox** — ranks, commands, security, transfer and anti-cheat.

> © 2026 CyberRealm Creators. All Rights Reserved.
> License: [Proprietary](LICENSE) — see `LICENSE` before use.

---

## Features

- **Ranks** — Moderators / Admins / HeadAdmins / Creators, user/ID/group lists, auto-rank for owner/group owner, Studio auto-creator.
- **Commands** — `help`, `whoami`, `speed`, `jump`, `heal`, `respawn`, `kick`, `to`, `bring`, `freeze`, `announce`, `shutdown`; hierarchy targets, rate-limit, trust hooks, `CommandExecuted` / `CommandDenied` events.
- **Security** — panel password, attempt limit, lockout, `RequireForChat`; API `SetPassword / Lock / Unlock / LockAll / IsEnabled / IsUnlocked`.
- **Transfer** — activation codes for copies in foreign places, Discord webhook, DataStore `CRC_Transfer_v1`, chat `:activate CODE` / `:code CODE`.
- **AntiCheat** — disabled by default; when enabled: baseline scan, Speed/Jump/Teleport/Fly checks, client probe, trust window, `PunishMode`, `AnimationCheck` with allowed IDs.
- **Client UI** — new format `ScreenGui + ModuleScript`, TopbarPlus icon (F2).
- **Creator Confirmation License** — embedded `Node`, `CreatorUserIds`, `CreatorGroupIds`.

---

## API (short)

**Client:** `Print`, `Execute`, `Unlock/Activate`, `RefreshSession`, `GetSession`, `GetRank`, `IsAdmin`, `IsLocked`, `OnNotice`, `Help`, `Shared`.

**Server:** ranks/permissions, `RegisterCommand`, `ExecuteCommand`, `Notify/Broadcast/On`, `AntiCheat.*`, `Security.*`, `Transfer.*`, `CreatorConfirmed`.

---

## Setup

1. Place `CRC_Loader` into `ServerScriptService`.
2. Configure `Config.Settings` (ranks, password, webhook).
3. Publish / run in Studio.

---

## License

Proprietary — All Rights Reserved. See [LICENSE](LICENSE).
Unauthorized copying, distribution or bypass of technical measures is prohibited.
