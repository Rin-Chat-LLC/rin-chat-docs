# Rin Chat on Android

> Read this on [rin.chat](https://rin.chat/guide/android/), with screenshots. Generated from the guide in Rin Chat 1.2.5; changes made here are overwritten by the next release.

## Rin Chat on Android

The Android app is Rin Chat itself, on your phone: its own encrypted vault, its own characters and chats, and your providers called straight from the phone. That is different from phone remote access, where a phone's browser uses the library on your computer. First-run setup is the same as on a computer, without the step that picks a data folder: the app keeps its data in its own private storage.

#### Getting around

- Four tabs along the bottom: **Chats** (every chat, newest first, with search, sort and filters), **Library**, **Tools** and **More**.
- **Library** has a row under its title: **Characters**, **Lorebooks**, **Generators**, **Document styles** and **Bundles**. Swipe the row for the ones past the edge. The magnifier at the top searches everything: characters, chats and settings. Tap a character for its page, with **New chat**, **Continue chat**, **Edit character** and **Import a chat**.
- Hold a character for its menu, **Move to folder** included. Hold a folder, or open it and tap **Folder options**, to rename, move, hide or delete it or add a subfolder. Deleting a folder keeps its characters.
- **⋯** at the top of Library's Characters opens **Manage library**, the computer's whole Characters screen: select many cards at once, Bulk actions, Manage tags, saved views, personas, All images, statistics and the duplicate finders. It is on the phone remote too.
- **Tools** holds the Forge, Image Studio, Story Maker and Direct Chat. The phone remote has no Tools tab.
- **More** holds **Search everything** (characters, chats and settings), **Multiplayer**, **My listings** (with a linked aicharactercards.com account), this **Guide** and **Settings**. **Sign out** is at its top.
- A **bell** shows at the top of a tab while a notification is unread. The one in **More** is always there, and lists what the app has told you since you signed in.
- Settings on the phone starts with **Message text size** and **Full view** (off is Simple view), has its own search, and lists the same pages as on a computer, less the ones below.
- A chat works as on the phone remote: the **+** beside the message box holds Continue, Impersonate, Make a picture, Attach a file and more, **⋯** on a message opens its actions, and **⋯** in the header the chat's options: its name, model, persona and reply length, and a button for everything else (group chat, lorebooks, statistics, the chat's note, what was sent to the model, **Export chat**). The header folds to a thin strip with the character's name as you scroll down; tap it or scroll back up a few messages to bring it back. Tapping Send closes the keyboard so the reply has the screen; **Keep the keyboard open after sending** in Settings → Chat Display turns that off. The phone's Back closes whatever is open on top first.

#### Leaving the app while a reply is being written

Send your message and do something else: the reply carries on and is in the chat when you come back. Android allows an app about 3 minutes for this on Android 14 and newer (Rin Chat stops at 10 on older phones). Past that, Android pauses the app; the reply usually finishes when you open it again, or offers **Retry** if the connection was cut. You are notified when it is ready (the app asks to allow that as you send your first message; Settings → Notifications turns it off). A first sync copy carries on the same way.

#### What only the computer has

- Extensions.
- The built-in **Rin** card (the other built-in cards are there).
- **Browse AICC** on a phone; import a card or bundle file from the Library tab instead.
- Hosting a multiplayer game. Joining one works from **More → Multiplayer**.
- Uploading or updating a card on aicharactercards.com.
- Popping a chat or Rin out into a window of its own, and more than one vault.
- Anything that works on a whole folder of files: linked folders, importing or reviewing a folder, moving from SillyTavern, and choosing where the data or your exports live. Android asks where to save each file.
- The Discord bot, the Local API and keyboard shortcuts.
- Updating from inside the app: Google Play updates it, and **Settings → Updates** says when a newer version is there, with **Update**.

#### Backup and restore

The Android app makes and reads the same `.rcbak` full backup as the desktop, so a backup from either restores on the other. Settings → Data & Backup → **Export full backup** asks where to save it with the phone's own save dialog, and **Import full backup** opens the phone's file picker: pick the `.rcbak`, and a file that is not a backup is refused after you pick it. The rules are the same as on a computer: the file is not encrypted, API keys are left out, and a restore is all or nothing. See Export, import & backup.

#### Sync

To keep the phone and your computer on one library, rather than copying backups back and forth, use Sync between your devices, which covers adding a phone.
