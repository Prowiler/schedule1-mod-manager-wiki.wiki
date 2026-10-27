# Security

Mods are programs. A mod can do anything a program on your PC can do, so a malicious one is dangerous. Mod Manager checks every mod file **before it loads** and blocks files that do something a game mod should not do.

No security check can guarantee that a file is safe. Install mods from authors and sites you trust; the check is an extra layer, not a replacement for that.

## What is checked, and when

- Every code file (`.dll`, and linked `.netmodule` files) in `Mods`, `Plugins` and `UserLibs`.
- **At every start**, by `ModManager.Core.dll`, before the mods are loaded. A file that is unchanged since its last check is not read again (the result is stored with the file's fingerprint).
- **Before every installation or update**, in the install preview.
- **Whenever you like**, with **Scan again** or **Deep scan** on the Security page.

The check reads the file; it never runs it. It looks at what the code can do: starting programs, downloading and running code, changing system settings or startup entries, reading passwords or browser data, hiding itself, and similar. Every finding names what it saw and where.

The start-up console shows one line per file and the result:

```
MOD MANAGER | STARTUP SECURITY CHECK
Protection: Protect | 15 files in Mods, Plugins and UserLibs
[1/15] Checking Mods/ExampleMod.dll ...
    [OK] No risks found (scanned, 171 ms)
Finished: 15 files checked in 2087 ms.
```

## The Security page

**Security** in the navigation (under *Safety*):

![Security](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/security.png)

1. **The result**: how many files were checked, how many match the original from Nexus, how many are disabled, and whether startup protection is on. **Scan again** checks all files with the normal limits; **Deep scan** gives complex files more time.
2. **Startup protection**: *Protect*, *Warn only* or *Off* (see [below](#startup-protection)).
3. **What gets blocked** (the three kinds of findings Protect blocks) and **How protection works** (a short explanation). Click to open.
4. **Every checked file**, grouped into *Mods*, *Plugins*, *Libraries* and *Mod Manager*, with its result (*No risks*, a finding, *Not fully checked*, *Blocked*) and where it comes from (*Matches Nexus*, *Origin unknown*, *Not on Nexus*, *Mod Manager*).

Click a file for its details:

![A checked file](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/security-file.png)

*Auto Clear Completed Deals: no risks, origin not verified yet.*

1. **The file and its result**, here *No risks found in this file*.
2. **Trust**, **Block** and **Verify with Nexus** (see the table).
3. **Nexus page** and **Copy report**.
4. **Details**: *Findings* (what was found, with evidence), *Origin* (whether the file matches Nexus), *Notes* (normal things many mods do, for information) and *File* (path, size, fingerprints). Click a heading to open it.

| Button | What it does |
|---|---|
| **Trust** / **Remove trust** | Accept this exact file (its fingerprint) despite its findings. A changed file is checked again. |
| **Block** / **Restore** | Turn the file off (`.disabled`) or back on, effective after a restart. |
| **Verify with Nexus** | Downloads the author's file from Nexus and compares it with yours. *Matches* means it is the unchanged original. Needs a connected [Nexus account](Nexus-Account); without Premium the download is started on the Nexus website. |
| **Nexus page** | Opens the mod on Nexus Mods. |
| **Copy report** | Copies the full result for a bug report or to ask someone. |


## Startup protection

| Mode | At start-up |
|---|---|
| **Protect** (default) | Files in the selected categories are turned off (`.dll` → `.dll.disabled`) before they can load. You decide in the main menu. |
| **Warn only** | Nothing is turned off; findings are shown. |
| **Off** | No check at start-up. Manual scans and the check before installations still work. |

**What gets blocked** in Protect mode:

| Category | Meaning |
|---|---|
| Known threat matches | The file is a known malicious file. |
| High-risk behavior | The code does something dangerous (for example starts a program it downloaded). |
| Incomplete inspections | Part of the code could not be checked (it is too complex, packed, or calls native code that can't be followed). This alone is **not** a malware verdict. |

Blocking never deletes anything; **Restore** brings a file back. Files that MelonLoader loads before Mod Manager Core (plugins and UserLibs) can only be blocked for the next start.

### When a file was turned off at start-up

The main menu shows which files were turned off and why, before you load a save. Playing without a mod can remove its items or data from that save, so the game's menu waits until you decide:

- **Enable & restart**: accept this exact file and restart.
- **Keep disabled**: play without it.
- **Verify with Nexus**: compare it with the original first.

A file that is the unchanged original from Nexus is not turned off just because its inspection was incomplete. Findings of high-risk behavior are always shown, wherever the file comes from: an original file proves where it comes from, not that it is harmless.

## Installing

Every installation shows the check result in the preview. A file with high-risk findings or an incomplete check needs your explicit confirmation (a red button) before it is installed.

## Privacy

- The check runs on your PC. Files are not uploaded anywhere.
- **Verify with Nexus** downloads the original file from Nexus Mods to compare it; nothing of yours is sent.
- Mod Manager contacts Nexus Mods for mod information, update checks, matching your installed mods and origin checks, also in the background and without a connected account (mod names and authors, IDs or file hashes and normal connection data).
- Pictures come from Nexus Mods and other image hosts (avatars, pictures in mod descriptions, video thumbnails); those hosts receive the request and normal connection data.
- Your API key is stored encrypted on your PC and only sent to Nexus Mods.
- There is no telemetry and no automatic upload of mods, saves or logs. Nexus Mods has its own [privacy policy](https://help.nexusmods.com/article/20-privacy-policy).
