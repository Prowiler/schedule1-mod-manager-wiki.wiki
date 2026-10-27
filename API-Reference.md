# API reference

Everything is in one static class:

```csharp
using ModManagerPhoneApp;   // ModSettingsEvents
```

Reference `Mods/ModManager&PhoneApp.dll` from your game folder (see [For mod authors](Mod-Authors#set-up-your-project)). All methods can be called at any time, usually in `OnInitializeMelon` right after creating your entries. Calls with `null` arguments are ignored.

| Member | Since | Purpose |
|---|---|---|
| [`OnSettingsSaved`](#onsettingssaved) | 3.0.0 | Event after every save, with the changed settings |
| [`OnSettingChanged<T>`](#onsettingchanged) | 3.0.0 | Callback when one setting was saved with a new value |
| [`SetGroup`](#setgroup) | 3.0.0 | Own heading for a setting |
| [`SetOrder`](#setorder) | 3.0.0 | Position of a setting |
| [`SetAdvanced`](#setadvanced) | 3.0.0 | Folded *Advanced* section |
| [`ShowWhen`](#showwhen) | 3.0.0 | Show a setting only while a switch is on/off |
| [`AddButton`](#addbutton) | 3.0.0 | Button that runs your code |
| [`ReportProblem`](#reportproblem) | 3.0.0 | Show a problem of your mod to the player |
| [`ClearProblems`](#clearproblems) | 3.0.0 | Remove problems you reported |
| [`MarkRequiresRestart`](#markrequiresrestart) | 3.0.0 | Restart badge for a setting or category |
| [`RequestUIRefresh`](#requestuirefresh) | 2.x | Show values your mod changed in code |
| [`OnPhonePreferencesSaved`](#older-events) | 2.x | *Obsolete*: event after every save |
| [`OnMenuPreferencesSaved`](#older-events) | 2.x | *Obsolete*: event after every save |
| [`OnPreferencesSaved`](#older-events) | 2.x | *Obsolete*: event after every save |

---

## Reacting to saves

### OnSettingsSaved

```csharp
public static event Action<IReadOnlyList<ModSettingsEvents.SettingChange>> OnSettingsSaved;

public sealed class SettingChange
{
    public MelonPreferences_Entry Entry { get; }
    public object OldValue { get; }
    public object NewValue { get; }
}
```

Raised after the player clicked **Save changes** (main menu or phone, it is the same window) and `MelonPreferences.Save()` succeeded. The list holds every setting whose value changed, of **all** mods; filter by `Entry` or `Entry.Category`.

- Not raised when a save changed nothing.
- `Entry.Value` already holds the new value. `OldValue` / `NewValue` are boxed; cast them to the entry's type.
- Runs on the game's main thread. An exception in your handler is logged and does not stop other handlers or the save.

```csharp
ModSettingsEvents.OnSettingsSaved += changes =>
{
    if (changes.Any(c => c.Entry.Category == settings)) ApplySettings();
};
```

### OnSettingChanged

```csharp
public static void OnSettingChanged<T>(MelonPreferences_Entry<T> entry, Action<T> changed);
```

Calls `changed` with the new value each time `entry` was saved with a different value. Register as many callbacks as you like; they run in the order you added them, before `OnSettingsSaved`. Exceptions are logged per callback.

```csharp
ModSettingsEvents.OnSettingChanged(volume, v => audio.volume = v);
```

### Older events

```csharp
[Obsolete] public static event Action OnPhonePreferencesSaved;
[Obsolete] public static event Action OnMenuPreferencesSaved;
[Obsolete] public static event Action OnPreferencesSaved;
```

They still work. In Mod Manager & Phone App 3 the main menu and the phone are the same window, so **all three are raised after every successful save**, wherever the player saved. They are marked `[Obsolete]` (a compiler warning, not an error) because they do not say what changed. Prefer `OnSettingsSaved` or `OnSettingChanged`.

---

## Arranging settings

All four only change how a setting is shown. Values, identifiers and the preference file stay the same.

### SetGroup

```csharp
public static void SetGroup(MelonPreferences_Entry entry, string group);
```

Shows `entry` in its own section with the heading *CATEGORY · GROUP*, below the category's main section. Entries with the same group name share a section. `null` or an empty name puts the entry back into the main section.

### SetOrder

```csharp
public static void SetOrder(MelonPreferences_Entry entry, int order);
```

Sorts `entry` inside its section, lower numbers first. Entries with an order come before entries without; entries without an order keep the order you created them in.

### SetAdvanced

```csharp
public static void SetAdvanced(MelonPreferences_Entry entry, bool advanced = true);
```

Moves `entry` into the section *CATEGORY · ADVANCED*, which always starts folded. Players can open it; Mod Manager remembers that. `SetAdvanced(entry, false)` takes it out again. An advanced entry ignores its group.

### ShowWhen

```csharp
public static void ShowWhen(MelonPreferences_Entry entry, MelonPreferences_Entry<bool> controller, bool whenValue = true);
```

Shows `entry` only while `controller` has the value `whenValue`. It follows the switch as the player flips it, before saving. An entry cannot control itself. Hidden settings keep their value and are saved as usual.

```csharp
ModSettingsEvents.ShowWhen(speed, enabled);          // while "enabled" is on
ModSettingsEvents.ShowWhen(fallback, enabled, false); // while "enabled" is off
```

---

## Buttons

### AddButton

```csharp
public static void AddButton(MelonPreferences_Category category, string title, string buttonLabel, Action onClick, string description = null);
```

Adds a row to `category` with `title`, an optional `description` and a button labelled `buttonLabel`. Clicking the button calls `onClick` immediately on the main thread; it is not a draft and saves nothing. Buttons appear after the settings of the category's main section, in the order you added them.

- `title` empty: the button label is used as the title.
- `buttonLabel` empty or `onClick` null: no button is added.
- The status bar shows *Title: done*, or *Title failed: message* if `onClick` throws (the exception is logged).
- If `onClick` changes setting values, call [`RequestUIRefresh`](#requestuirefresh) afterwards.

```csharp
ModSettingsEvents.AddButton(settings, "Open config folder", "Open", () => Application.OpenURL(folder));
```

---

## Problems

### ReportProblem

```csharp
public static void ReportProblem(string message, bool isError = false);
```

Shows `message` as a warning (or an error with `isError: true`) of **your** mod:

- Dashboard: *Needs attention* lists *Your Mod reports a problem* with the newest message; **Show** opens the list. An error also makes your mod count as *error* in *Setup health*.
- My mods: a mark on your mod, the filter *With errors or warnings*, and your mod's problem list (marked *REPORTED BY THE MOD*).

Rules:

- The problem belongs to the mod (assembly) whose code calls `ReportProblem`. There is no way to report or clear problems for another mod.
- The message is trimmed and shortened to 300 characters.
- Reporting a message that is already listed replaces it (with the new time and level).
- Each mod keeps at most 20 problems; the oldest is dropped first.
- Problems live until you clear them or the game closes. They are not saved.

### ClearProblems

```csharp
public static void ClearProblems(string message = null);
```

Removes all problems your mod reported, or only the one with exactly this `message`.

```csharp
if (configLoaded) ModSettingsEvents.ClearProblems("Config file not found; using the default settings.");
```

---

## Restart and refresh

### MarkRequiresRestart

```csharp
public static void MarkRequiresRestart(MelonPreferences_Entry entry);
public static void MarkRequiresRestart(MelonPreferences_Category category);
```

Marks one setting, or every setting of a category, as taking effect only after the game restarts. The setting gets a restart badge. After saving, the footer says *It applies after you restart the game*, the bar at the bottom of the window says *Restart the game to apply 1 change* with **Restart now**, the Dashboard counts it under *Waiting for restart*, and My mods lists it with the filter *Waiting for restart*. The values are saved at once; your mod reads them at its next start.

A setting whose description contains *restart*, *relaunch*, *reload the game*, *next launch*, *next start* or *after rebooting* is treated the same way without this call.

### RequestUIRefresh

```csharp
public static void RequestUIRefresh();
```

Call it after your mod changed setting values in code (for example after correcting an invalid value, or from an `AddButton` action). The window reloads the values, adds categories created after it was built, and keeps the changes the player is still editing. Safe to call when the window is closed.

---

## Not part of the API

- **Which mod a category belongs to** is detected automatically; see [Which mod a category belongs to](Mod-Authors#which-mod-a-category-belongs-to).
- **Your Nexus page** is set with an assembly attribute, not a call: `[assembly: AssemblyMetadata("NexusModID", "1234")]`; see [Your Nexus page](Mod-Authors#your-nexus-page).
- **Setting types and editors** come from your entry types and validators; see [Settings and types](Settings-And-Types).
- There is no separate API version. The API belongs to Mod Manager; *Since 3.0.0* means Mod Manager & Phone App 3.0.0 or later.
