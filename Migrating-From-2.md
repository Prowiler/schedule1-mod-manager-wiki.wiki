# Migrating from 2.x

Mods built for Mod Manager & Phone App 2.x keep working with Mod Manager & Phone App 3 **without being rebuilt**. The DLL keeps its name (`ModManager&PhoneApp.dll`), its namespace (`ModManagerPhoneApp`) and its assembly version, and nothing was removed from the API.

## What players see differently

| 2.x | 3 |
|---|---|
| Your settings were found only if the category identifier started with your mod name | Categories are matched to the mod that created them, whatever their name ([details](Mod-Authors#which-mod-a-category-belongs-to)). Unmatched ones appear under *Other settings*. |
| Descriptions were not shown | Descriptions are shown under every setting and searched by the search box |
| Separate settings screens in the main menu and on the phone | One window, the same in the main menu and on the phone |
| `bool`, `string`, `int`, `float`, `double`, enums, `KeyCode` and `Color`; other types were not shown | [Many more editors](Settings-And-Types): all number types, sliders for `ValueRange`, vectors, rotations, lists, maps, and TOML text for other types |

Categories are still sorted by their identifier, so `MyMod_01_Main`, `MyMod_02_Audio` keep their order.

## Events

| Event | 2.x | 3 |
|---|---|---|
| `OnPhonePreferencesSaved` | After saving on the phone | After **every** save, `[Obsolete]` |
| `OnMenuPreferencesSaved` | After saving in the main menu | After **every** save, `[Obsolete]` |
| `OnPreferencesSaved` | After saving on the phone | After **every** save, `[Obsolete]` (already obsolete in 2.x) |

Since the main menu and the phone are now the same window, Mod Manager cannot tell them apart, so it raises all three after every save. A mod that listened to only one of them (for example only the phone) now also reloads its settings after saves in the main menu, which is what players expect.

`[Obsolete]` only produces a compiler warning when you rebuild. To get rid of it, switch to the new events, which also tell you what changed:

```csharp
// 2.x
ModSettingsEvents.OnPhonePreferencesSaved += ReloadSettings;
ModSettingsEvents.OnMenuPreferencesSaved += ReloadSettings;

// 3: once, with the settings that changed
ModSettingsEvents.OnSettingsSaved += changes =>
{
    if (changes.Any(c => c.Entry.Category == settings)) ReloadSettings();
};

// 3: or per setting
ModSettingsEvents.OnSettingChanged(enabled, on => ApplyEnabled(on));
```

The new events are not raised when a save changed nothing; the old ones are raised after every save.

## RequestUIRefresh

Works as before: call it after your mod changed setting values in code. Values the player is still editing are kept.

## Optional dependency

The 2.x guide also described Mod Manager as an *optional* dependency (`[assembly: MelonOptionalDependencies("ModManager&PhoneApp")]` and a check of `MelonBase.RegisteredMelons` before subscribing). That still works, because the assembly and type names have not changed.

For new code we recommend a normal, required reference ([set up your project](Mod-Authors#set-up-your-project)): it is simpler, there is nothing to check at runtime, and your settings can only be changed in game with Mod Manager installed anyway.

## New in 3.0.0

- [`OnSettingsSaved`](API-Reference#onsettingssaved) and [`OnSettingChanged<T>`](API-Reference#onsettingchanged)
- [`SetGroup`](API-Reference#setgroup), [`SetOrder`](API-Reference#setorder), [`SetAdvanced`](API-Reference#setadvanced), [`ShowWhen`](API-Reference#showwhen)
- [`AddButton`](API-Reference#addbutton)
- [`ReportProblem`](API-Reference#reportproblem) and [`ClearProblems`](API-Reference#clearproblems)
- [`MarkRequiresRestart`](API-Reference#markrequiresrestart)
- `[assembly: AssemblyMetadata("NexusModID", "…")]` to link your [Nexus page](Mod-Authors#your-nexus-page)

A mod that uses any of these needs Mod Manager & Phone App 3.0.0 or later. Say so on your mod page.
