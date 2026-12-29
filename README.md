# MessageBox (Patched for WoW 1.12 / Turtle WoW)

> A modern, messenger-style replacement for the WoW 1.12 whisper system, based on [tilare/MessageBox](https://github.com/tilare/MessageBox) (`v2.5`), hardened against missing assets and extended with optional client-mod integrations.

## Client Mods Used

| Mod | Purpose in this addon | API Used | Required? |
|---|---|---|---|
| **ClassicAPI** | Instant class, race, and sex resolution on incoming/outgoing whispers (including cross-faction & async GUID fallback); full localized class table at login; persistent name-to-class cache across reloads; silent `/who` queries without chat spam or friends-panel popups; 1-click URL/conversation clipboard copy & read-only fallback popup; native taskbar flash fallback; live addon RAM & always-on CPU metrics in `/mbox stats`; name autocomplete for starting whispers; smart Ignore/Unignore menu; Shift-Click item insertion into focused pop-out windows | `GetCurrentChatGUID`, `GetPlayerInfoByGUID`, `C_PlayerInfo.RequestLoadPlayerDataByGUID`, `C_PlayerCache`, `FillLocalizedClassList`, `C_FriendList.SendWhoQueryByName`, `C_FriendList.IsWhoQueryPending`, `C_FriendList.IsIgnored`, `C_AutoComplete.GetAutoCompleteResults`, `CopyToClipboard`, `EditBox:SetReadOnly`, `FlashClientIcon`, `UpdateAddOnMemoryUsage`, `GetAddOnMemoryUsage`, `C_AddOnProfiler.GetAddOnMetric`, `GetCurrentKeyBoardFocus`, `UnitGUID`, `CLASSIC_API_VERSION` | Optional |
| **UnitXP SP3** | Flash the Windows taskbar icon and optionally play a cooldown-gated OS sound on incoming whispers while the client is in the background (avoids duplicating UnitXP SP3 v94's built-in `UXP_NotifyFlash` / `UXP_NotifySound`) | `UnitXP("notify", "taskbarIcon")`, `UnitXP("notify", "systemSound", "SystemDefault")`, `UnitXP("version", "tag")`, `pcall(UnitXP, "nop", "nop")` | Optional |
| **Nampower** | Crash-save backup of conversations and settings; opt-in world chat bubbles for whispers; unit GUID lookup fallback; version display in `/mbox mods` | `WriteCustomFile`, `ReadCustomFile`, `CustomFileExists`, `NP_ChatBubblesWhisper`, `GetUnitGUID`, `GetNampowerVersion` | Optional (crash-save requires it) |
| **SuperWoW** | Mod detection and GUID lookup fallback for visible units when ClassicAPI/Nampower GUID helpers are absent | `SUPERWOW_VERSION`, `UnitExists(unit)` (2nd return) | Optional |
| **WeirdUtils** | Print the path to today's raw chat log via `/mbox log` | `GetWeirdUtilsVersion("logsessions")`, `GetChatLogPath` | Optional |
| **CNLocale** | Clipboard fallback for 1-click URL copy and `/mbox copy` when ClassicAPI `CopyToClipboard` is not installed | `UnitXP("CNLocale", "copy", text)` | Optional |

All client-mod integrations are optional and `pcall`-guarded: with no mods installed, the addon behaves like stock `MessageBox` and never drops a whisper if an optional API fails.

## Features

- **Whisper History & Contacts:** Stores per-character conversations (`MessageBoxDB`), unread counts, pinned contacts, contact search, and friend-list integration.
- **Messenger UI & Pop-outs:** Resizable main window, Modern and Classic themes, color picker, minimap badge, popup notifications, and cascading WIM-style detached pop-out windows.
- **Chat Tools:** Direct whisper sending, chat-edit whisper interception (`/w`, `/t`), conversation search with match highlighting, clickable item/spell/web links, and right-click context menu (invite, target, add friend, ignore, pin, pop out, delete).
- **Background `/who` Queue:** Automatically resolves unknown contacts' class, level, guild, and zone with GM filtering and Nampower crash-save recovery.

## What Was Added / Improved

- **Added:**
  - Instant contact class, race, and sex resolution via ClassicAPI (`GetCurrentChatGUID` / `GetPlayerInfoByGUID` / `C_PlayerInfo.RequestLoadPlayerDataByGUID` + `PLAYER_DATA_LOAD_RESULT` / `C_PlayerCache`) and visible unit inspection (`target`, `mouseover`, `party1..4`, `raid1..40` with zero table/string allocation in `TryVisibleUnit`), plus full localized class-token seeding via `FillLocalizedClassList` at login.
  - 1-click URL copy and `/mbox copy [name]` plain-text conversation copy via ClassicAPI `CopyToClipboard` (gracefully falls back to the stock Ctrl+C popup when absent).
  - Shift-Click item linking from bags and character sheet directly into focused detached pop-out windows (`GetCurrentKeyBoardFocus`).
  - Cross-faction-friendly chat header info showing `Race (M)/(F)` when level/guild are unavailable.
  - Adaptive AIMD `/who` throttle controller (`MessageBox.WHO_INTERVAL` / `WHO_TIMEOUT`, 10–150s interval, up to 45s timeout) plus ClassicAPI silent `/who` and friends-panel popup suppression.
  - Background taskbar flash via UnitXP SP3 or ClassicAPI `FlashClientIcon` fallback, plus cooldown-gated UnitXP OS sound alerts (`xpSoundCooldown`, default `2s`).
  - Opt-in Nampower whisper chat bubbles (`NP_ChatBubblesWhisper`, only reverted if set by this addon).
  - `/mbox stats` quick summary (conversation count, message count, cached players/classes/races/GMs, `/who` queue depth, and live Lua RAM usage when ClassicAPI profiling is present) and `/mbox trace` 200-line runtime diagnostic buffer.
- **Fixed:**
  - Nil-guarded `bellButton:GetNormalTexture()` (`UI.lua`) with stock icon fallback and probed `OpenSans.ttf` (`Core.lua`) with `Fonts\FRIZQT__.TTF` fallback when `img/` or `font/` assets are missing.
  - Prevented `UpdateContactList` and `UpdateChatHeader` from overwriting normalized `classUpper` tokens on non-English clients or wiping cached classes for offline friends; made contact search plain-text (`string.find(..., 1, true)`) so `[`, `(`, `%` no longer raise pattern errors.
  - Preserved `arg2` fallback in `OnHyperlinkClick` (main window and detached pop-outs) so Shift-Clicking non-item links (spells, enchants, quests) inserts them into the whisper input.
  - Added `UpdateHeader()` to detached pop-out windows, forced initial render on first message (`c.count == 1`), refreshed unread counts/scrollbar/header/display when re-opening a hidden pop-out, cleared open pop-outs and updated minimap badge + `crashSaveDirty` on conversation delete, and persisted dragged minimap button angle (`settings.minimapPos`).
  - Harvested late `/who` replies instead of discarding them, undoing timeout penalties and refreshing both `_fmtCache` and open detached window headers.
  - Trimmed leading/trailing whitespace in `/mbox` slash command parsing.

## Usage

- **Stock commands:** `/messagebox`, `/mb`, `/mbox` (toggle window), `/mbox queue`, `/mbox clear`, `/mbox stress <contacts> <messages>`
- **Added commands:**
  - `/mbox mods` — list detected client mods
  - `/mbox w <prefix>` — autocomplete a known Guild/Group/Friend/Nearby name (`C_AutoComplete`) and open its conversation (also works by pressing Enter in the Contact Search Box)
  - `/mbox stats` — show conversation, message, cache, `/who` queue, live RAM, and always-on CPU metrics (`C_AddOnProfiler`)
  - `/mbox who [status | <seconds> | auto | reset | skip | silent]` — inspect or tune `/who` throttling
  - `/mbox copy [url | <name>]` — toggle 1-click URL clipboard copy or copy a conversation to clipboard (ClassicAPI `CopyToClipboard`)
  - `/mbox xp [flash | sound | cd <seconds>]` — configure background taskbar flash (UnitXP SP3 / ClassicAPI) and UnitXP sound cooldown
  - `/mbox bubbles [on | off]` — toggle Nampower whisper chat bubbles
  - `/mbox log` — print today's WeirdUtils chat log path
  - `/mbox trace [on | off | echo | dump | clear]` — toggle or dump the runtime trace buffer
  - `/mbox help` — list added slash commands

> **Asset note:** Make sure the upstream `img/`, `font/`, and `sound/` folders are present alongside the `.lua` files for custom icons, fonts, and notification sounds; if missing, the addon falls back to stock Blizzard UI assets.

## Testing

Offline simulator tests live in `tests/` (see `TESTING.md`) and require a host Lua 5.2+ CLI (`cd tests && lua run_all.lua`). Live WoW 1.12 / Turtle WoW client testing is still required after updates.

## Credits & License

- **Original addon:** `tilr` / `tilare` — [github.com/tilare/MessageBox](https://github.com/tilare/MessageBox) (v2.5)
- **Compatibility layer, bug fixes & test suite:** `Compat.lua`, `Core.lua`/`UI.lua` patches, and `tests/`
- **License:** Same as upstream unless stated otherwise.
