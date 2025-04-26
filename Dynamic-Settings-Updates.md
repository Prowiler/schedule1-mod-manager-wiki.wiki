# Dynamic Settings Updates

To allow users to apply settings changes made via the Phone App or the Main Menu Config panel *without* needing to restart the game, your mod can subscribe to the events provided by the Mod Manager & Phone App. This allows for a much smoother user experience.

## Event System Overview

When the user clicks the "SAVE" button in either the **Phone App** or the **Main Menu Config panel**, the Mod Manager performs these actions:
1. Saves all current MelonPreferences values to the user's configuration file (`UserData/MelonPreferences.cfg`).
2. Fires a specific event *after* the save is complete:
    *   `ModSettingsEvents.OnPhonePreferencesSaved`: Fired after saving from the **Phone App**.
    *   `ModSettingsEvents.OnMenuPreferencesSaved`: Fired after saving from the **Main Menu Config panel**.

    *   `ModSettingsEvents.RequestUIRefresh()`: Can be executed after editing a MelonPreference to update both, Main Menu and App. The most common use case for this would be a regex check on strings, to dynamically show the user the result after you have applied your own checks.

Mods listening to these events can then immediately reload their settings from the updated `MelonPreferences_Entry.Value` properties and apply the changes to their runtime logic.

**Deprecated Event:**
*   `ModSettingsEvents.OnPreferencesSaved`: This event still exists for backward compatibility but is marked `[Obsolete]`. It is **only fired** when saving from the **Phone App** (alongside `OnPhonePreferencesSaved`). Avoid using this in new code; subscribe to the specific events instead.

## Standard Implementation

This assumes the Mod Manager & Phone App DLL is present and loaded correctly (either as a required dependency or a correctly installed optional one).

1.  **Add DLL Reference**: Ensure your C# project references the correct DLL provided with the Mod Manager & Phone App. This allows you to access its types during development.

2.  **Add Namespace**: Add the required `using` statement at the top of your mod's C# file.
    *   Required Namespace: `using ModManagerPhoneApp;`

3.  **Subscribe in `OnInitializeMelon`**: Subscribe to the desired event(s). Using a `try-catch` block is **highly recommended** even if the dependency is required, as it protects against potential runtime errors during the subscription process.

    ```csharp
    using MelonLoader;
    using System;
    using ModManagerPhoneApp; // Use the correct namespace

    public class MyCoolMod : MelonMod
    {
        // Assume your MelonPreferences_Entry fields are defined here

        public override void OnInitializeMelon()
        {
            // ... Initialize your mod and create MelonPreferences entries ...
            LoggerInstance.Msg("Initializing MyCoolMod...");

            // Subscribe to the save event(s)
            SubscribeToModManagerEvents();

            LoggerInstance.Msg("MyCoolMod Initialization complete.");
        }

        private void SubscribeToModManagerEvents()
        {
            LoggerInstance.Msg("Attempting to subscribe to Mod Manager events...");
            // Subscribe to Phone App saves
            try
            {
                ModSettingsEvents.OnPhonePreferencesSaved += HandleSettingsUpdate;
                LoggerInstance.Msg("Successfully subscribed to OnPhonePreferencesSaved event.");
            }
            // Catch potential runtime errors during subscription
            catch (Exception ex) 
            { 
                LoggerInstance.Error($"Error subscribing to OnPhonePreferencesSaved: {ex}"); 
            }

            // Subscribe to Main Menu Config saves
            try
            {
                ModSettingsEvents.OnMenuPreferencesSaved += HandleSettingsUpdate; // Can use the SAME handler
                LoggerInstance.Msg("Successfully subscribed to OnMenuPreferencesSaved event.");
            }
            catch (Exception ex) 
            { 
                LoggerInstance.Error($"Error subscribing to OnMenuPreferencesSaved: {ex}"); 
            }

            /* Optional: Subscribe to deprecated event (Not Recommended)
            #pragma warning disable CS0618
            try { ModSettingsEvents.OnPreferencesSaved += HandleSettingsUpdate_Deprecated; } catch (Exception ex) { ... }
            #pragma warning restore CS0618
            */
        }
        // ... handler method and potentially unsubscribe method ...

        private void HandleSettingsUpdate() 
        {
           // Implementation below
        }

        /* Optional handler for deprecated event
        private void HandleSettingsUpdate_Deprecated() 
        {
           // Implementation below
        }
        */

        // Unsubscribe method needed - see step 5
        private void UnsubscribeFromModManagerEvents()
        {
           // Implementation below
        }

        public override void OnDeinitializeMelon()
        {
            // ... Other cleanup ...
            UnsubscribeFromModManagerEvents();
        }
    }
    ```

4.  **Create Handler Method**: Implement the method that will be called when the event fires. Inside this method:
    *   Re-read the `.Value` property of your relevant `MelonPreferences_Entry` objects.
    *   Apply these updated values to your mod's internal state or logic.

    ```csharp
    // Add this method inside your MelonMod class (e.g., MyCoolMod)
    private void HandleSettingsUpdate() // Can be static if it only accesses static fields/methods
    {
        // Use LoggerInstance if non-static, or Melon<MyCoolMod>.Logger if static
        LoggerInstance.Msg("Mod Manager saved preferences. Reloading settings..."); 
        try
        {
            // Example: Reload settings from MelonPreferences_Entry objects
            // float currentSpeed = MovementSpeedPref.Value;
            // bool featureNowEnabled = EnableFeaturePref.Value;
            
            // Apply the updated settings within your mod's logic
            // ApplySpeedSetting(currentSpeed);
            // UpdateFeatureState(featureNowEnabled);

            LoggerInstance.Msg("Settings reloaded successfully.");
        }
        catch (System.Exception ex) { LoggerInstance.Error($"Error applying updated settings after save: {ex}"); }
    }

    /* Optional handler implementation for deprecated event
    private void HandleSettingsUpdate_Deprecated()
    {
        LoggerInstance.Msg("Mod Manager saved preferences (DEPRECATED Event from Phone). Reloading settings...");
        // ... Reload logic similar to HandleSettingsUpdate ...
    }
    */
    ```

5.  **Unsubscribe (Recommended)**: In `OnDeinitializeMelon`, unsubscribe from the events. Use `try-catch` here as well.

    ```csharp
    // Add this method inside your MelonMod class (e.g., MyCoolMod)
    private void UnsubscribeFromModManagerEvents()
    {
        LoggerInstance.Msg("Attempting to unsubscribe from Mod Manager events...");
        try { ModManagerPhoneApp.ModSettingsEvents.OnPhonePreferencesSaved -= HandleSettingsUpdate; } catch { /* Ignore */ }
        try { ModManagerPhoneApp.ModSettingsEvents.OnMenuPreferencesSaved -= HandleSettingsUpdate; } catch { /* Ignore */ }
        /* Optional: Unsubscribe from deprecated event
        #pragma warning disable CS0618
        try { ModSettingsEvents.OnPreferencesSaved -= HandleSettingsUpdate_Deprecated; } catch { /* Ignore */ }
        #pragma warning restore CS0618
        */
        LoggerInstance.Msg("Unsubscribed from Mod Manager save events (if previously subscribed).");
    }
    ```

## Advanced: Handling Optional Dependency

If you want your mod to load and function even if the Mod Manager & Phone App is **not** installed by the user, you need to declare it as an optional dependency and add checks to prevent errors. This involves using the `[assembly: MelonOptionalDependencies(...)]` attribute and checking `MelonBase.RegisteredMelons` before attempting to subscribe.

1.  **Add `MelonOptionalDependencies` Attribute**: This tells MelonLoader not to fail loading *your* mod if the Mod Manager DLL is missing during the initial scan.
    ```csharp
    [assembly: MelonOptionalDependencies("ModManager&PhoneApp")] 
    ```

2.  **Check Registration Before Subscribing**: Before attempting to subscribe, check if the Mod Manager was actually loaded and registered by MelonLoader.

3.  **Isolate Mod Manager Code**: Move the code that directly references Mod Manager types (like `ModSettingsEvents`) into separate helper methods. Only call these helper methods *after* confirming the Mod Manager is registered.

**Example (Optional Dependency Pattern):**

```csharp
using MelonLoader;
using System;
using System.Linq; // Needed for .Any()
using ModManagerPhoneApp;

[assembly: MelonInfo(typeof(MyCoolMod.EntryPoint), "My Cool Mod", "1.0.0", "My Name")]
[assembly: MelonOptionalDependencies("ModManager&PhoneApp")] // REQUIRED for optional

namespace MyCoolMod 
{
    public class EntryPoint : MelonMod
    {
        private bool _modManagerFound = false; 

        public override void OnInitializeMelon()
        {
            // ... Initialize your mod ...
            LoggerInstance.Msg("Initializing MyCoolMod...");

            // --- Check for Mod Manager Registration ---
            try
            {
                // Replace "Mod Manager & Phone App" with the EXACT MelonInfo name
                _modManagerFound = MelonBase.RegisteredMelons.Any(mod => mod?.Info?.Name == "Mod Manager & Phone App");
                if (_modManagerFound)
                {
                    LoggerInstance.Msg("Mod Manager found. Attempting event subscription...");
                    SubscribeToModManagerEvents_Helper(); // Call helper
                }
                else { LoggerInstance.Warning("Mod Manager not found. Skipping event subscription."); }
            }
            catch (Exception ex) { LoggerInstance.Error($"Error checking RegisteredMelons: {ex}"); _modManagerFound = false; }
            // --- End Check ---

            LoggerInstance.Msg("MyCoolMod Initialization complete.");
        }

        // *** HELPER METHOD containing ALL Mod Manager specific code ***
        private void SubscribeToModManagerEvents_Helper()
        {
             // using ModManagerPhoneApp; // Can add here if desired
            try
            {
                ModManagerPhoneApp.ModSettingsEvents.OnPhonePreferencesSaved += HandleSettingsUpdate;
                ModManagerPhoneApp.ModSettingsEvents.OnMenuPreferencesSaved += HandleSettingsUpdate;
                LoggerInstance.Msg("Successfully subscribed to Mod Manager save events.");
            }
            // Catch potential runtime errors even if mod was registered
            catch (TypeLoadException) { LoggerInstance.Error("TypeLoadException during subscription! Mod Manager incompatible?"); _modManagerFound = false; }
            catch (Exception ex) { LoggerInstance.Error($"Unexpected error during subscription: {ex}"); _modManagerFound = false; }
        }

        private void HandleSettingsUpdate() 
        { 
            LoggerInstance.Msg("Mod Manager saved preferences. Reloading settings..."); 
            // ... Reload your settings ... 
            LoggerInstance.Msg("Settings reloaded successfully.");
        }

        public override void OnDeinitializeMelon()
        {
            if (_modManagerFound) { UnsubscribeFromModManagerEvents_Helper(); }
        }

        // *** HELPER METHOD FOR UNSUBSCRIBE ***
        private void UnsubscribeFromModManagerEvents_Helper()
        {
            try
            {
                ModManagerPhoneApp.ModSettingsEvents.OnPhonePreferencesSaved -= HandleSettingsUpdate;
                ModManagerPhoneApp.ModSettingsEvents.OnMenuPreferencesSaved -= HandleSettingsUpdate;
                LoggerInstance.Msg("Unsubscribed from Mod Manager events.");
            }
            catch (Exception ex) { LoggerInstance.Warning($"Ignoring error during unsubscribe: {ex.Message}"); }
        }
    }
}
```

Choose the implementation method (Standard or Optional Dependency) that best suits your mod's requirements.

## Important Considerations (Apply to Both Methods)

*   **Subscribe to Correct Events**: Decide if you need to react to saves from the phone, the menu, or both. Subscribe accordingly using `OnPhonePreferencesSaved` and/or `OnMenuPreferencesSaved`. Avoid the deprecated `OnPreferencesSaved` for new code.
*   **Idempotency**: Ensure your `HandleSettingsUpdate` logic correctly applies the settings regardless of how many times it's called or which event triggered it (if using a shared handler). Applying the same value multiple times should not cause issues.
*   **Performance**: If applying settings is computationally expensive (e.g., reloading large assets, complex recalculations), consider ways to optimize or apply changes efficiently within your handler. Avoid blocking the main game thread for too long.
*   **User Feedback**: Provide some feedback (e.g., a log message using `LoggerInstance.Msg`) confirming that settings were reloaded dynamically. This helps users (and you) verify that the dynamic update worked.
*   **Optional Dependency Handling**: If the Mod Manager is optional, you **MUST** use the `[assembly: MelonOptionalDependencies("...")]` attribute **AND** the **`RegisteredMelons` check + helper method pattern** (as shown in the Advanced section) to reliably prevent load failures when the Mod Manager is not installed. The Standard Implementation alone is insufficient for optional dependencies.

---

↩️ Go back to the [Integration Guide](Integration-Guide) for basic setup details.