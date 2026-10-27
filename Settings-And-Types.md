# Settings and types

Mod Manager picks an editor for every `MelonPreferences` entry from its **type** and its **validator**. You do not have to do anything for this; this page shows what players will see, so you can choose types that are easy to edit.

The pictures show Mod Manager's own examples. Turn on *Settings → Debug mode* and restart the game, and Mod Manager adds a group **Debug Types** with one setting of every kind to its own settings in My mods, so you can try each editor. None of them has any effect.

## What every setting has

```csharp
category.CreateEntry(
    identifier:   "Speed",               // key in MelonPreferences.cfg, keep it stable
    default_value: 5,                    // used by "Reset to defaults"
    display_name: "Speed",               // the title in Mod Manager
    description:  "How fast it works.",  // shown under the title, searched by the search box
    is_hidden:    false,                 // true = never shown
    validator:    new ValueRange<int>(1, 10));
```

- Without a display name, the identifier is shown.
- Descriptions are shown in full by default. Players who turn off *Settings → Show Full Descriptions* get compact rows that end in "…", with the full text as a tooltip.
- A row with an unsaved change gets a bar on its left edge (red while the value is invalid) and an undo button. A setting that differs from its default can be reset on its own or with **Reset group**.

## Simple values

![Text, numbers, sliders and a switch](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/types-simple.png)

| Type | Editor |
|---|---|
| `bool` | Switch |
| `string` | Text field. The expand button opens a larger editor for long text. |
| `int`, `long`, `short`, `byte`, `uint`, `ulong`, `ushort`, `sbyte` | Number field (whole numbers) |
| `float`, `double`, `decimal` | Number field (decimals, with `.` as the separator) |
| any number with a `ValueRange<T>` validator | **Slider** plus number field, limited to the range |

Numbers are checked as the player types. A value the field cannot read, or one your validator refuses, is shown in red and cannot be saved.

## Choices, keys and colours

![Choices, key, colour, vectors and a rotation](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/types-choices.png)

| Type | Editor |
|---|---|
| `enum` | Dropdown with all values |
| `[Flags] enum` | Dropdown with the single named values. A combination without a name of its own (`Bags | Jars`) cannot be stored by MelonLoader, so such a setting is not shown. |
| `KeyCode` | Button. Click it, then press a key or mouse button. **Esc** cancels, **Backspace** clears it (*Not set*). |
| `Color` | Colour field with its hex value. Click it for an editor with before/after swatches, R, G, B and A sliders (0-255) and a hex field (`#RRGGBB` or `#RRGGBBAA`). |

Enum values are shown with `_` replaced by a space. A friendlier name can be given with `[Description("…")]` (`System.ComponentModel`) or `[Display(Name = "…")]` (`System.ComponentModel.DataAnnotations`):

```csharp
public enum Difficulty
{
    [Description("Relaxed (no fines)")] Relaxed,
    Normal,
    Very_Hard          // shown as "Very Hard"
}
```

## Vectors and rotations

| Type | Editor |
|---|---|
| `Vector2`, `Vector3`, `Vector4` | One field per axis (X, Y, Z, W) |
| `Vector2Int`, `Vector3Int` | One field per axis, whole numbers |
| `Quaternion` | Three angles in degrees (X, Y, Z) |
| `Rect` | X, Y, W (width), H (height) |
| your own `struct` with only 1-4 `float` fields | One field per field, labelled with the field names |

Dragging an axis letter left or right changes its value; hold **Shift** for bigger steps, **Ctrl** or **Alt** for finer ones.

## Lists and maps

![Lists and maps](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/types-lists.png)

A list or map shows its size (*› 3 items*). Click it to open the item editor:

![An open list](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/types-list-open.png)

![An open map](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/types-map-open.png)

| Type | Editor |
|---|---|
| `List<T>` or `T[]` of a simple type (text, number, `bool`, enum) | One row per item. Edit items in place, move them with the arrows, remove them with **×**, add them with **+ Add item**. |
| `Dictionary<K, V>` with simple `K` and `V` | One row per pair (*key = value*), with **×** and **+ Add item**. |
| `Dictionary<K, bool>` | **Chips**: one toggle per key (*1 of 2 on*). A map that starts empty gets the item editor instead, so keys can be added. |

Problems (a value that cannot be read, a key used twice) are shown in red, and in the summary while the list is closed (*3 items · 1 problem*). Lists and maps with more than 200 items are edited as text instead.

## Everything else

![Switch map and a custom type](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/types-other.png)

Any other type MelonLoader can store (your own classes, nested lists, …) is edited as **TOML text**, the same text MelonLoader writes into `MelonPreferences.cfg`. Short values fit in one line; the expand button opens a larger editor. The text is checked as the player types, and only a value that reads back exactly the same can be saved.

A type that cannot be written as text and read back unchanged is **not shown at all**. MelonLoader writes all mods' settings in one go, so a value it cannot store would make saving fail for every mod; Mod Manager never lets that happen.

## Tips

- Prefer a `ValueRange` over a plain number when there are limits; players cannot save a value outside them.
- Prefer an `enum` over a `string` when only certain values make sense.
- Use your own validator (`ValueValidator`) for other rules. Mod Manager calls `IsValid` before saving and shows *This value does not meet the mod's requirements.* when it returns false.
- If your validator changes a value instead of refusing it, Mod Manager does not save it and tells the player what your mod would keep instead.
- Settings marked `is_hidden: true` are never shown, not even in the *Other settings* list.
