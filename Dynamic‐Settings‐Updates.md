# Dynamic Settings Updates

To allow settings to apply live without restarting the game, implement dynamic updates using the `OnPreferencesSaved` event.

## Subscribing to Events
Subscribe to the `OnPreferencesSaved` event in your mod:
```c#
try
{
    ModManagerPhoneApp.ModSettingsEvents.OnPreferencesSaved += HandleSettingsUpdate;
    LoggerInstance.Msg("Subscribed to Mod Manager save event.");
}
catch (Exception ex)
{
    LoggerInstance.Warning($"Could not subscribe to event: {ex.Message}");
}
```

Define the event handler:
```c#
private void HandleSettingsUpdate()
{
    // Reload your settings from their `.Value` property.
    LoggerInstance.Msg("Settings updated!");
}
```

Unsubscribe during deinitialization:
```c#
try
{
    ModManagerPhoneApp.ModSettingsEvents.OnPreferencesSaved -= HandleSettingsUpdate;
    LoggerInstance.Msg("Unsubscribed from Mod Manager save event.");
}
catch { }
```

## Limitations
- If your mod does not handle this event, users will need to restart the game for settings to apply.
- Ensure correct exception handling to avoid crashes if `ModManager&PhoneApp.dll` is missing.

Go back to the [Integration Guide](Integration-Guide) for initial setup.