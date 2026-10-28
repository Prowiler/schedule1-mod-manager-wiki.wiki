# For mod authors

Mod Manager shows the settings of **every** MelonLoader mod. If your mod uses `MelonPreferences`, players can already change its settings in the main menu and on the phone, without you doing anything.

This page shows what you get for free, how to make your settings look their best, and how to use the Mod Manager API when you want more. The API is optional.

- [Settings and types](Settings-And-Types): which setting types get which editor, and how to name and describe them.
- [API reference](API-Reference): every method and event of `ModSettingsEvents`.
- [Migrating from 2.x](Migrating-From-2): what changed for mods that already use the API.

## Without the API

Use `MelonPreferences` as usual:

```csharp
public override void OnInitializeMelon()
{
    var settings = MelonPreferences.CreateCategory("ExampleMod", "Example Mod");
    enabled = settings.CreateEntry("Enabled", true, "Enable the feature", "Turns the feature on.");
    speed = settings.CreateEntry("Speed", 5, "Speed", "How fast it works.", validator: new ValueRange<int>(1, 10));
}
```

Mod Manager then:

- lists your mod in **My mods** with its settings, using the display names and descriptions you gave;
- picks an editor for each type: a switch for `bool`, a slider for numbers with a `ValueRange`, a dropdown for enums, and [many more](Settings-And-Types);
- checks values with your validator before saving, and offers **Reset to defaults** (your `DefaultValue`s);
- only saves when the player clicks **Save changes** (`MelonPreferences.Save()`); until then every change is a draft;
- marks settings whose description mentions a restart and lists them under *Waiting for restart* after saving.

Your mod reads `entry.Value` as always. After a save the entries hold the new values. If your mod only reads them at start-up, the new values apply after a restart; to apply them at once, use [`OnSettingChanged` or `OnSettingsSaved`](#react-to-changes).

### Which mod a category belongs to

Mod Manager works out which mod created each category, so your settings show up under your mod, even if the category name has nothing to do with the mod name. In this order:

1. **Creation**: the mod whose code created the category (recorded when it is created).
2. **Fields**: categories and entries kept in fields of your `MelonMod` class.
3. **Name**: the category identifier starts with your mod name or assembly name (letters and digits only, case ignored, at least 4 characters). `ExampleMod_Audio` belongs to *Example Mod*.

Categories no rule can match are listed under **Other settings** in My mods. They stay editable there.

### Your Nexus page

Tell Mod Manager your Nexus Mods ID and it links your mod to its page (About, Versions, update checks, **Mod page** button) without guessing by name:

```csharp
[assembly: System.Reflection.AssemblyMetadata("NexusModID", "1234")]
```

The number is the one in your mod's address: `nexusmods.com/schedule1/mods/1234`. Without it, Mod Manager looks for your mod on Nexus by name and author, which usually works but can pick the wrong mod for common names.

### Mods without MelonPreferences

If your mod keeps its options in its own JSON file, players can edit it in My mods with the built-in JSON editor (with syntax check, undo and reset). Files under `UserData` and `Mods` can be opened. Files whose path contains your mod's name are suggested first, so a path like `UserData/ExampleMod/config.json` works best. See [JSON files](Features#json-files).

## With the API

Reference Mod Manager directly. Players install it anyway, and one file works for both IL2CPP and Mono.

### Set up your project

1. Install Mod Manager & Phone App 3 into your game.
2. Add a reference to `Mods/ModManager&PhoneApp.dll` from your game folder. Do **not** copy it into your build output and do not ship it with your mod.

   ```xml
   <Reference Include="ModManager&amp;PhoneApp">
     <HintPath>$(GameDir)\Mods\ModManager&amp;PhoneApp.dll</HintPath>
     <Private>false</Private>
   </Reference>
   ```

3. Add `using ModManagerPhoneApp;`.
4. Tell players on your mod page that **Mod Manager & Phone App is required**, and add it as a requirement on Nexus.

The DLL targets .NET Framework 4.7.2 (`net472`), with the assembly name `ModManager&PhoneApp` and the assembly version `1.0.0.0`, the same as in 2.x. A mod built against an older version keeps loading with newer ones. The API is versioned with Mod Manager itself: a feature listed here as *new in 3.0.0* needs Mod Manager 3.0.0 or later.

If Mod Manager is missing, your mod does not load and MelonLoader logs a missing assembly. Mod Manager itself explains this to players as *A required mod is missing*.

**License:** you may build against `ModManager&PhoneApp.dll`, copy the code examples from this wiki into your mod under any license you like, and name Mod Manager as a requirement. You may not ship its files with your mod. Details: [License](LICENSE), *Mod authors*.

### The example

This mod uses everything the API offers.

```csharp
using MelonLoader;
using MelonLoader.Preferences;
using ModManagerPhoneApp;

[assembly: MelonInfo(typeof(ExampleMod.Core), "Example Mod", "1.0.0", "You")]
[assembly: MelonGame("TVGS", "Schedule I")]
[assembly: System.Reflection.AssemblyMetadata("NexusModID", "1234")]

namespace ExampleMod
{
    public enum Mode { Relaxed, Normal, Hardcore }

    public sealed class Core : MelonMod
    {
        MelonPreferences_Category settings;
        MelonPreferences_Entry<bool> enabled, music, verbose;
        MelonPreferences_Entry<int> speed;
        MelonPreferences_Entry<float> volume;
        MelonPreferences_Entry<Mode> mode;
        MelonPreferences_Entry<string> language;

        public override void OnInitializeMelon()
        {
            settings = MelonPreferences.CreateCategory("ExampleMod", "Example Mod");
            enabled = settings.CreateEntry("Enabled", true, "Enable the feature", "Turns the feature on. Speed only shows while it is on.");
            speed = settings.CreateEntry("Speed", 5, "Speed", "How fast it works.", validator: new ValueRange<int>(1, 10));
            mode = settings.CreateEntry("Mode", Mode.Normal, "Mode", "Relaxed, Normal or Hardcore.");
            language = settings.CreateEntry("Language", "English", "Language", "Takes effect after a restart.");
            music = settings.CreateEntry("Music", true, "Music", "Plays the mod's music.");
            volume = settings.CreateEntry("Volume", .8f, "Volume", "Music volume.", validator: new ValueRange<float>(0f, 1f));
            verbose = settings.CreateEntry("VerboseLog", false, "Verbose log", "Writes more detail to the log.");

            // How the settings are shown.
            ModSettingsEvents.ShowWhen(speed, enabled);              // Speed only while "Enable the feature" is on
            ModSettingsEvents.SetGroup(music, "Audio");              // own "Audio" heading
            ModSettingsEvents.SetGroup(volume, "Audio");
            ModSettingsEvents.SetOrder(music, 0);                    // Music first, then Volume
            ModSettingsEvents.SetOrder(volume, 1);
            ModSettingsEvents.SetAdvanced(verbose);                  // folded "Advanced" section
            ModSettingsEvents.MarkRequiresRestart(language);         // restart badge
            ModSettingsEvents.AddButton(settings, "Reload config", "Reload", ReloadConfig, "Reads the config file again.");

            // Apply changes at once.
            ModSettingsEvents.OnSettingChanged(enabled, on => LoggerInstance.Msg("Feature " + (on ? "on" : "off")));
            ModSettingsEvents.OnSettingsSaved += changes =>
            {
                foreach (var change in changes)
                    LoggerInstance.Msg(change.Entry.Identifier + ": " + change.OldValue + " -> " + change.NewValue);
            };

            // Tell the player about a problem of this mod.
            ModSettingsEvents.ReportProblem("Config file not found; using the default settings.");
        }

        void ReloadConfig()
        {
            ModSettingsEvents.ClearProblems();
            LoggerInstance.Msg("Config reloaded");
        }
    }
}
```

This is how it looks in My mods:

![Example Mod settings](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/ex-settings.png)

*The top of Example Mod's Settings tab.*

1. **Enable the feature** controls **Speed** (`ShowWhen`): Speed is only shown while the switch is on.
2. **Language** has a restart badge on its icon (`MarkRequiresRestart`).
3. **Reload config** is a button row (`AddButton`) at the end of the main section.
4. **EXAMPLE MOD · AUDIO** is the group from `SetGroup`; Music comes before Volume (`SetOrder`).

![Audio group and Advanced section](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/ex-settings-bottom.png)

*Scrolled down.*

1. The **Audio** group with its two settings.
2. The **Advanced** section (`SetAdvanced`). It starts folded; here it was opened.

## Arrange your settings

| Call | Effect |
|---|---|
| `SetGroup(entry, "Audio")` | Shows the setting under its own heading *EXAMPLE MOD · AUDIO*. Settings with the same group name stay together. |
| `SetOrder(entry, 0)` | Position inside its section, lower first. Settings without an order follow, in the order you created them. |
| `SetAdvanced(entry)` | Moves the setting into the folded *ADVANCED* section of its category. |
| `ShowWhen(entry, controller)` | Shows the setting only while the `bool` setting `controller` is on (or off: `ShowWhen(entry, controller, false)`). |

`ShowWhen` follows the switch as the player flips it, before saving. Turning *Enable the feature* off hides *Speed* immediately:

![Speed is hidden while the feature is off](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/ex-speed-hidden.png)

1. *Enable the feature* was switched off and **Speed** disappeared at once.
2. The change is not saved yet; the footer offers **Save changes**.

Several categories of one mod are shown one below the other, each with its own heading. Long categories start folded when a mod has more than one; *Advanced* always starts folded. Players can fold and unfold every heading, and Mod Manager remembers it.

## Restart settings

Some settings only work after the game restarts. Mark them:

```csharp
ModSettingsEvents.MarkRequiresRestart(language);   // one setting
ModSettingsEvents.MarkRequiresRestart(settings);   // every setting of a category
```

A description that mentions a restart (for example *"Takes effect after a restart."*) is recognised as well. These settings get a restart badge on their icon. After saving, the footer says *It applies after you restart the game*, the bar at the bottom offers **Restart now**, and the Dashboard lists the change under *Waiting for restart*:

![A saved restart setting](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/ex-restart.png)

1. **Language** was changed to *Deutsch* and saved.
2. The footer: *1 change saved · It applies after you restart the game.*
3. The status bar: *Restart the game to apply 1 change* with **Restart now**.

## Buttons

`AddButton` adds a row with a button to a category. Clicking it runs your code at once; it does not save anything and is not a draft.

```csharp
ModSettingsEvents.AddButton(settings, "Reset progress", "Reset", ResetProgress, "Starts the mod's progress over.");
```

The button text is yours (*Reload*, *Reset*, *Open folder*…). Buttons appear after the settings of their category. Your code runs on the game's main thread. The status bar at the bottom of the window then says *Reload config: done*; if your code throws, it says *Reload config failed: …* and the exception is written to the log, so it cannot break the window. If your action changes setting values, call `RequestUIRefresh()` afterwards so the window shows them.

## React to changes

Two ways, use whichever fits:

```csharp
// One setting: called with the new value after it was saved with a different value.
ModSettingsEvents.OnSettingChanged(enabled, on => feature.SetActive(on));

// Every save: the list of settings that changed, with old and new values.
ModSettingsEvents.OnSettingsSaved += changes =>
{
    foreach (var change in changes)
        if (change.Entry.Category == settings) ApplySettings();
};
```

- Both run after `MelonPreferences.Save()`, on the main thread, so `entry.Value` already holds the new value.
- Saving in the main menu and on the phone is the same; there is one event for both.
- `OnSettingsSaved` receives the changes of **all** mods. Filter by `change.Entry` or `change.Entry.Category`.
- Nothing is raised when a save changed nothing. **Reset to defaults** only fills in drafts; the events follow when the player saves.

## Report problems

```csharp
ModSettingsEvents.ReportProblem("Config file not found; using the default settings.");          // warning
ModSettingsEvents.ReportProblem("Could not find the game's bank; the mod is turned off.", true);  // error
ModSettingsEvents.ClearProblems();                                                                // all of yours
ModSettingsEvents.ClearProblems("Config file not found; using the default settings.");          // just this one
```

Reported problems appear until you clear them or the game restarts:

- on the Dashboard under *Needs attention*; **Show** opens them;
- in My mods as a mark on your mod (red circle for errors, yellow triangle for warnings), in the *With errors or warnings* filter, and in your mod's problem list, marked *REPORTED BY THE MOD*, next to the warnings and errors your mod logged.

![A reported problem on the Dashboard](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/ex-dashboard.png)

*The Dashboard's Needs attention: "Example Mod reports a problem" with the newest message. **Show** opens the list below.*

![The mod's problem list](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/ex-problem-log.png)

*The mod's problem list. Problems your mod reported are marked REPORTED BY THE MOD; warnings and errors it logged are listed too.*

Messages longer than 300 characters are shortened. Reporting the same message again replaces the older one, and a mod keeps at most 20 reported problems (the oldest go first).

A problem always belongs to the mod whose code calls `ReportProblem`. A mod cannot report or clear problems of another mod. Use it for things the player can act on; errors in your log are shown in My mods anyway.

## Change settings from code

If your mod changes a setting value itself (for example after correcting an invalid value), call:

```csharp
ModSettingsEvents.RequestUIRefresh();
```

The window then shows the new values. Changes the player is still editing are kept.

## Good practice

- Give every category and entry a **display name** and a **description**. The description is shown under the setting and searched by the search box.
- Use a `ValueRange` for numbers with limits: players get a slider and cannot save values outside it.
- Keep identifiers stable. They are the keys in `MelonPreferences.cfg`; renaming one loses the player's value.
- Hide internal values with `is_hidden: true`. Hidden entries are never shown.
- Test your settings in My mods once: open your mod, change each setting, save, and check the log.
