# FSOCIETY-SERVICE-BOT

**FSOCIETY SERVICE BOT** is a Steam tool for managing multiple accounts, boosting hours, activating CD keys, and running Steam Community tasks


Download: **[FSOCIETY SERVICE BOT v2.1.0.0](https://github.com/verdammnis/FSOCIETY-SERVICE-BOT/releases)**


Requirements: Windows 10/11 (x64) + [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.34-windows-x64-installer)

The old version (`v1.2.0.0`) stopped working after Valve changed Steam login, `.sentry` files, XML game lists, and CS:GO GC. This release (`v2.1.0.0`) restores the app and updates it to work with current Steam

## Changes in v2.1.0.0

### Restored
- Bulk account import (`Add multiple accounts via text file`, `login:password` per line)
- `Search by login` and `Search by game name` filters in the Games tab
- `Boosting limit in hours (0 - unlimited)` option in Account settings
- `Keep / Edit / Delete` prompt on invalid password across all modes (with reconnect on `Edit`)
- Original animated glitch header logo (`header.gif`)

### Added
- Live updates for all Hour Booster account settings (`Ignore`, `Show online status`, `Restart games every 3 hours`, `Custom non-Steam game`, `Boosting limit`) without restarting the session, logged in a single line
- Confirmation dialog when starting a single account session if `Ignore this account` is enabled

### Fixed
- `online for` timer wrapping after 24 hours: previously it formatted hours modulo 24, so a session past 24h reset back to `0 h`; now displays days properly (e.g. `1 d 4 h 17 min`)
- `ServiceUnavailable` reconnect race in Hour Booster: previously `OnLoggedOn` scheduled a 1-minute reconnect while `OnDisconnected` already reconnected earlier, which caused the old timer to kick a working session a minute later. Reconnect backoff is now handled inside `OnDisconnected` with generation checks so stale timers can't interrupt an active session
- Progress bar now works properly across `Community Tasks`, `CD Keys`, `Account Checker`, `Launch List`, and `Hour Booster`
- Blocked `Reload data` while tasks or Hour Booster are running so active sessions don't desync
- Accounts table state: legacy `Valid` accounts without a saved token reset to `Unknown` on load, duplicate logins get cleaned up, `Status` / `Token` / `Guard` reset after editing credentials, `Connected` tracks parallel sessions accurately, `Last activity` updates right after login, and lookups use exact login matching
- Hour Booster `Last session` / `Total` timers: `Last session` resets only after login, only actually launched games (up to 32) are counted, counting pauses during the 5-minute restart break, and list selection is preserved on refresh
- Account picker (`frmList`): fixed initial `Used accounts [0]` counter, kept `Unused` / `Used` headers, and fixed moving items back and forth
- Event Log now shows game names instead of AppIDs when launching games (also fixed log line coloring and removed the duplicate delete entry)

## Changes in v2.0.0.0

- Ported to **.NET 8** + **SteamKit2 3.5.0**
- Replaced old `LoginKey` / `.sentry` login with new Steam auth (`RefreshToken`, `GuardData`, Steam Guard mobile confirmation, 2FA and Email codes)
- Updated Steam Community web auth to JWT `steamLoginSecure` cookies
- Replaced broken `?xml=1` games list with `Player.GetOwnedGames#1`
- Replaced old CD key activation with `Store.RegisterCDKey#1`
- Fixed Community Tasks (`Join group`, `Comment profile`, `Comment / Rate up / Favorite sharedfile`) and added full Steam link support
- Fixed Hour Booster bugs: resumes properly after `PlayingBlocked`, separate `LoginID` per session so other tasks don't kick active boosting, live updates when adding/removing games or changing settings, fixed `Last session` / `Total` timers, and 32-game limit
- Added theme saving, backup settings in `Settings` (toggle, interval, max files, clear button), and an exit warning if any task is still running
- Removed dead **Targets / ReportBot / CommendBot** tabs

## Accounts
![Accounts](img/Screenshot_1.png)

Main database for all your Steam accounts. Add accounts here first, then assign them to **Games**, **CD Keys**, or **Tasks**

- **Add account** - Add a new account or import multiple accounts from a `.txt` file (`login:password`, one per line)
- **Edit account** - Change login or password of the selected account
- **Delete account** - Remove the selected account
- **Check accounts** - Check login/password, pass Steam Guard (Mobile App, 2FA, or Email), and save `RefreshToken` / `GuardData` so you don't have to enter codes every time
- **Reload data** - Refresh account info and status
- **Open Steam profile** - Open the selected account's profile in your browser

## Games (Hour Booster)
![Games](img/Screenshot_3.png)

Boost hours in up to **32 games at once** per account. Add accounts from the main list on the left and filter accounts or games using **Search by login** / **Search by game name**

- **Create launch list** - Pulls the account's owned games from Steam so you can pick what to boost
- **Game AppID** - Manually add a game by AppID (for example, `730` for CS2)
- **Remove game** - Remove the selected game from the list
- **Start / Stop hour booster** - Start or stop boosting for all added accounts
- **Start / Stop account session** - Start or stop boosting only for the selected account

Account settings (all apply live without restarting boosting):
- **Ignore this account** - Skip this account when starting hour booster
- **Show online status** - Appear online on Steam while boosting
- **Restart games every 3 hours** - Pause games for 5 minutes every ~3 hours (helps with playtime sync and card drops)
- **Show custom non-Steam game name** - Show custom game text in the Steam profile
- **Boosting limit in hours (0 - unlimited)** - Stop boosting this account automatically after the specified number of hours

## CD Keys
![CD Keys](img/Screenshot_4.png)

Bulk Steam key activator. Add accounts on the left and assign keys to each one

- **Add keys** - Add keys (1 key per line)
- **Key details** - Check activation status, game name, and error details
- **Remove key / Clear list** - Remove a key or clear the whole list
- **Start key activator** - Start redeeming keys on selected accounts

## Tasks
![Tasks](img/Screenshot_5.png)

Steam Community tasks for one or multiple accounts

<img src="img/Screenshot_12.png" alt="Add task" width="320" />

- **Add task** - Create a task:
  - **Join group** - Paste full group URL or short group name
  - **Comment profile** - Paste full profile link (`/profiles/...` or `/id/...`), SteamID64, or custom URL
  - **Comment / Rate up / Favorite sharedfile** - Paste full Workshop/SharedFile link or numeric File ID
  - **Message / Different** - Post the same text from all accounts or different messages (1 line per account)
  - **Add to other accounts too** - Apply the same task to other accounts via **Select accounts**
- **Remove task** - Delete the selected task
- **Start community tasks** - Run all queued tasks

## Event Log
![Event Log](img/Screenshot_6.png)

Shows live logs for logins, launched game names, Steam responses, and errors

## Settings
![Settings](img/Screenshot_7.png)

Saved to `data\settings.json`

- **Style** - Accent color theme
- **Accounts backups** - Turn auto-backups in `data\backups` on/off (skips empty lists and duplicates), pick frequency (`On every startup`, `Every 24 hours`, `Every 3 days`, `Every 7 days`), set how many backups to keep (`5`, `10`, `20`, `Unlimited`), or use **Backup now** / **Clear backups**

## Information
![Information](img/Screenshot_8.png)

Version info (`2.1.0.0`, original last release `1.2.0.0`), credits, and libraries used

## Credits

- `@getb4ck` (original coding)
- `@nemsikz` (original ideas)
- [@verdammnis](https://github.com/verdammnis) (restored & updated to v2.1.0.0)
