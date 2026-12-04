# Uninstall Here

[![Windhawk users](https://windhawk-badges.luizbizzio.workers.dev/badges/uninstall-here/users.svg?icon=windhawk&labelMode=short)](https://windhawk.net/mods/uninstall-here)
[![Windhawk rating](https://windhawk-badges.luizbizzio.workers.dev/badges/uninstall-here/rating.svg?icon=windhawk&labelMode=short)](https://windhawk.net/mods/uninstall-here)
[![Mod version](https://windhawk-badges.luizbizzio.workers.dev/badges/uninstall-here/version.svg?icon=windhawk)](https://windhawk.net/mods/uninstall-here)

Open desktop app uninstallers directly from the **Windows 11 Start menu and Search**, without opening Settings or Control Panel when the mod can identify the app's uninstaller.

<a href="assets/uninstall-here-cover.png"><img src="assets/uninstall-here-cover.png" width="700" alt="The Uninstall command highlighted in the Windows 11 Start menu"></a>

## Features

- Use the existing **Uninstall** command in Start and Search.
- Uninstall desktop apps from All apps, Pinned, Recent, and Search results.
- Review the registered product name and, when available, the publisher before confirming.
- Use the same confirmation dialog in Start and Search, with support for Windows light and dark modes and the system accent color.
- Keep **Cancel** selected by default to avoid accidental uninstalls.
- Open Windows Installer in uninstall mode for matching MSI products.
- Recognize more desktop apps and shortcuts, including Chromium browsers such as Brave and Chrome, Squirrel apps such as Discord, Java Control Panel shortcuts, Git Bash, and Git CMD.
- Support more apps with incomplete uninstall information, such as Steam.

## Installation

1. Install [Windhawk](https://windhawk.net/) if you do not already have it.
2. Open the [Uninstall Here page](https://windhawk.net/mods/uninstall-here) or search for **Uninstall Here** in Windhawk.
3. Click **Install**.

## How to use

Right-click a desktop app and select **Uninstall** in any of these places:

- **Start → All apps**
- **Start → Pinned**
- **Start → Recent**
- **Search results**, from the right-click menu or the **Options** button

Check the product name, confirm, and follow the uninstaller's prompts.

## How it works

The mod runs in `StartMenuExperienceHost.exe`, `SearchHost.exe`, and `explorer.exe`.

Start and Search send the selected shortcut to Explorer through a local pipe. Explorer accepts requests only from these two processes, identifies the installed app, shows the confirmation dialog, and opens the uninstaller.

Search runs in a sandbox that cannot access every installed app or launch uninstallers properly. This is why Explorer handles these tasks. The mod does not install hooks in Explorer.

## Compatibility and limitations

- Requires **64-bit Windows 11**. The supported Start and Search flows were tested on x64 build `26300.10075`.
- Windows handles packaged apps and desktop apps that the mod cannot match to a single registered installation.
- Apps that share one installation, such as Microsoft Office apps, may still open Installed apps.
- Most shortcuts with arguments are left to Windows because they may open something else inside a program, such as a web app inside a browser. Known shortcuts that launch the program itself are supported.
- Windows may ask for administrator approval when the uninstaller needs it.

## Troubleshooting

If a desktop app still sends you to **Settings > Apps > Installed apps**, the mod may not have been able to identify its uninstaller. Windows handles these cases as usual.

If you expect the app to be supported, enable logging for **Uninstall Here** in Windhawk and repeat the click. [Open an issue](https://github.com/luizbizzio/uninstall-here/issues) with the app name and version, your Windows build from `winver`, where you selected Uninstall, and the mod's log entries.

## Author and license

Created by **[Luiz Bizzio](https://github.com/luizbizzio)**. [Sponsor this project](https://github.com/sponsors/luizbizzio)

Licensed under the **Apache License 2.0**. See [LICENSE](LICENSE).
