# Known Issues

Here are the current limitations and known issues for the Mod Manager & Phone App:

## Restart Required
- Enabling/disabling mods via the main menu **always requires a restart**.
- Settings changes via the phone app may require a restart unless the target mod implements dynamic updates.

## Limited Control Types
- The phone app supports the following UI elements:
  - **Toggle**: Bool
  - **Input Fields**: String, Int, Float
  - **Rebind Button**: KeyCode
- Other types are displayed as raw text input.

## Category Detection
- Categories must follow naming conventions based on the mod's `MelonInfo` name. Incorrect naming will result in the settings not being detected.

## Placeholder Config Tab
- The "Config" tab on the main menu is currently a placeholder and not functional.

For feedback or bug reports, visit the official mod page on Nexus Mods.