# Features

Everything Mod Manager & Phone App 3 can do, page by page, in the order you will usually need it. Orange frames with numbers in the pictures match the numbered lists below them.

**On this page:** [Updating Mod Manager itself](#updating-mod-manager-itself) · [Opening Mod Manager](#opening-mod-manager) · [Dashboard](#dashboard) · [My mods](#my-mods) · [Mods that didn't load](#mods-that-didnt-load) · [JSON files](#json-files) · [Explore](#explore) · [Installing, updating, removing](#installing-updating-removing) · [Updates](#updates) · [Profiles](#profiles) · [Security](#security) · [Phone app](#phone-app) · [Settings](#settings) · [Keyboard and mouse](#keyboard-and-mouse)

---

## Updating Mod Manager itself

When Nexus Mods has a newer version of Mod Manager & Phone App, a notice appears in the main menu. You need nothing else: no manual download, no copying files.

**Step 1: the notice in the main menu**

![The update notice in the main menu](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/self-update-notice.png)

*A new version is out (the notes here are an example). The notice sits at the bottom of the main menu and never covers Mod Manager's window.*

1. **The new version** and the one you have. Your mods, settings and profiles stay as they are.
2. **What's new**: the release notes of every version since yours, most important first. Up to four fit; the rest are on Mod Manager's Versions tab. A release without notes shows *See what changed on the mod's Versions tab*.
3. **Skip this version** hides the notice for this version for good. The next version is offered again.
4. **Later** hides it until the next start of the game.
5. **Update now** opens Mod Manager on its own Versions tab and starts the download: with Premium directly in the game, with a free account on the Nexus website (one click on **Mod Manager Download**).

**Step 2: the install preview**

![The install preview for Mod Manager's own update](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/self-update-preview.png)

*The same preview as for every other mod.*

1. **What happens**: *Update mod*, with the new version.
2. **The [security check](Security)** of the new files. *Origin* shows whether the file is the original from Nexus.
3. **Both files** are replaced together: `Mods/ModManager&PhoneApp.dll` and `Plugins/ModManager.Core.dll`. Mod Manager only accepts its complete package, the two files that were built together; anything else is refused.
4. **Update** confirms.

**Step 3: restart**

![Mod Manager updates when you restart](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/self-update-ready.png)

*A running Mod Manager can't replace its own files, so the update waits for the next start.*

1. **Later** keeps playing. The update stays under **Pending changes** at the bottom of the window, where you can also cancel it, and is installed the next time you start the game.
2. **Restart now** closes the game and starts it again (in a save, it saves first; host only).

At that start the new files are put in place before any mod loads, and the game restarts **once more by itself** so the new version is loaded. After that, the version at the bottom right of the window shows the new number.

To update by hand instead: close the game and replace both files with the ones from the new download.

---

## Opening Mod Manager

In the main menu, click **Mods**:

![The Mods button in the main menu](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/open-mods-button.png)

*The **Mods** entry in the game's main menu. When new versions of your mods are out, it shows how many.*

While you play, Mod Manager is an app on the in-game phone; see [Phone app](#phone-app). Both open the same window with the same pages.

### Finding your way around

Every page has the same frame around it:

![The parts of the window](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/window-parts.png)

*The window with **My mods** open.*

1. **Navigation.** *Home*: Dashboard. *Browse*: Explore with its shortcuts (Top rated, Trending, New, Updated, Surprise me). *Library*: My mods and Updates. *Safety*: Security. At the bottom: your active [profile](#profiles) and Mod Manager's own [Settings](#settings).
2. **Where you are.** Here *My mods › Auto Clear Completed Deals*.
3. **Your Nexus account**, or **Connect Nexus** when none is connected. See [Nexus account](Nexus-Account).
4. **?** Information about Mod Manager (below).
5. **×** closes the window. Unsaved changes are not lost without asking.
6. **Status bar.** What is happening right now, for example *Restart the game to apply 1 change* with **Restart now**, or **Pending changes** while installs or removals wait for the next start. On the right: the versions of Mod Manager, the game and MelonLoader.

**?** shows the version of Mod Manager, the game build (IL2CPP or Mono), the game and MelonLoader versions, the license and how many mods are loaded, with buttons for the **Nexus page**, this **Developer wiki** and the **log folder**:

![Information](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/info.png)

---

## Dashboard

The first page: how your setup is doing.

![Dashboard](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/dashboard.png)

*Here two of five mods need attention: one didn't load, one reported a problem.*

1. **Setup health.** The ring counts the mods that run without problems (*3/5 running clean*). The headline says *Everything is running smoothly*, or how many mods need your attention.
2. **Your setup.** Game version, runtime (IL2CPP or Mono), MelonLoader and Mod Manager. **Folder** opens the game folder, **Logs** the log folder, **Report** copies a summary of your setup (versions and mods) for a bug report.
3. **Tiles.** *Problems*, *Updates on Nexus*, *Unsaved changes* and *Waiting for restart*. Click a tile to go there.
4. **Needs attention.** Every problem, each with a button that explains or fixes it.
5. **Mods by category.** Your mods grouped by their Nexus Mods category.

![Needs attention](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/dashboard-attention.png)

*Each entry names the mod and the problem in one line.*

| Entry | Button | What it does |
|---|---|---|
| *Mod didn't load* | **Why?** (1) | Explains why and what to do ([Mods that didn't load](#mods-that-didnt-load)) |
| *Mod reports a problem* | **Show** (2) | Opens the problems the mod reported itself |
| *Mod logged errors or warnings* | **Show log** | Opens that mod's warnings and errors from this session |
| *Restart to apply N changes* | **Show** | Lists what waits for a restart |
| *Update available* | **Update** | Downloads the new version |

---

## My mods

Every installed mod, its settings and its Nexus page.

![My mods](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-settings.png)

*My mods with Auto Clear Completed Deals selected and its Settings tab open.*

1. **Search.** Finds mods by name or author, and settings by name or description. Matching settings are highlighted and their groups open.
2. **+** installs a mod from a file (`.zip`, `.7z`, `.rar` or `.dll`); see [Installing](#installing-updating-removing).
3. **Filter**, see below.
4. **Your mods.** Click one to open it.
5. **The mod's buttons**, see below.
6. **Tabs:** About, Versions, Dependencies, Files, Settings.
7. **The mod's settings.**
8. **Footer.** Unsaved changes and **Save changes**.

### The list

![Mod list](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-list.png)

*Each row: the mod's picture from Nexus, its name, author and version, and its state on the right.*

1. ***Didn't load***: MelonLoader could not start it ([why](#mods-that-didnt-load)).
2. ***No settings***: nothing to configure; its Settings tab offers the [JSON editor](#json-files).
3. **Problem mark**: a yellow triangle for warnings, a red circle for errors, logged or reported by the mod. Click it to see them.
4. ***N settings***: how many settings the mod has.

Other states: *Turned off*, *On after restart* / *Off after restart*, *Installs after restart*, and *Update* when Nexus has a newer version.

**Filter** shows only some of your mods:

![Filters](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-filters.png)

*Show: All mods, With settings, Without settings, Turned off, With errors or warnings, With updates on Nexus. Category: any Nexus category of your mods.*

### The mod's buttons

![The buttons of a mod](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-header.png)

1. **Mod page** opens the mod on Nexus Mods. When a newer version exists it becomes **Update to vX** and downloads it.
2. **On / Off** turns the mod on or off. The file is renamed to `.dll.disabled` and back; it takes effect after a restart, until then the button says *Off after restart*.
3. **Remove** (bin) removes the mod on the next start; see [Removing](#installing-updating-removing).
4. **Details** (i): file, version, runtime, source and state, with **Copy details**.

When the mod logged or reported problems, a **⚠ N** button appears next to **On**. It opens the mod's problem list:

![The problem button](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-header-problems.png)

### Changing settings

Every setting the mod registered with MelonLoader, grouped the way the mod groups them. Each setting gets the right control: switch, number, slider, text, dropdown, key, colour, list and more; see [Settings and types](Settings-And-Types).

![An unsaved change](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-unsaved.png)

*"Enable Auto Clearing" was switched on but not saved yet.*

1. **A changed setting** gets a bar on its left edge and an undo button next to its control.
2. **Reset group** sets every setting of the group back to its default (shown while one differs from its default).
3. **What is unsaved.** Changes are drafts: nothing is saved until you click **Save changes**.
4. **Reset to defaults** loads the defaults of all of the mod's settings as drafts. **Undo changes** throws your drafts away. **Save changes** saves them.

- Settings that only work after a restart have a small badge on their icon. Once saved, they are listed under *Waiting for restart* on the Dashboard, and the status bar offers **Restart now**.
- A value the mod does not accept is shown in red and cannot be saved.
- Closing the window with unsaved changes asks whether to save, discard or keep editing.

### About

![About](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-about.png)

*The mod's Nexus Mods page, inside the game.*

1. **Pictures**: click for full size.
2. **Endorsements, downloads, your version** (and whether it is up to date) and the last update.
3. **Short description and tags.** The full description follows below.

A mod Mod Manager could not find on Nexus offers a field to paste its Nexus link or ID instead.

### Versions

![Versions](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-versions.png)

1. **Your version** compared with the newest on Nexus for your game (IL2CPP or Mono), with **Open on Nexus**.
2. **Every release** with its changelog and its files. Click a release to open it.
3. **Show Mono download** (or IL2CPP): files for the other version of the game. Files are always matched to your game first.

### Dependencies

![Dependencies](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-dependencies.png)

1. **Requires**: what this mod needs, and whether you have it (*Installed*, *Running*). **Show** opens it.
2. **Required by your mods**: which of your mods need this one.

### Files

![Files](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-files.png)

1. **The files that belong to the mod.** **Copy file list** for a bug report.
2. **Each file** with its path, size, date and SHA-256 fingerprint. **Copy hash** copies the fingerprint.

---

## Mods that didn't load

When MelonLoader could not start a mod, Mod Manager says so in plain words.

![A mod that didn't load](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/mymods-didnt-load.png)

1. The mod is listed with ***Didn't load***, and the Dashboard shows it under *Needs attention*.
2. **Why didn't it load?** opens the explanation (on the Dashboard: **Why?**).

![Why it didn't load](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/didnt-load.png)

*The cause first, then what you can do.*

| Cause | What it means |
|---|---|
| Made for another game version | The mod uses a part of the game that no longer exists. Update it, or turn it off until the author updates it. |
| A required mod is missing | Install the mod it names (see its *Requirements* on Nexus), or update both. |
| Damaged or not a mod | Download it again. |
| Not a mod on its own | It is a library another mod uses. Libraries belong in `UserLibs`. |

**Details** opens the exact error from `MelonLoader/Latest.log`; **Copy** puts it on the clipboard for a bug report. **Turn it off** switches the mod off.

![The error details](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/didnt-load-details.png)

---

## JSON files

Some mods keep their options in their own JSON file instead of MelonLoader's settings. For a mod without settings, the **Settings** tab is a JSON editor.

![JSON editor](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/json-open.png)

*Example Config Mod with its file `UserData/ExampleConfigMod/config.json` open.*

1. **The file's path.** Type it and click **Open**. `UserData/MyMod/config.json`, `MyMod/config.json` (looked up in UserData), backslashes or a full Windows path inside the game folder all work.
2. **Browse** for the file.
3. **Open** the path you typed.
4. **Pick a found file…** lists the JSON files under `UserData` and `Mods`; files that mention the mod come first.
5. **The file**, with colours for keys, text, numbers and `true` / `false` / `null`.
6. **Check result**: *Valid JSON*, or the error.

The file is remembered for this mod and opens by itself next time.

![A JSON error](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/json-error.png)

*A second comma after `120` was typed.*

1. **The error** with its line number. A file with an error cannot be saved.
2. **Reset to defaults** loads the file as it was when Mod Manager first opened it (as a draft). **Undo changes** returns to the file as it was opened. **Save changes** checks the file, writes it and keeps the previous version as `.bak` next to it.

- If the file was changed by something else while you edited it, Mod Manager does not overwrite it and tells you.
- **Ctrl+Z** / **Ctrl+Y** undo and redo, **Ctrl+S** saves.
- Only `.json` files inside the game folder can be opened. Mod Manager's own files are protected.

---

## Explore

Browse Nexus Mods for Schedule I without leaving the game.

![Explore](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/explore.png)

*Explore › Top rated.*

1. **Search** by name or author. Click an author's name on a card to see all their mods.
2. **Sort** by best match, most endorsed, most downloaded, last update, newest, name or random.
3. **Categories**, with how many mods each has.
4. **A mod card**: picture, name, author, short description, downloads, endorsements and age. Mods you have are marked *Installed* or *Update*.
5. **Shortcuts**: *Top rated* (most endorsed), *Trending* (new mods of the last 30 days, most downloaded first), *New*, *Updated*, *Surprise me* (a random mix).

Click a card to open the mod:

![A mod in Explore](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/explore-mod.png)

1. **Back** to the list.
2. **Show in My mods** (if you have it), **Open on Nexus**, **Endorse**, and **Download** (or **Update to vX**, or **Manage install** when it already waits for the next start).
3. **About, Versions, Dependencies**: the same tabs as in [My mods](#about).
4. **Requires**: mods this one needs. Missing ones are offered when you install.

---

## Installing, updating, removing

Before anything changes, Mod Manager shows what a download or a file will do:

![Install preview](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/install-preview.png)

*The preview for a mod that is already installed in this exact version.*

1. **What happens**: *Install mod*, *Update mod*, *Already installed* or *Can't install*, with the mod's name and version.
2. **The [security check](Security)** of the file, and whether it is the original from Nexus (*Origin*).
3. **Files to change**: every file, where it goes and what it replaces.

The button at the bottom is **Install** or **Update**, **Install anyway** when the file is made for the other version of the game, or **Close** when there is nothing to do.

Installs, updates and removals **happen at the next start** of the game, before the mods load (a running mod's file cannot be replaced). Until then:

- The mod is listed in My mods as *Installs after restart*, with **Cancel install** (or *Cancel update*, *Cancel removal*).
- The status bar shows **Pending changes · N**, with a list where you can cancel each one, and **Restart now**.
- In a save, *Restart now* saves the game first (host only).

**Removing** a mod (bin button in My mods) deletes its files at the next start. A backup is kept, and you can cancel until then.

---

## Updates

![Updates](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/updates.png)

*All mods are up to date here.*

1. **The summary**: how many updates there are, or *All your mods are up to date*, and when Nexus was last asked.
2. **Install from file** installs a downloaded archive. **Check now** asks Nexus again. With updates available and a connected account, **Update all (N)** appears here: with Premium every update is downloaded in a row; without Premium Mod Manager guides you through one click per mod on Nexus.
3. **Your mods**: available updates first (each with what changed since your version), then your other mods.
4. **The state of each mod**: *Up to date*, *Newer than Nexus*, *Not on Nexus Mods*, or the new version.

New versions are counted on the **Mods** button in the main menu and on **Updates** in the navigation until you have opened Updates. This can be turned off in [Settings](#settings).

Mod Manager & Phone App itself has its own update notice in the main menu; see [Updating Mod Manager itself](#updating-mod-manager-itself) at the top of this page.

---

## Profiles

A profile remembers which of your mods are on, so you can switch between setups.

![Profiles](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/profiles.png)

*One saved profile, "Weekend run", which matches the current setup.*

1. **Import** a profile from a code or a file. **Save current setup** saves the mods you have, and which are on, under a name.
2. **A profile**: its name, how many mods it has and how many are on. *Current setup* when your mods match it. The round pictures show the mods it turns on.
3. **Delete**, **rename**, **save as a file**, **Copy code** and **Apply**.
4. **Your profile**: the one that matches your mods right now, *Custom* if none does, *None* if you have none. Click it to open Profiles.

**Apply** shows exactly which mods turn on or off and applies that after a restart. A profile never deletes a mod.

![Applying a profile](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/profile-preview.png)

*Here nothing changes: all four mods stay on.*

**Copy code** puts the profile on the clipboard as a short text starting with `MMP1:`, to paste in a chat. Mods that are not on Nexus can't travel in a code; save the profile as a file instead. Such a file contains those mods' files: only share it when their authors allow it.

**Import** takes a code or a file. Mods you don't have are listed with a link to Nexus Mods.

![Import a profile](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/profile-import.png)

---

## Security

Every mod file is checked **before it loads**, at every start, before each installation and whenever you like. Files that do something a game mod should not do are turned off until you decide.

![Security](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/security.png)

Everything about it, including what each message means: **[Security](Security)**.

---

## Phone app

While a save is loaded, open the phone (**Tab**) and tap **Settings**, the gear icon. That is Mod Manager:

![The app on the phone](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/phone-home.png)

The phone zooms in and shows the full window, with every page of the main menu version:

![Mod Manager on the phone](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/phone-mymods.png)

*My mods on the phone, during a game.*

- Close it with **×**, **Esc**, right-click or the phone's own button.
- The phone app can be turned off in [Settings](#settings).
- If another phone app leaves the phone screen empty when it closes, Mod Manager brings the home screen back.

---

## Settings

Mod Manager's own options (**Settings** at the bottom of the navigation). Changes apply at once.

![Settings](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/settings-1.png)

1. **Mod Manager**: version, runtime and author.
2. **Reset to defaults** (click twice to confirm) and **Config folder**.
3. **An option**: a preview of what it does, its name and description, and its switch.

| Option | What it does |
|---|---|
| Loaded message | A short message when Mod Manager is ready in a save. |
| Phone app | The app on the in-game phone, and its start animation (*intro animation*). |
| New mod updates | The update count on Mods and Updates. |
| Hide mods without settings | Leaves mods with nothing to configure out of My mods. |
| Full descriptions | Setting descriptions in full, or one line with the rest in a tooltip. |
| Colorful switches / icons | A colour per setting, or all blue. |
| Debug mode | Detailed log entries for bug reports (see [Troubleshooting](Troubleshooting)). |

![Settings: in the game](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/settings-2.png)

*Loaded message, Phone app and New mod updates.*

![Settings: My mods and style](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/settings-3.png)

*Hide mods without settings, Full descriptions, Colorful settings and Debug mode.*

![Settings: tools](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/settings-4.png)

1. **All settings as a list**: every option of Mod Manager in the same editor as My mods.
2. **Tour and Nexus setup**: see the welcome tour again, or connect your Nexus Mods account.
3. **"Mod Manager Download" on Nexus Mods**: lets the button on Nexus send downloads straight to the game. It is turned on at the first start; this button turns it off or on again. Without Premium it is the only way to download into the game.
4. **Startup protection**: opens the [Security](Security) settings.

---

## Keyboard and mouse

| Input | Action |
|---|---|
| Mouse side buttons | Back / forward between pages (not while a dialog, text field or key capture is open, or with unsaved changes) |
| Esc / right-click | Close the top dialog, go back from a mod's page, or close the phone app |
| Ctrl+Z / Ctrl+Y / Ctrl+S | Undo, redo, save in the JSON editor |
| Backspace (while setting a key) | Clear the key binding |
