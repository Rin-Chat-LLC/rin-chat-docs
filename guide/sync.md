# Sync Rin Chat Between Your Computer and Phone

> Read this on [rin.chat](https://rin.chat/guide/sync/), with screenshots. Generated from the guide in Rin Chat 1.2.5; changes made here are overwritten by the next release.

## Sync between your devices

Sync keeps one library the same on your computers and your Android phone. Every device keeps its own full copy, encrypted on that device as always, and sync carries the changes between them. No copy of your library is kept on a server: what travels is sealed on the device that sends it and opened only by your other devices. It lives in Settings → Account & Security → Sync, in the Rin Chat app on each device. The phone remote page is your computer's own app in a browser, so it has no sync of its own.

#### What syncs, and what stays on each device

- **Your library**: characters with their tags and folders, chats, Direct Chats, Forge sessions, stories, shared lorebooks and folders.
- **Pictures**: character art and a character's other images, pictures in chats, persona and Image Studio pictures, and backgrounds. They follow the text: directly between your devices, through a sync folder, and through rin.chat with a Rin Chat subscription.
- **Some settings**: personas and game personas, Forge co-writers and notes, generators, prompt and sampler presets, document styles, saved themes, most of Chat Display, which lorebooks are active and which are attached to characters, shared variables and bundles.
- **Not synced**: your providers and API keys, UI scale and text size, which theme is in use (a change to a saved theme does reach every device using it), remote access, proactive messages, and every setting not listed above. Set up your providers on each device.
- **Vaults**: your main vault always syncs while sync is on. Another vault syncs only when you switch it on under **What syncs** in the Sync card. A vault your other devices sync that this one doesn't hold yet is listed there too, with **New vault** to make one for it, or a choice of this device's vaults and **Use this vault**.

#### Before you start

- **Start on your computer.** Turn on sync on a desktop or laptop first, then add your phone to it, not the other way around. Every device that joins copies the library from one that already syncs, and the computer is where the ways to connect are: Windows can let your devices connect straight to it, and a computer can use any folder a cloud drive keeps in step, while a phone can only use a folder another app mirrors from your computer.
- **A Rin Chat account**, signed in on every device under **Rin Chat account** on the same Settings page. That is how your devices find each other and how a new device asks to join. Without one, devices can still sync through a sync folder (*Other ways to connect*, below).
- **Rin Chat open on both devices** while you add one.

#### Setting up the first device

1. On your computer, open Settings → Account & Security and sign in to your Rin Chat account.
2. Under **Sync**, choose **Turn on sync**. With no other device syncing on your account, this device starts the sync, and the **Devices** list shows it as "this device". A device that is signed out offers no Turn on sync: it says to sign in first, and shows **Start a new sync**, which is only for your first device, or for syncing through a folder without an account. That device never joins a sync your other devices already have.
3. Choose **Set a restore passphrase** while the card offers it. It's recommended: your way back in if you ever lose all your devices. rin.chat keeps a copy of this library's key that only the passphrase opens. It needs at least 12 characters, and rin.chat can't reset it; if you forget it, your recovery kit still restores the vault.

> **Tip:** If this library was ever linked to aicharactercards.com, the site may hold a copy of its key, and sync stays off until that copy is gone. **Turn on sync** then asks you to **Set a restore passphrase to turn on sync** first, so you keep a way back in, and **Finish** deletes the site's copy. When the site's copy can't be checked, **Turn on sync anyway** leaves it as it is.

#### Adding your phone or another computer

In these steps your computer is called Desktop and the new device is a phone.

1. Install Rin Chat on the new device, sign in there to the same Rin Chat account, and keep Rin Chat running on your computer (minimized is fine).
2. On the new device, choose **Turn on sync**. It finds your computer's sync and asks to join; the card says *Asking your other device*.
3. Within a few minutes your computer shows a card wherever you are in the app, a bell entry and, if its window is in the background, a notification: "Phone wants to sync with this device. Approve only if it shows this code:" and a code. The new device shows its code under *Approve this device on Desktop*. Choose **Approve** only if the two codes match; otherwise choose **Deny**.
4. On the new device, choose how to join. **Bring this phone's library along** (Recommended) adds everything on it to the shared library. **Use only Desktop's library** shows just what is synced; what was on the phone is kept, but not synced. Type the password you unlock Rin Chat with on that device and choose **Join**.
5. Rin Chat reloads into the shared library. You still sign in with the same name and password. The library is copied across, with a line such as "Copying your library from Desktop: 42 of 98 characters"; keep Rin Chat open on both devices until it says *Your library is up to date.*

The device keeps its own settings when it joins: providers and their keys, remote access, its theme and sizes.

The library the device had before is kept, hidden from sign-in. It's under **What syncs** as *This phone's library before sync* (*This device's* on a computer), with **Open** to sign in to it and **Delete**, which asks first and can't be undone. Nothing is deleted for you.

A request lasts 15 minutes. If it ends or is declined, **Ask again** sends a new one with a new code. If your computer isn't at hand, **Use your restore passphrase instead** opens the shared library with the passphrase you set there, but the device isn't syncing yet: once it has joined, choose **Turn on sync** on it, then approve it on one of your other devices. **Cancel** stops asking and leaves the device as it is.

If the device was ever linked to aicharactercards.com, the site may keep a copy of its library's key, and it can't join while it does. After you approve it, the card says so and shows the step that ends that: set a restore passphrase, which takes the copy's place before the copy is deleted. The device then joins on its own; if the request ran out first, choose **Ask again**.

Two devices that each turned sync on by themselves sync separately. The later one then offers **Join** beside the other's name, which puts all your devices on one library; the other says to choose Join on that device.

#### Day to day

- **It runs by itself**: when you unlock, when you come back to the window, every so often while it's open, a little after you save, and when you close the app. While two devices are open at the same time they connect, and each change goes across as you make it. The Sync card then says *Connected directly to* the other device, or *through rin.chat*.
- **On Android it also runs while Rin Chat is closed**, about every half hour, so what you wrote on your computer is there when you open the phone. It needs *Remember me on this device*, because the app opens your library by itself to do it, and it waits while the battery is low. It can connect directly to a device that is open, or use rin.chat or a sync folder. On mobile data it gets text only, and not through a direct connection. Turn it off with **Sync while Rin Chat is closed** in the Sync card; with fingerprint unlock it starts off.
- **Sync now** in the Sync card checks straight away and says what it found: *Got changes from* a device, *Up to date*, or *Try again in a minute* when rin.chat asks the app to slow down.
- **The bell** tells you when another device has changes this one hasn't received: "Desktop has changes to 3 chats and 1 character that haven't synced yet. Open Rin Chat on Desktop while it's open here to sync." The note of what changed reached this device, but the changes themselves arrive only when both devices are open, through a sync folder, or through rin.chat with a subscription. The entry has its own **Sync now**, and it goes away by itself once the changes arrive. A device not seen for over 3 days is said to be offline since then.
- **In a chat another device changed**, a line above it says so: "This chat was changed on Desktop and hasn't synced yet. Editing it here will create a branch."
- **Sync doesn't change what you're working on.** A chat or character open on screen while you use it is left alone, and changes for it are merged once you stop working in it.
- **Restoring a full backup while sync is on** asks how: *Merge with your other devices* (Recommended), where any differences wait in Sync conflicts, or *Replace what your other devices have*, which makes the backup's versions the newest everywhere.

#### How your devices connect

- **Directly**, while both are open, on the same network or across the internet. On Windows the app asks once to **Allow direct connections** through Windows Firewall (one Windows permission prompt). **Not now** is remembered, and **Allow** stays under *Other ways to connect* for later. If your devices never connect directly, the router may be in the way: allow UPnP for the computer in the router's settings, or use a sync folder.
- **Through rin.chat**, with a Rin Chat subscription, when your devices can't reach each other directly. Without one, rin.chat carries only join requests and the notes of what changed.
- **A sync folder** carries changes while your devices are not open together. Under *Other ways to connect* in the Sync card: on a computer, **Choose** a folder that Dropbox, OneDrive, Google Drive or Syncthing keeps the same on each computer, then **Save**. On a phone, **Choose** opens the phone's folder picker; Google Drive and Dropbox can't be picked there, so choose a folder that an app such as Syncthing-Fork, FolderSync or Autosync keeps the same as your computer's sync folder, and let that app run in the background. On a computer or a phone, **Stop using it** takes the folder away.

**Joining without a Rin Chat account.** A device that already opens the same library (set up from your recovery kit) can join under *Other ways to connect*, once both devices use the same sync folder. On a device in sync, **Add a device with a pairing code**, then **Show a code** and **Copy**: the code works once, for ten minutes, while that app stays open. On the new device, type **This device's name**, paste the code under **Join with a pairing code** and choose **Join**, then press **Check** on both devices. Keep Rin Chat open on the device that showed the code until the new one has joined. Or choose **Ask to join** there instead: it shows a code, the device in sync lists the request after **Check**, and you **Approve** it only if the codes match; the new device then shows *An offer to join* with **Accept**. Keep the Sync card open on the device in sync while you do this: it reads requests when the card opens, while it stays open, and on Check.

#### When two devices changed the same thing

Devices that were apart can each change one item before they sync. Sync settles it the same way on every device, so they end up alike, and keeps what it didn't use:

- **An edit beats a delete**: an item edited on one device and deleted on the other stays.
- **A chat** that one device only added messages to takes the longer version, so nothing is lost. When both devices added different messages, it splits: one version stays, and the other becomes a chat of its own with "(synced branch)" after its title.
- **Anything else changed on both**, such as a character, a lorebook or a setting: one version is kept on every device and the other waits in **Sync conflicts**.

**Sync conflicts** appears below the Sync card only when it holds something. Each row says what happened. **Compare** shows both versions side by side (two characters open in the library's own comparison). Then choose **Keep this device's**, **Keep the other device's**, or **Keep both** where that can work: a character becomes two, the copy named after the other device, such as "Aria (from Phone)", and a chat keeps both as separate chats. Keep both isn't offered for a whole setting, a folder or a delete. With two or more, **Apply to all** answers them at once. A choice reaches your other devices too, so you only choose once.

**Sync trash**, also below the Sync card, holds what sync deleted on another device's word and the version a conflict choice didn't keep, including a character's picture replaced by newer art from another device. **Restore** puts one back. Nothing in it is removed for you; **Empty the sync trash** asks first and can't be undone.

#### Removing a device, or turning sync off

- **Remove a device** from any other device: the trash button beside its name in the **Devices** list, then **Remove**. It stops syncing with your other devices; its own copy of the library stays on it. Your other devices change to a new sync key, so the removed one can't read anything synced after. Use this for a lost or sold device. The removed device then says another device removed it; to bring it back, turn sync off on it, then on again.
- **An old entry**, shown as a name with "(old entry from" and a date, is an earlier setup of a device that has its own entry now, such as after a reinstall. It's safe to remove, and removing it touches no library.
- **Turn off sync**, at the bottom of the Sync card, stops syncing on this device after asking. Its library stays here as it is, and your other devices list it as removed. If they couldn't be told, the card says so: remove it there too.

#### Privacy and encryption

- Everything sync sends is sealed on your device with AES-256-GCM, under keys made from your library's key and a sync secret that only your devices hold. rin.chat and a sync folder store sealed records they can't open. rin.chat keeps them only as long as your devices need them: notes and requests for up to 30 days, changes and pictures for 3.
- What rin.chat can see: that your Rin Chat account syncs, your devices' names when one asks to join, and how much is sent and when. Not your characters, chats or settings.
- A direct connection carries sync data only on a direct path between your devices. Through rin.chat (subscribers), it stays sealed the same way.
- The codes you compare when a device joins are what make sure the library's key goes to your device and nobody else's; that is why Approve says to check them.
- The restore passphrase's copy of the key on rin.chat opens only with that passphrase, which never leaves your device.

#### Troubleshooting

- **The second device started its own sync instead of joining.** It chose **Start a new sync**, or the first device wasn't syncing yet. Sign in, and choose **Join** on it when it offers your other device's library; or turn sync off on it, then on again.
- **The request never shows on the other device.** Rin Chat must be running there (minimized is fine), unlocked and signed in to the same account; it checks for requests every couple of minutes. If Rin Chat is fully quit on that device, the request can't reach it. After 15 minutes, choose **Ask again**.
- **The codes don't match.** Choose **Deny**, and ask again.
- **"Not copied from" a device "yet"**, or the bell keeps saying to open Rin Chat on a device: the changes haven't had a way across. Open Rin Chat on both at once, or set up a sync folder.
- **They never connect directly.** Allow direct connections on Windows, allow UPnP on the router, or use a sync folder.
- **"Sync is on, but this device is signed out of Rin Chat and has no sync folder"**: sign in again on the same page, or set a sync folder.
- **"Your other devices stopped syncing with this one"**, or it was removed: turn sync off, then on again, to join once more.
- **The same device is listed twice**: one is an old entry, safe to remove.
