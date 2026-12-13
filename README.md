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

## Installing

**Windows:** download the launcher from [velacord.dev](https://velacord.dev) and run it. It installs into `%LOCALAPPDATA%\Velacord` and adds a "Velacord" shortcut to your desktop and Start menu.

**macOS:** run this in Terminal:

```sh
curl -fsSL https://assets.velacord.dev/plugins/velacord-macos.sh | sh
```

Read the script first if you like. It is plain text at that address.

## What Velacord changes, and what it doesn't

- Discord's own files are not changed. Velacord is loaded into Discord when it starts, and Discord runs without it as soon as you start it without the launcher.
- On Windows, everything lives in `%LOCALAPPDATA%\Velacord`: the launcher (`velacord.exe`), Velacord itself (`phoenix.dll`) and two small text files that remember the installed version and which Discord install you use.
- Plugins run in a sandbox (WebAssembly) and only get the permissions they ask for. The permissions are listed on each plugin's page and in Velacord's settings.
- Plugins are off unless they are on by default or you turn them on.

## Updates and network access

- When Discord starts, Velacord checks `https://assets.velacord.dev/version.json` for a newer version.
- Each file is checked against the CRC listed there before it is used.
- Updates for Velacord and the launcher are downloaded from this repository's releases. Plugin updates come from `assets.velacord.dev`.
- Velacord does not send your messages, your account token or your files to us.

## Antivirus warnings

The launcher and the DLL are not code-signed yet, so Windows SmartScreen or an antivirus may warn about them. If you are unsure, compare the file you downloaded with the one attached to the latest release here.

## Uninstalling

**Windows:**

1. Quit Discord.
2. Run `%LOCALAPPDATA%\Velacord\velacord.exe --uninstall`.

This removes the Velacord shortcuts and autostart entry and deletes the Velacord folder. Discord itself stays as it is.

## Source code

The source code is at [xMitzux/velacord](https://github.com/xMitzux/velacord), under the EUPL-1.2. This repository only holds the release files built from it.
