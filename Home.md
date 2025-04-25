# Integration Guide

Follow these steps to integrate your mod with the Mod Manager & Phone App:

## Requirements
1. **MelonPreferences**: Your mod must use the MelonPreferences system for settings.
   - Use `MelonPreferences.CreateCategory()` to register settings categories.
   - Use `MelonPreferences_Category.CreateEntry<T>()` to define settings entries.

2. **DLL Reference**: Ensure your mod references the updated `ModManager&PhoneApp.dll` (v1.7.2+).

## Setting Up Categories
The in-game Phone App detects settings categories based on your mod's `MelonInfo` name. Use your mod name as a prefix for category identifiers.

### Example Setup:
```c#
[assembly: MelonInfo(typeof(MyModNamespace.MyModClass), "My Cool Mod", "1.0.0", "Your Name")]

// Create categories with proper naming conventions
var category = MelonPreferences.CreateCategory("MyCoolMod_Main", "Main Settings");
var setting = category.CreateEntry<bool>("EnableFeature", true, "Enable Cool Feature");
```

### Good Examples:
- `MyCoolMod_MainSettings`
- `MyCoolMod_Visuals`

### Bad Examples:
- `VisualSettings` (Does not start with mod name)

## Supported Setting Types
- **Bool**: Displayed as a toggle.
- **String, Int, Float**: Displayed as input fields.
- **KeyCode**: Displayed as rebind buttons.

Other types default to raw text input.

## Category Sorting
Use numerical prefixes to control the display order:
```c#
var catMain = MelonPreferences.CreateCategory("MyCoolMod_01_Main", "Main Settings");
var catVisuals = MelonPreferences.CreateCategory("MyCoolMod_02_Visuals", "Visual Settings");
```

## Hiding Settings
Hide settings using the `IsHidden: true` parameter:
```c#
category.CreateEntry<int>("InternalCounter", 0, IsHidden: true);
```

Move on to [Dynamic Settings Updates](Dynamic-Settings-Updates) for advanced features.