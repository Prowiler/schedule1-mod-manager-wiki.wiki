# Nexus account

Browsing Explore, versions, changelogs and update checks work **without** an account. To download mods into the game, connect your Nexus Mods account.

## Connect

When you open Mod Manager for the first time (after the optional tour) it asks whether you want to connect. You can also click **Connect Nexus** at the top right at any time, or *Settings → Tour and Nexus setup → Connect Nexus Mods*.

![Connect Nexus at the top right](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/header-not-connected.png)

![Connect your Nexus Mods account?](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/nexus-invitation.png)

1. Click **Open in browser**. The Nexus Mods page *Settings → API Keys* opens; sign in if asked.
2. Scroll to **Personal API Key** at the bottom. If it is empty, click *Request an API Key*.
3. Copy the key with the copy button.
4. Paste it into the field in Mod Manager and click **Connect**.

The two pictures in the dialog show where to find the key (use the arrows or dots to switch).

![Where to find the key](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/nexus-connect.png)

![The Personal API Key](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/nexus-connect-2.png)

Mod Manager checks the key with Nexus Mods and shows your account:

![Connected](https://raw.githubusercontent.com/wiki/Prowiler/schedule1-mod-manager-wiki/images/nexus-connected.png)

Your name, picture and plan then appear at the top right:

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

Click your name at the top right, then **Disconnect**. The key is removed from your PC.
