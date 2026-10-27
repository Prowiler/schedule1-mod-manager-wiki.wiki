# Nexus account

Browsing Explore, versions, changelogs and update checks work **without** an account. To download mods into the game, connect your Nexus Mods account.

## Connect

When you open Mod Manager for the first time (after the optional tour) it asks whether you want to connect:

![Connect your Nexus Mods account?](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/nexus-invitation.png)

*Premium accounts download directly in the game; free accounts start downloads on the Nexus website ([see below](#free-and-premium)). **Not now** skips it; everything else works without an account.*

You can also connect at any time with **Connect Nexus** at the top right of the window, or with *Settings → Tour and Nexus setup → Connect Nexus Mods*:

![Connect Nexus at the top right](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/header-not-connected.png)

**Connect Nexus** opens this dialog:

![Connect your Nexus Mods account](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/nexus-connect.png)

1. **Where to find the key**: two pictures of the Nexus Mods website; switch with the arrows or dots.
2. **The field for your key.**
3. **Connect** checks the key with Nexus Mods.
4. **Open in browser** opens the right page on Nexus Mods.

Step by step:

1. Click **Open in browser** (4). The Nexus Mods page *Settings → API Keys* opens; sign in if asked.
2. Scroll to **Personal API Key** at the bottom. If it is empty, click *Request an API Key*.
3. Copy the key with the copy button next to it.
4. Paste it into the field (2) and click **Connect** (3).

The second picture in the dialog shows the key on the Nexus page:

![The Personal API Key](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/nexus-connect-2.png)

Mod Manager checks the key with Nexus Mods and shows your account:

![Connected](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/nexus-connected.png)

*Your Nexus picture and plan. **Done** closes the dialog.*

From then on your name, picture and plan are shown at the top right. Click them to disconnect:

![Account in the header](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/header-connected.png)

## Your key

- It stays on your PC, stored encrypted for your Windows user (`UserData/ModManager3`). It is only sent to Nexus Mods.
- It is never written to the log, even with debug mode on.
- Never share it. If you think someone has it, create a new one on the same Nexus page; the old one stops working.

## Free and Premium

| | Free account | Premium account |
|---|---|---|
| Explore, versions, update checks | yes | yes |
| Download a mod | one click per mod on the Nexus website (**Mod Manager Download**) | directly in the game |
| Update all | guided, one click per mod | all at once |

### Mod Manager Download

Nexus Mods only allows Premium members to start downloads from other programs. With a free account, a download is started on the Nexus website: the **Mod Manager Download** button there sends the file straight to the game, where the install preview opens.

It is turned on by default (*Settings → "Mod Manager Download" on Nexus Mods*). If the game is not running, clicking the button on Nexus starts it.

## Endorse

Explore pages have an **Endorse** button. Endorsing needs a connected account and only happens when you click it.

## Disconnect

Click your name at the top right, then **Disconnect**. The key is removed from your PC. It still works at Nexus until you revoke it there (same page as above).
