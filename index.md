# Save Sync for Minecraft - Privacy Policy

**Effective:** December 21, 2026  
**Developer:** DaddyMonarch  
**Contact:** jameskellar123@gmail.com

Save Sync is a Windows app that lets a small group of players share Minecraft: Java Edition world saves through each player's own Google Drive, so whoever hosts a shared world starts from the newest copy.

This policy explains what information Save Sync accesses, where that information is stored, who can see it, and how to delete it. Save Sync has no servers of its own and does not operate an account system.

## Information Save Sync accesses

### Google account and Google Drive

When you sign in with Google, Save Sync requests only these permissions:

- `openid` and `email`, to identify the Google account you signed in with and show it in the app;
- `https://www.googleapis.com/auth/drive.file`, to create, read, update, and share the Save Sync files it creates, and files you specifically select for Save Sync in Google's file picker; and
- `https://www.googleapis.com/auth/drive.appdata`, to store a small amount of app data in the Google Drive application-data folder associated with Save Sync, such as the date your free Pro trial started.

Save Sync does not request permission to browse or read your whole Google Drive. It does not read, change, or delete Google Drive files that it did not create and that you did not select for it in Google's picker.

Sign-in is handled through Google's OAuth flow. Save Sync does not receive or store your Google password.

### Minecraft worlds and local files

For each CurseForge instance or folder you add, Save Sync accesses that instance's Minecraft `saves` folder so it can:

- read world files and create a zip archive for upload to Google Drive;
- download a newer shared copy and replace the local world;
- keep a local backup of a world before replacing it; and
- add the Save Sync Bridge helper mod, and the Essential mod if it is missing, to that instance's `mods` folder when you use Play.

Save Sync also checks the list of running Java processes on your PC to detect when Minecraft starts and closes for an instance you added, so it knows when to upload the world and release the hosting lock. Process information is used on your PC for that detection and is not sent to the developer.

Save Sync also scans shortcuts on your PC to help locate CurseForge and your modpack instances. Shortcut information is read locally for that purpose and is not sent to the developer.

### Player and hosting information

To coordinate hosting and joining, Save Sync uses and stores labels connected with a shared save, which may include:

- your Minecraft username and player UUID, read by the Save Sync Bridge mod;
- your Google email address and computer name (your Windows username is used only as a fallback label if no Google email is available);
- who last uploaded the shared save;
- who is currently hosting, and hosting-lock information such as when the lock was claimed or refreshed; and
- the shared save's version number and update times.

These labels are stored with the shared save file in Google Drive. Anyone you share that save with can see them. Do not share a save with people you do not want to see this information or download and change the shared worlds.

## Mods Save Sync adds or changes

The first time you press Play for a pack, Save Sync may:

- add the Save Sync Bridge helper mod to that pack;
- download the Essential mod from Modrinth (`api.modrinth.com`) and add it to that pack if Essential is missing;
- disable an Essential copy that appears to be for the wrong mod loader by renaming it with a `.disabled` extension; and
- update Essential's world or invite settings for the shared world so members of the shared save can join.

Downloading Essential makes a network request to Modrinth. As with any internet request, Modrinth and the network services involved may receive technical information such as your IP address and request details. Essential is made by ModCore Inc. and is subject to its own terms and privacy policy. The Save Sync Bridge mod runs inside Minecraft to help Save Sync identify the player and coordinate hosting or joining.

## Where information is stored

### On your PC

Save Sync stores on your PC:

- app settings and the list of instances and shared saves you added;
- sync history and logs;
- local backups of worlds it replaces; and
- your Google sign-in refresh token, encrypted with Windows Data Protection (DPAPI) for your Windows user account.

Uninstalling Save Sync removes its settings, sync history, and local backups stored in its app-data folder. If you want to keep a local backup, copy it somewhere else before uninstalling.

### In your Google Drive

Save Sync stores in Google Drive:

- one zip file for each shared save, containing the worlds for that instance;
- labels on that file, such as version, last uploader, hosting-lock, player, Google email, and computer-name information described above (Windows username only as a fallback if no Google email is available);
- the last 5 versions of each shared-save zip, pinned in Google Drive as restore points (older pinned versions are unpinned as new ones are added, and Google may then delete them under its revision rules); and
- small app data, such as your Pro trial start date, in the Drive application-data folder associated with Save Sync.

Google stores this information under your Google account and Google's own terms and privacy policy. You can manage or remove app access through your Google Account permissions page.

## Sharing

A shared save is shared only with people you invite through Save Sync or through Google Drive's own sharing controls. People with access to a shared save may be able to download, replace, or delete its contents, depending on the Google Drive permission you give them, and can see the labels stored with it.

World files you share may contain information created in the game, such as player data, inventories, locations, signs, books, and other in-game content. Review what is in a world before sharing it.

## Purchases

Save Sync is free for one shared save. Save Sync Pro is an optional subscription sold through the Microsoft Store for unlimited shared saves, after any free trial offered in the app.

Microsoft handles payment and subscription billing. Save Sync does not receive or store your payment-card details. It asks the Microsoft Store whether your Pro subscription is active.

## What Save Sync does not do

- Save Sync has no developer-operated servers. Your save data goes between your PC and Google Drive, apart from requests needed to download Essential from Modrinth and to check a Microsoft Store subscription.
- Save Sync does not sell your personal information.
- Save Sync does not use your information for advertising.
- Save Sync does not include third-party advertising or analytics trackers and does not collect usage telemetry for the developer.
- Save Sync does not support offline or "cracked" Minecraft accounts.

## Use of Google user data

Save Sync's use of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements. Google user data is used only to provide the sign-in, file-picker, trial, and shared-save features described in this policy.

## Deleting your information and revoking access

You can:

- sign out in Save Sync to delete the stored Google token from your PC and revoke Save Sync's access;
- remove Save Sync's access at <https://myaccount.google.com/permissions>;
- delete shared-save zip files from Google Drive like other Drive files, subject to Google Drive's trash and sharing rules;
- remove people from a shared save using Google Drive sharing controls; and
- uninstall Save Sync to remove its local settings, history, tokens, and local backups.

Deleting your local copy or uninstalling the app does not delete copies already stored in Google Drive or downloaded by people you shared a save with. Delete those Drive files and manage sharing separately if you want them removed.

## Children

Save Sync is not directed to children under 13, and the developer does not knowingly collect personal information from children under 13 through Save Sync. If you believe a child under 13 has provided personal information through the app, contact the developer using the email address below.

## Changes to this policy

If this policy changes, the updated version will be posted at the same address as this policy with a new effective date. Material changes will apply from that effective date.

## Contact

Questions about this policy or Save Sync's privacy practices:

**DaddyMonarch**  
jameskellar123@gmail.com

---

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT. Minecraft is a trademark of Mojang AB. CurseForge is a trademark of Overwolf. Essential is a trademark of ModCore Inc. Google Drive and Google are trademarks of Google LLC. Save Sync is not affiliated with Mojang, Microsoft, Overwolf/CurseForge, ModCore Inc./Essential, or Google.
