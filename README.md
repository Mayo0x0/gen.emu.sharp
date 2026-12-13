# gen.emu.sharp
A rewrite of the [generate_emu_config](https://gitlab.com/Mr_Goldberg/goldberg_emulator/-/tree/master/scripts) tool by Mr.Goldberg in C#, credits to them for the original tool.

It logs in to Steam, collects everything about one or more apps (DLCs, achievements and stats, depots, branches, languages, cloud save dirs, controller configs, inventory items, images, ...) and generates a ready to use `steam_settings` folder for [gbe_fork](https://github.com/Detanup01/gbe_fork), plus schemas for [Achievement Watcher](https://github.com/xan105/Achievement-Watcher).

This fork adds a GUI, safer stored logins, a QR code login and several fixes, see [What's new in this fork](#whats-new-in-this-fork).

## Features
* GUI when started without arguments, the console works as before
* Logins are stored per account, no need to log in each time (protected with DPAPI on Windows)
* Log in with username/password, with a QR code from the Steam mobile app, or anonymously
* Finds the stats/achievements schema through your own account, the top reviewers of the app on the store, your own list of owners and a built-in list
* Generates all possible schemas for Achievement Watcher
* Downloads media assets on request: icons, backgrounds, screenshots, a video, inventory item images, ...
* Keeps a backup of everything it fetched, so a config can be generated again offline

## Download
Get the latest release from the [Releases page](https://github.com/Mayo0x0/gen.emu.sharp/releases):
* `gen.emu.sharp-win-x64.zip` for Windows
* `gen.emu.sharp-linux-x64.tar.gz` for Linux

Each package contains three single file programs (`console.gen.emu.cfg`, `console.stats.schema`, `console.vdf.parser`). They are self-contained, .NET does not have to be installed.

Extract them into a folder of their own: the tool writes its data next to the exe (`credentials/`, `backup/`, `generated/`, `servers/`). With `--reldir` it uses the current working directory instead.

## Quick start
* **GUI**: double click `console.gen.emu.cfg.exe`
* **Console**: pass the AppIDs and options, e.g.
  ```shell
  console.gen.emu.cfg 480 1167630 --qr
  ```
  The first run needs a login (see [Logging in](#logging-in)), later runs use the stored one.

Copy the generated `steam_settings` folder next to the game's `steam_api(64).dll` of gbe_fork.

## GUI
Start `console.gen.emu.cfg` without any arguments (e.g. by double clicking it) to get a window instead of the console:

![GUI after a run](docs/gui.png)

* enter the AppIDs, tick the options and press `Generate`, the log is shown in the window, `Cancel` stops a run
* login with a stored account (leave the account empty for the last used one), a password (Steam Guard codes are asked in a dialog), a QR code shown in the window, or anonymously
* `Log out` deletes the stored login of the account
* after a successful run, a button per app opens its generated `steam_settings` folder

The GUI runs the same exe with the matching command line for every run, so the results are the same as with the console.

## Logging in
| How | Console | GUI |
|---|---|---|
| Stored login | nothing, or `-u <name>` to pick an account | account field (empty = last used) |
| Username and password | `-u <name> -p <password>` | account and password fields |
| QR code (Steam mobile app) | `--qr` | "New login with QR code" |
| Anonymous | `--anon` | "Anonymous" |

* After a successful login the refresh token is stored in `credentials/<account>/`, the next runs log in without asking. The last account that logged in is used when no account is given.
* On Windows these files are protected with DPAPI: they only work for the same Windows user on the same PC. On other systems they are readable by the owner only.
* `--logout` (optionally with `-u <name>`) deletes the stored login, in the GUI it's the `Log out` button.
* `--qr` is only used when a new login is needed. The QR code is redrawn when Steam refreshes it (about every 20 seconds), a code that was already scanned only needs the confirmation in the app.
* Steam Guard: codes are asked in the console (or in a dialog in the GUI), a confirmation in the Steam mobile app works too. Without a console (e.g. started by another program) the tool stops with a clear message instead of waiting for a code.
* To keep the password out of the command line, put it in the `GEN_EMU_PASSWORD` environment variable instead of using `-p`.
* Anonymous logins are very limited: no stats/achievements and no inventory items. The achievements lookup is skipped for them.

## Output
```
generated/<App name>-<AppID>/
  gse/steam_settings/        the folder for gbe_fork
  gse/extra_info/            product info, store details, launch configs (for reference)
  Achievement Watcher/       achievement schemas for every language
  media_assets/              icons, images, screenshots, video, inventory and achievement images (only with the matching options)
backup/<AppID>/app_model-<AppID>.json
```

`steam_settings` contains, depending on the app: `steam_appid.txt`, `configs.app.ini` (DLCs, cloud save dirs), `achievements.json` with the icons in `ach_images/`, `stats.json`, `depots.txt`, `branches.json`, `supported_languages.txt`, `items.json`/`default_items.json` and `controller/`.

### Offline and from backup
* `--frombackup` generates from the backup instead of asking Steam for the app details, but still downloads images.
* `--offline` uses only the backup and makes no connection at all. Images are not part of the backup, so the achievements get the default icons.

## How the achievements are found
Steam only sends the stats/achievements schema for an account that owns the app. The tool tries these accounts in order and stops at the first one that answers:
1. your own account (not when anonymous)
2. up to 100 reviewers of the app on the Steam store
3. the IDs in `top_owners_ids.txt` next to the exe (one SteamID64 per line, optional)
4. a built-in list of accounts with big libraries

## Options
Run `console.gen.emu.cfg --help` for the full list. The most used ones:

| Option | Effect |
|---|---|
| `--icons`, `--imgs`, `--scrn`, `--thumbs`, `--vid` | download app icons, common images, screenshots, screenshot thumbnails, the first video |
| `--invicons`, `--inviconslarge` | download inventory item images (slow) |
| `--nodlcs`, `--nodemos`, `--noinv`, `--nocontroller`, `--nostatsach`, `--noachicon`, `--noreview`, `--noextrainfo` | skip parts of the lookup |
| `--frombackup`, `--offline` | generate from the backup, see above |
| `--nonet` | write a `configs.main.ini` that disables networking in the emu |
| `--noclouddirs` | tell the emu not to create the cloud save dirs |
| `--reldir` | use the current working directory for all data and output |
| `-v`, `--nolog`, `--nologcolor` | more, no or uncolored log output |

## Other tools
* `console.stats.schema` turns `UserGameStatsSchema_<AppID>.bin` files into `achievements.json`/`stats.json`, no login needed. Steam keeps these files in `<Steam>/appcache/stats/` for the games it has seen.
  ```shell
  console.stats.schema path/to/UserGameStatsSchema_480.bin path/to/UserGameStatsSchema_730.bin
  ```
* `console.vdf.parser` turns Steam Input controller configs (`.vdf`) into the `controller` folder of gbe_fork.
  ```shell
  console.vdf.parser path/to/file_1.vdf path/to/file_2.vdf
  ```

## What's new in this fork
* **GUI** when started without arguments
* **Logins**: DPAPI protected, one per account (`-u` picks it, a stored token no longer overrides it), `--logout`, optional `--qr` login, no hang without a console, tokens rejected by Steam are removed
* **Top reviewers were never found**: the store request sent its cursor with quotes and Steam rejected it, now it returns 100 reviewers again
* **Controller configs**: configs enabled only for the `public` branch are used too, and the preferred controller type now really wins (before, the least preferred one did)
* **Achievement icons**: when an icon could not be downloaded (offline, `--noachicon`, `console.stats.schema`), the default icon is used instead of pointing at a missing file
* **Cloud save dirs**: a root override no longer drops the save dirs it doesn't apply to
* **Generators**: a failed cleanup no longer stops the remaining generators or leaks ini entries into the next app
* **Anonymous logins** skip the achievements lookup, Steam never answers it for them (it took up to 20 minutes)
* **Releases** are single exe files

## Building
Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download). All projects prefixed with `console.` are console apps.

```shell
dotnet restore
dotnet build
```
Output will be inside `./console.gen.emu.cfg/bin/Debug/net10.0/`

### Publishing a release binary
`dotnet publish` builds a self-contained single file exe for any OS, even for ones other than your current OS, so users don't need to install .NET. (Despite the name it doesn't upload anything.) The publishing profiles are ready to use:

```shell
dotnet publish /p:PublishProfile=win-x64.pubxml
dotnet publish /p:PublishProfile=linux-x64.pubxml
```

Output will be inside `./console.gen.emu.cfg/bin/Release/publish/<OS_IDENTIFIER>/`

### GitHub releases
Pushing a tag starting with `release-` runs the GitHub workflow, which builds both packages and creates a release with them and this README. Running the workflow by hand only builds the packages and attaches them to the run.

## Third-party credits
* [SteamKit](https://github.com/SteamRE/SteamKit)
* [ValveKeyValue](https://github.com/ValveResourceFormat/ValveKeyValue)
* [CommandLineParser](https://github.com/commandlineparser/commandline)
* [Avalonia](https://github.com/AvaloniaUI/Avalonia)
* [QRCoder](https://github.com/codebude/QRCoder)
