# Welcome to the Mod Manager & Phone App Wiki!

This Wiki is the central hub for **mod creators** looking to integrate their mods with the **Mod Manager & Phone App** for the game **Schedule I**.<br>
Our goal is to help you provide users with a seamless and unified interface for configuring your mods via the **Main Menu** and the **in-game Phone App**.

---

## 📖 Overview
The **Mod Manager & Phone App** empowers users by:
- Offering a **Main Menu Panel** with:
    - A **Mods Tab** for enabling/disabling installed mods (`.dll`/`.dll.disabled`). *Requires game restart.*
    - A **Config Tab** for viewing and editing settings for *all* compatible mods *before* starting the game.
- Providing an intuitive **in-game Phone App ("Settings")** for interactively tweaking mod options during gameplay.
- Supporting **dynamic updates**, allowing settings changes to potentially take effect immediately (requires mod-side implementation).
- Displaying dedicated UI controls for common setting types, including **Toggles** (bool), **Input Fields** (string, numbers), **Key Rebinds** (KeyCode), **Dropdowns** (Enum), and **Color Pickers** (Color).

---

## 🛠️ For Mod Creators
This Wiki provides essential documentation for leveraging the Mod Manager:
- **Step-by-step integration guides** reflecting the current requirements.
- Details on using the **MelonPreferences system** effectively for compatibility.
- Instructions for implementing **dynamic settings updates** using the event system.
- Best practices for category naming, display names, and structuring settings.

Please explore the key pages:
- **[Integration Guide](Integration-Guide)**: Start here! Covers core requirements and setup.
- **[Dynamic Settings Updates](Dynamic-Settings-Updates)**: Learn how to make your settings apply live.
- **[Known Issues](Known-Issues)**: Understand current limitations.

---

## 🔗 Additional Resources
- Visit the [Mod Page on Nexus Mods](https://www.nexusmods.com/schedule1/mods/397) for downloads, user feedback, and official updates.
- Review the [LICENSE](../LICENSE.md) for usage terms.

---

🚀 **Ready to integrate?** Jump into the [Integration Guide](Integration-Guide)!