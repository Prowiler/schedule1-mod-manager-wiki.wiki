
# Dynamic Settings Updates

To allow users to apply settings changes made via the Phone App or the Main Menu Config panel *without* needing to restart the game, your mod can subscribe to the events provided by the Mod Manager & Phone App.

## Event System Overview

When the user clicks the "SAVE" button in either the **Phone App** or the **Main Menu Config panel**, the Mod Manager performs these actions:
1. Saves all current MelonPreferences values to the user's configuration file (`UserData/MelonPreferences.cfg`).
2. Fires a specific event *after* the save is complete:
    *   `ModSettingsEvents.OnPhonePreferencesSaved`: Fired after saving from the **Phone App**.
    *   `ModSettingsEvents.OnMenuPreferencesSaved`: Fired after saving from the **Main Menu Config panel**.

Mods listening to these events can then immediately reload their settings from the updated `MelonPreferences_Entry.Value` properties and apply the changes to their runtime logic.

**Deprecated Event:**
*   `ModSettingsEvents.OnPreferencesSaved`: This event still exists for backward compatibility but is marked `[Obsolete]`. It is **only fired** when saving from the **Phone App** (alongside `OnPhonePreferencesSaved`). Avoid using this in new code; subscribe to the specific events instead.

## Implementation Steps

1.  **Add DLL Reference**: Ensure your project references the correct DLL provided with the Mod Manager & Phone App.

2.  **Add Namespace**: Add the correct `using` statement defined by the Mod Manager.
    *   Required Namespace: `using ModManagerPhoneApp;`

3.  **Subscribe**: In your mod's `OnInitializeMelon()` or a suitable initialization point (after your preferences have been created), subscribe to the relevant event(s). **Crucially, always use a try-catch block** to gracefully handle cases where the Mod Manager is not installed, is disabled, or is an incompatible version.

    ```csharp
    using MelonLoader;
    using ModManagerPhoneApp; // Use the correct namespace

    public class MyCoolMod : MelonMod
    {
        // Assume your MelonPreferences_Entry fields are defined here

        public override void OnInitializeMelon()
        {
            // ... Initialize your mod and create MelonPreferences entries ...

            // Subscribe to the save event(s)
            SubscribeToModManagerEvents();
        }

        private void SubscribeToModManagerEvents()
        {
            // Subscribe to Phone App saves
            try
            {
                ModSettingsEvents.OnPhonePreferencesSaved += HandleSettingsUpdate;
                LoggerInstance.Msg("Successfully subscribed to Mod Manager OnPhonePreferencesSaved event.");
            }
            catch (System.TypeLoadException) { LoggerInstance.Warning("Could not subscribe: Mod Manager DLL likely missing or incompatible."); }
            catch (System.Exception ex) { LoggerInstance.Error($"Error subscribing to OnPhonePreferencesSaved: {ex}"); }

            // Subscribe to Main Menu Config saves
            try
            {
                ModSettingsEvents.OnMenuPreferencesSaved += HandleSettingsUpdate; // Can use the SAME handler if logic is identical
                LoggerInstance.Msg("Successfully subscribed to Mod Manager OnMenuPreferencesSaved event.");
            }
            catch (System.TypeLoadException) { LoggerInstance.Warning("Could not subscribe: Mod Manager DLL likely missing or incompatible."); }
            catch (System.Exception ex) { LoggerInstance.Error($"Error subscribing to OnMenuPreferencesSaved: {ex}"); }

            /*
            // --- Example: Using the DEPRECATED event (NOT RECOMMENDED) ---
            #pragma warning disable CS0618 // Disable obsolete warning for this specific block
            try
            {
                ModSettingsEvents.OnPreferencesSaved += HandleSettingsUpdate_Deprecated; // Use a distinct handler maybe
                LoggerInstance.Msg("Successfully subscribed to DEPRECATED Mod Manager OnPreferencesSaved event.");
            }
            catch (System.TypeLoadException) { LoggerInstance.Warning("Could not subscribe to DEPRECATED event: Mod Manager DLL likely missing or incompatible."); }
            catch (System.Exception ex) { LoggerInstance.Error($"Error subscribing to DEPRECATED OnPreferencesSaved: {ex}"); }
            #pragma warning restore CS0618
            */
        }
        // ... rest of your mod class ...
    ```

4.  **Create Handler Method**: Implement the method(s) that will be called when the event fires. Inside this method:
    *   Re-read the `.Value` property of your relevant `MelonPreferences_Entry` objects.
    *   Apply these updated values to your mod's internal state or logic.

    ```csharp
    private void HandleSettingsUpdate() // Handles BOTH Phone and Menu saves in this example
    {
        LoggerInstance.Msg("Mod Manager saved preferences (Phone or Menu). Reloading settings for My Cool Mod...");
        try
        {
            // Example: Reload settings from MelonPreferences_Entry objects
            // float currentSpeed = MovementSpeedPref.Value;
            // bool featureNowEnabled = EnableFeaturePref.Value;
            // Color uiColor = MyColorPref.Value;
            // MyEnum selectedOption = MyEnumPref.Value;

            // Apply the updated settings within your mod's logic
            // ApplySpeedSetting(currentSpeed);
            // UpdateFeatureState(featureNowEnabled);
            // UpdateUIColor(uiColor);
            // ApplyEnumOption(selectedOption);

            LoggerInstance.Msg("My Cool Mod settings reloaded successfully.");
        }
        catch (System.Exception ex) { LoggerInstance.Error($"Error applying updated settings after Mod Manager save: {ex}"); }
    }

    /*
    // Example handler ONLY for the deprecated event
    private void HandleSettingsUpdate_Deprecated()
    {
        LoggerInstance.Msg("Mod Manager saved preferences (DEPRECATED Event from Phone). Reloading settings...");
        // ... Reload logic ...
    }
    */
    ```

5.  **Unsubscribe (Optional but Recommended)**: In your mod's `OnDeinitializeMelon()` method, unsubscribe from the event(s) to prevent potential memory leaks or errors. Use try-catch blocks here as well.

    ```csharp
    public override void OnDeinitializeMelon()
    {
        // ... Other cleanup ...
        UnsubscribeFromModManagerEvents();
    }

    private void UnsubscribeFromModManagerEvents()
    {
        // Unsubscribe from Phone App saves
        try { ModSettingsEvents.OnPhonePreferencesSaved -= HandleSettingsUpdate; } catch { /* Ignore */ }

        // Unsubscribe from Main Menu Config saves
        try { ModSettingsEvents.OnMenuPreferencesSaved -= HandleSettingsUpdate; } catch { /* Ignore */ }

        /*
        // --- Unsubscribe from DEPRECATED event ---
        #pragma warning disable CS0618
        try { ModSettingsEvents.OnPreferencesSaved -= HandleSettingsUpdate_Deprecated; } catch { /* Ignore */ }
        #pragma warning restore CS0618
        */

        LoggerInstance.Msg("Unsubscribed from Mod Manager save events.");
    }
    ```

## Important Considerations

*   **Subscribe to Correct Events**: Decide if you need to react to saves from the phone, the menu, or both. Subscribe accordingly using `OnPhonePreferencesSaved` and/or `OnMenuPreferencesSaved`.
*   **Idempotency**: Ensure your `HandleSettingsUpdate` logic correctly applies the settings regardless of how many times it's called or which event triggered it (if using a shared handler).
*   **Performance**: If applying settings is computationally expensive, consider ways to optimize or apply changes efficiently within your handler.
*   **User Feedback**: Provide some feedback (e.g., a log message) confirming that settings were reloaded dynamically.

---

↩️ Go back to the [Integration Guide](Integration-Guide) for basic setup details.