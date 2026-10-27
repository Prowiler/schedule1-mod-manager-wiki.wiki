# Features

Mod Manager opens from **Mods** in the main menu, or from its app on the in-game phone while a save is loaded. Both are the same window with the same pages.

![Main menu](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/main-menu.png)

**On this page:** [The window](#the-window) · [Dashboard](#dashboard) · [My mods](#my-mods) · [Mods that didn't load](#mods-that-didnt-load) · [JSON files](#json-files) · [Explore](#explore) · [Installing, updating, removing](#installing-updating-removing) · [Updates](#updates) · [Profiles](#profiles) · [Settings](#settings) · [Phone app](#phone-app) · [Keyboard and mouse](#keyboard-and-mouse)

---

## The window

![Dashboard](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/dashboard.png)

- **Left:** the navigation. *Home* (Dashboard), *Browse* (Explore and its shortcuts), *Library* (My mods, Updates), *Safety* (Security). At the bottom: your active profile and **Settings**.
- **Top:** where you are (for example *My mods › Auto Clear Completed Deals*), your Nexus account (or **Connect Nexus**), **?** for information and help, and **×** to close.

**?** shows the versions of Mod Manager, the game and MelonLoader, the license and how many mods are loaded, with links to the **Nexus page**, this **Developer wiki** and the **log folder**:

![Information](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/info.png)
- **Bottom:** what is happening right now (status, *Restart the game to apply N changes* with **Restart now** when something waits for a restart, and **Pending changes** for installs and removals) and the versions of Mod Manager, the game and MelonLoader.

## Dashboard

How your setup is doing at a glance.

- **The ring** shows how many of your mods run without problems. *Everything is running smoothly* when all is well, otherwise *N mods need your attention*.
- **The box on the right** lists game version, runtime (IL2CPP or Mono), MelonLoader and Mod Manager versions, with shortcuts to the game **Folder** and the **Logs**. **Report** copies a summary of your setup (versions and mods) for a bug report.
- **Four tiles:** *Problems*, *Updates on Nexus*, *Unsaved changes*, *Waiting for restart*. Click one to go there.
- **Needs attention** lists every problem with a button to fix or explain it: a mod that didn't load (**Why?**), a mod that logged errors or warnings (**Show log**), a mod that reported a problem itself (**Show**), changes waiting for a restart (**Show**), an update (**Update**).
- **Mods by category** groups your mods by their Nexus category.

## My mods

Every installed mod and its settings.

![My mods - settings](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-settings.png)

**The list (left)**
- **Search** finds mods by name or author, and settings by name or description. Matching settings are highlighted and their groups open.
- **+** installs a mod from a file (`.zip`, `.7z`, `.rar` or `.dll`), see [Installing](#installing-updating-removing).
- **Filter** shows *All mods*, *With settings*, *Without settings*, *Turned off*, *With errors or warnings*, *With updates on Nexus*, or one Nexus category.

![Filters](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-filters.png)

Each row shows the mod's picture from Nexus, its author and version, and its state: number of settings, *No settings*, *Turned off*, *Didn't load*, *On/Off after restart*, *Update*, or a mark when it logged or reported problems (red circle: errors, yellow triangle: warnings).

**The header (right)**
- **Mod page** opens the mod on Nexus Mods. When a newer version exists it becomes **Update to vX** and downloads it (see [Nexus account](Nexus-Account)).
- **On / Off** turns the mod on or off. The file is renamed to `.dll.disabled` and back; it takes effect after a restart.
- **⚠ N** (only when the mod logged or reported problems) opens its problem list.
- **🗑** removes the mod on the next start (see below).
- **ⓘ** shows the mod's details (file, version, runtime, source, state) with **Copy details**.

**Settings tab**
- Every setting the mod registered with MelonLoader, grouped like the mod groups them. The control matches the setting: switch, number, text, dropdown, key binding, color, slider, list. Descriptions are shown in full (or shortened, see Settings).
- Changes are **drafts** until you click **Save changes**. Changed settings are marked; the footer counts them and offers **Undo changes** and **Reset to defaults**. A group header offers *undo* while one of its settings is changed and **Reset group** while one differs from its default; single settings have the same buttons next to them.
- A badge on the icon marks settings that only take effect after a restart. Once saved, they are listed under *Waiting for restart* on the Dashboard.
- Closing the window with unsaved changes asks whether to save, discard or keep editing.

![Unsaved change](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-unsaved.png)

**About tab:** the mod's Nexus page: pictures (click for full size), endorsements, downloads, version, last update, description and tags.

![About](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-about.png)

**Versions tab:** whether you are up to date, and every release with its changelog and files. Files are matched to your game (IL2CPP or Mono); you can download a specific one.

![Versions](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-versions.png)

**Dependencies tab:** what the mod requires (and whether you have it), and which of your mods require it.

![Dependencies](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-dependencies-required.png)

**Files tab:** the files that belong to the mod, with their sizes and SHA-256 fingerprints. *Copy file list* and *Copy hash* help with bug reports.

![Files](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-files.png)

## Mods that didn't load

When MelonLoader could not start a mod, it is listed with *Didn't load*, shown under *Needs attention* on the Dashboard, and its header gets **Why didn't it load?**

![Mod that didn't load](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-didnt-load.png)

The explanation names the cause in plain words and what you can do:

| Cause | What it means |
|---|---|
| Made for another game version | The mod uses a part of the game that no longer exists. Update it, or turn it off until the author updates it. |
| A required mod is missing | Install the mod it names (see its *Requirements* on Nexus), or update both. |
| Damaged or not a mod | Download it again. |
| Not a mod on its own | It is a library another mod uses. Libraries belong in `UserLibs`. |

**Why didn't it load?** (or **Why?** on the Dashboard) opens the explanation:

![Why a mod did not load](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/didnt-load.png)

**Details** shows the exact error from `MelonLoader/Latest.log`; **Copy** puts it on the clipboard for a bug report. **Turn it off** switches the mod off.

![Why it didn't load](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/didnt-load-details.png)

## JSON files

Mods without settings of their own often keep their options in a JSON file. For such a mod, the **Settings** tab becomes a JSON editor.

![JSON editor before a file is open](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/json-empty.png)

![JSON editor](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/json-open.png)

- **Open a file:** pick one from **Pick a found file…** (files that mention the mod are listed first), click the folder button to browse, or type the path and click **Open**. Paths can be written as `UserData/MyMod/config.json`, `MyMod/config.json` (looked up in UserData), with backslashes, or as a full Windows path inside the game folder.
- The file is remembered for this mod and opens automatically next time.
- **Highlighting** colors keys, text, numbers and `true`/`false`/`null`. **Errors** are shown with their line number; a file with an error cannot be saved.

![JSON error](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/json-error.png)

- **Save changes** checks the file, writes it and keeps the previous version as `.bak` next to it. If the file was changed by something else meanwhile, Mod Manager refuses to overwrite it and tells you.
- **Undo changes** returns to the file as it was opened. **Reset to defaults** loads the file as it was when Mod Manager first opened it (as a draft; save to keep it).
- **Ctrl+Z** / **Ctrl+Y** undo and redo, **Ctrl+S** saves.
- Only `.json` files inside the game folder can be opened. Mod Manager's own files are protected.

## Explore

Browse Nexus Mods for Schedule I without leaving the game.

![Explore](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/explore.png)

- **Shortcuts** in the navigation: *Top rated* (most endorsed), *Trending* (new mods of the last 30 days, most downloaded first), *New*, *Updated*, *Surprise me* (a random mix).
- **Search** by name or author, **sort** by best match, downloads, endorsements, last update, newest, name or random, and **filter** by category with the chips under the search field. Click an author to see all their mods.
- Cards show the picture, author, short description, downloads, endorsements and age. Mods you have are marked *Installed* or *Update*.

Click a card to open the mod's page:

![A mod in Explore](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/explore-mod.png)

- **Download** (or **Update to vX**, or **Manage install** when it is already waiting for a restart), **Endorse**, **Open on Nexus**, **Show in My mods**.
- The same **About**, **Versions** and **Dependencies** tabs as in My mods. Required mods you don't have are offered when you install.

![Versions of a mod in Explore](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/explore-versions.png)

![Dependencies of a mod in Explore](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/explore-dependencies.png)

## Installing, updating, removing

Before anything changes, Mod Manager shows what a download or file will do:

![Install preview](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/install-preview.png)

- **Install mod / Update mod / Already installed / Can't install**, the mod's name and version.
- **Files to change:** every file, where it goes and what it replaces.
- The result of the [security check](Security) and whether the file is the original from Nexus (*Origin*).
- **Install** (or **Update**), or **Install anyway** when the file is made for the other game version.

Installs, updates and removals **happen on the next start** of the game, before the mods load (a running mod's file can't be replaced). Until then:
- The mod appears in My mods as *Installs after restart*, with **Cancel install** (or *Cancel update*, *Cancel removal*).
- The footer shows **Pending changes · N** with a list where you can cancel each one, and **Restart now**.
- In a save, *Restart now* saves the game first (host only).

**Removing** a mod (🗑 in My mods) deletes its files on the next start. A backup is kept, and you can cancel until then.

## Updates

![Updates](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/updates.png)

- All your mods compared with Nexus Mods: *Available* updates first, then your other mods (*Up to date*, *Newer than Nexus*, *Not on Nexus Mods*).
- Each update shows what changed since your version.
- **Update all** (connected account): with Premium every update is downloaded in a row; without Premium Mod Manager guides you through one click per mod on Nexus.
- **Check now** asks Nexus again; **Install from file** installs a downloaded archive.
- New versions are counted on the **Mods** button in the main menu and on **Updates** (*Updates · 2*) until you have opened Updates. This can be turned off in Settings.

## Profiles

A profile remembers which of your mods are on.

![No profiles yet](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/profiles-empty.png)

![Profiles](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/profiles.png)

- **Save current setup** saves the mods you have and which of them are on, under a name.

![Save current setup](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/profile-name.png)

- **Apply** shows exactly what changes (which mods turn on or off) and applies it after a restart. Mods are never deleted by a profile.

![Applying a profile](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/profile-preview.png)

- **Copy code** puts the profile on the clipboard as a short text starting with `MMP1:`, to paste in a chat. Mods that are not on Nexus can't travel in a code; use the file instead.
- The icons save the profile **as a file**, **rename** it or **delete** it.
- **Import** takes a code or a file. Mods you don't have are listed with a link to Nexus Mods.

![Import a profile](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/profile-import.png)

## Settings

Mod Manager's own options. Changes apply at once.

![Settings](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/settings-1.png)

| Option | What it does |
|---|---|
| Loaded message | A short message when Mod Manager is ready in a save. |
| Phone app | The app on the in-game phone, and its start animation (*Intro animation*). |
| New mod updates | The update count on Mods and Updates. |
| Hide mods without settings | Leaves mods with nothing to configure out of My mods. |
| Full descriptions | Setting descriptions in full, or one line with the rest in a tooltip. |
| Colorful switches / icons | A color per setting, or all blue. |
| Debug mode | Detailed log entries for bug reports (see [Troubleshooting](Troubleshooting)). |
| All settings as a list | Mod Manager's options in the normal settings editor. |
| Tour and Nexus setup | Take the tour again, or connect your Nexus account. |
| "Mod Manager Download" on Nexus Mods | Lets the Nexus website send downloads to the game. |
| Startup protection | Opens the [Security](Security) settings. |

At the top: **Reset to defaults** (click twice) and **Config folder**. Every option has a small preview of what it changes:

![Settings: loaded message, phone app, updates](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/settings-2.png)

![Settings: My mods options, colors and debug mode](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/settings-3.png)

![Settings, more options](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/settings-4.png)

## Phone app

While a save is loaded, Mod Manager is an app on the in-game phone. Open the phone (Tab) and tap **Mod Manager**.

![Phone home screen](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/phone-home.png)

The phone zooms in and shows the full window, with every page of the main-menu version.

![Dashboard on the phone](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/phone-dashboard.png)

![Explore on the phone](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/phone-explore.png)

![Phone app](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/phone-mymods.png)

Close it with **×**, **Esc**, right-click or the phone's own button. The phone app can be turned off in Settings.

If another phone app leaves the phone screen empty when it closes, Mod Manager brings the home screen back.

## Keyboard and mouse

| Input | Action |
|---|---|
| Mouse side buttons | Back / forward between pages (not while a dialog, text field or key capture is open, or with unsaved changes) |
| Esc / right-click | Close the top dialog, go back from a mod's page, or close the phone app |
| Ctrl+Z / Ctrl+Y / Ctrl+S | Undo, redo, save in the JSON editor |
| Backspace (while setting a key) | Clear the key binding |
