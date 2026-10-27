# Troubleshooting

## There is no Mods button in the main menu

- Check that both files are in place: `Mods/ModManager&PhoneApp.dll` and `Plugins/ModManager.Core.dll`.
- Keep only **one** Mod Manager file in `Mods`. Remove older copies (for example a second `ModManagerPhoneApp.dll`).
- Check that MelonLoader 0.7 is installed and loads mods at all (a console window opens at game start).
- Look in `MelonLoader/Latest.log` for lines with `Mod Manager`.

## A mod doesn't load

Open the Dashboard or the mod in My mods and click **Why?** / **Why didn't it load?**. Mod Manager explains the cause and what to do; see [Mods that didn't load](Features#mods-that-didnt-load). The most common causes:

- **Made for another game version**: the game was updated and the mod was not. Update it or wait for the author.
- **A required mod is missing**: install what it names. The mod's **Dependencies** tab lists its requirements.
- **Wrong game version (IL2CPP / Mono)**: many mods have separate files for each. The **Versions** tab shows which file fits your game.

## A mod was turned off at start-up

The [security check](Security) turned it off. The main menu tells you which file and why, and lets you **Enable & restart**, **Keep disabled** or **Verify with Nexus**. You can also restore it later on the Security page.

## My settings change doesn't do anything

- Click **Save changes**. Unsaved changes are drafts.
- Settings with a restart badge only take effect after the game restarts. Saved ones are listed under *Waiting for restart* on the Dashboard; **Restart now** at the bottom of the window restarts the game.
- Some mods only read their settings when the game starts or a save loads. That is up to the mod.

## Downloads don't work

- Connect your [Nexus account](Nexus-Account).
- Without Premium, downloads start on the Nexus website with **Mod Manager Download**. Make sure it is turned on in Settings.
- *Couldn't reach Nexus Mods*: check your internet connection and try **Check now** / **Retry**.

## The phone screen is empty or the app is missing

- The phone app can be turned off: *Settings → Phone app*.
- Mods that replace the whole phone may not leave room for other apps.
- If a phone app leaves the screen empty after closing, Mod Manager restores the home screen; open the phone again.

## Reporting a bug

Please include:

1. **What you did** and **what happened** (a screenshot helps).
2. The **log**: `MelonLoader/Latest.log` from the game folder (Dashboard → **Logs** opens the folder). For more detail, turn on *Settings → Debug mode*, restart the game, reproduce the problem and send the new log. API keys and passwords are removed from the log automatically.
3. The **report**: Dashboard → **Report** copies a summary of your setup (versions and mods) to the clipboard.

Post it in the **Bugs** tab on the [Nexus page](https://www.nexusmods.com/schedule1/mods/397).
