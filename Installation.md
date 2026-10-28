# Installation

## Requirements

- Schedule I, IL2CPP (default) or Mono (Alternate branch)
- [MelonLoader](https://melonwiki.xyz) 0.7

One download works for both game versions. Mod Manager picks the right one by itself.

## Install

1. Download the file from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/397) ("Manual" or "Vortex").
2. Open the `ModManager&PhoneApp` folder in the archive and copy its `Mods` and `Plugins` folders into your game folder.
   You should end up with:
   - `Mods/ModManager&PhoneApp.dll`
   - `Plugins/ModManager.Core.dll`
3. Start the game. In the main menu there is a new **Mods** button.

Both files are needed. `ModManager.Core.dll` runs before the other mods load: it installs downloaded mods and runs the [security check](Security).

## Updating from 2.x

Replace the old `ModManager&PhoneApp.dll` and add `Plugins/ModManager.Core.dll`. Keep only one Mod Manager file in `Mods`.

Your mods, their settings and your saves stay exactly as they are. On the first start a short notice recommends reinstalling your existing mods through Mod Manager, so it can track their files for updates and clean removal. This is optional.

![The notice after updating from 2.x](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/upgrade-notice.png)

**Got it** closes the notice for good.

## Later updates

From 3.0 on, Mod Manager updates itself. When a new version is out, this notice appears in the main menu:

![The update notice in the main menu](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/self-update-notice.png)

**Update now** downloads it, shows the install preview and installs it at the next start. Step by step: [Updating Mod Manager itself](Features#updating-mod-manager-itself).

You can still update by hand: close the game and replace both files.

## Uninstall

Delete `Mods/ModManager&PhoneApp.dll` and `Plugins/ModManager.Core.dll`.
Mod Manager keeps its own data in `UserData/ModManager3`; you can delete that folder too. Your other mods are not affected.
