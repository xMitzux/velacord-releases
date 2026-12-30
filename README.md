# Velacord downloads

Velacord is a client mod for Discord Phoenix, Discord's new native desktop app. It adds plugins for security, privacy and quality of life. Every plugin has its own page with what it does and which permissions it uses at [velacord.dev/plugins](https://velacord.dev/plugins/).

This repository only holds the files Velacord installs and updates from. To install Velacord, go to [velacord.dev](https://velacord.dev).

> Velacord is currently in beta. Expect bugs, and please report them on our [Discord server](https://discord.gg/rpdjNWG8Wj).

## What is in a release

| File | What it is |
|---|---|
| `velacord-windows-x86_64.exe` | The Windows launcher. It installs Velacord, keeps it up to date and starts Discord with Velacord loaded. |
| `phoenix-windows-x86_64.dll` | Velacord itself for Windows. The launcher loads it into Discord when Discord starts. |
| `libphoenix-macos-arm64.dylib` | Velacord for Macs with Apple silicon. |
| `libphoenix-macos-x86_64.dylib` | Velacord for Intel Macs. |
| `libphoenix-linux-x86_64.so` | Velacord for Linux on x86-64 PCs. Experimental. |
| `SHA256SUMS.txt` | The SHA-256 hash of every file above. |
| `LICENSE.txt` | The license, EUPL-1.2. |
| `NOTICE.txt` | The copyright notice. |
| `THIRD-PARTY-LICENSES.txt` | The open source libraries in Velacord with their licenses. |

## Installing

**Windows:** download the launcher from [velacord.dev](https://velacord.dev), open it and press Install. It installs into `%LOCALAPPDATA%\Velacord` and adds a "Velacord" shortcut to your desktop and Start menu. Start Discord with that shortcut.

**macOS:** run this in Terminal:

```sh
curl -fsSL https://assets.velacord.dev/plugins/velacord-macos.sh | sh
```

**Linux (experimental):**

```sh
curl -fsSL https://assets.velacord.dev/plugins/velacord-linux.sh | sh
```

Read the scripts first if you like. They are plain text at these addresses.

## What Velacord changes, and what it doesn't

- Discord's own files are not changed. Velacord is loaded into Discord when it starts, and Discord runs without it as soon as you start it without the launcher.
- If your Discord is too old for Velacord, you get a "Download" button. Press it and Velacord gets the newer version from Discord's own servers and puts it into Discord's folder at the next restart. It doesn't change anything in it.
- On Windows, Velacord takes over two entries that belong to Discord. If Discord starts with Windows, it starts with Velacord, and `discord://` links open with Velacord. If you turned on "Open with your computer", Discord's own startup entry is removed, so it doesn't start twice. If you have the older Discord Phoenix app, its shortcuts open Velacord too.
- On Windows, the program is in `%LOCALAPPDATA%\Velacord`: the launcher (`velacord.exe`), Velacord itself (`phoenix.dll`, and the version before it) and two small text files that remember the installed version and which Discord install you use.
- Your plugins and settings are in `%LOCALAPPDATA%\VelacordData`. They stay on your computer.
- Plugins run in a sandbox (WebAssembly) and only get the permissions they ask for. The permissions are listed on each plugin's page and in Velacord's settings.
- Velacord comes without plugins. Each plugin's page says if it turns on when you install it or stays off until you turn it on.

## Updates and network access

- When Discord starts, Velacord checks `https://assets.velacord.dev/version.json` for a newer version.
- Inside Discord, Velacord checks the signature of that list and the SHA-256 hash of every file before it installs anything. The Windows launcher makes the same check. The start scripts for macOS and Linux compare a checksum, they don't check the signature yet.
- Updates for Velacord and the launcher are downloaded from this repository's releases. Plugin updates come from `assets.velacord.dev`.
- Velacord does not send your messages, your account token or your files to us.

## Antivirus warnings

The launcher and the DLL are not code-signed yet, so Windows SmartScreen or an antivirus may warn about them. If you are unsure, compare the SHA-256 hash of your file with `SHA256SUMS.txt` in the latest release.

## Uninstalling

To remove a single plugin, open Discord's settings, go to **Plugins**, press the gear or the "i" on the plugin and then **Uninstall**. Your settings for it stay on your computer.

To remove Velacord, open Discord's settings, go to **Velacord** and press **Uninstall** at the bottom. You are asked first, and you choose if your Velacord settings are deleted too. Fonts you added with Font Changer are then removed from Windows as well.

If Discord doesn't open anymore, quit it and run `%LOCALAPPDATA%\Velacord\velacord.exe --uninstall` on Windows. On macOS and Linux, run the install command from above with `| sh -s -- --uninstall` at the end instead of `| sh`. This keeps your Velacord settings.

On Windows this removes the Velacord shortcuts and its autostart entry, gives Discord's entries back and deletes the Velacord folder. Discord itself and your login stay.

## Source code

The source code is at [xMitzux/velacord](https://github.com/xMitzux/velacord), under the EUPL-1.2. This repository only holds the release files built from it.
