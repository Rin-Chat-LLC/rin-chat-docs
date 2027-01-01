# Use Rin Chat from Your Phone's Browser

> Read this on [rin.chat](https://rin.chat/guide/phone-remote/), with screenshots. Generated from the guide in Rin Chat 1.2.4; changes made here are overwritten by the next release.

## Phone remote access

Rin Chat can serve its own chat page to a phone or tablet. Turn it on in Settings → Remote Access, set a **PIN** there (the PIN is always chosen at the computer, never from the phone), then on the phone open the address with numbers in it (like `https://192.168.1.5:8787/`), or scan the QR code beside it with the phone's camera, and enter that PIN. Never use the `localhost` address on a phone: there, localhost means the phone itself, so it can't reach your computer. Your computer does all the work: API keys, characters and chats stay on it. Closing the app stops the server outright; signing out leaves it running but serving nothing except an "app locked" page. The app does not keep the computer awake, so if it sleeps the phone loses the connection until you wake it — check your power settings if you want to reach it from bed.

**Off by default**, port `8787` (change it while it's switched off).

**What a paired phone can do** — quite a lot, so only approve devices you trust:

- Browse everything: **Chats**, with search, a **Sort and filter** menu and **Show older chats** for a long list, and **Library**, with your characters (search, favorites and folders), lorebooks, generators, document styles and bundles.
- Open a character's page (its notes, tags and chats with it) and **edit characters and lorebooks** too, system prompt included, in the full card editor: a connected phone is a real client, not a viewer. What stays desktop-only, permanently: your vault and account, provider API keys, the data folder, and administration of the remote server itself.
- Start a new chat or resume a saved one, send messages with live streaming, and **Stop** a reply mid-flight.
- Per message: swipe between alternates (or use the arrows under it), **Regenerate** the last reply (hold it for *Regenerate with directions* or *Continue*), and **⋯** for all three, **Copy**, **Edit**, **Delete** (it asks first) and more.
- Hold **Send** for *Impersonate*, *Send with directions*, *Send as* the character, and *Generate with directions*, which asks for the next reply and leaves what you typed in the box.
- The **+** beside the message box holds *Continue*, *Impersonate* (it drafts your next message; type instructions first if you like), *Make a picture*, *Pictures*, *Attach a file*, *Dictate*, *Send with directions*, *Regenerate with directions* and *Undo last exchange*, each when it applies, and the chat's *Reply length*. **⋯** on a message opens its actions, and **⋯** in the header the chat's options. With a hardware keyboard, `Ctrl`/`⌘`+`Enter` sends.
- Group chats get a cast row for "have this one respond now"; pictures generated in the chat show up too. **Message text size**, at the top of the phone's own Settings (**More → Settings**), steps the text smaller or larger.
- Post to aicharactercards.com, with the account linked on the computer: **Upload** and **Update on site** in the card editor's **Import / Export** menu, and **Post to aicharactercards.com** for bundles, themes, document styles and generators. The computer sends them, so your sign-in never reaches the phone; a card's submit form opens in a new tab.
- The phone's **Back** closes whatever is open on top first, such as a message's actions, the **Sort and filter** menu, an enlarged picture or search, before it leaves the screen; on the Library or More tab it goes to Chats.

**"Why does my browser say the connection isn't private?"** That's expected and it isn't a fault. The connection *is* encrypted; the certificate is one the app made for itself, which browsers can't verify because a verifiable one needs a public web address and your home network hasn't got one. Choose **Advanced → Proceed**. If you want proof you're talking to your own computer, compare the certificate's fingerprint with the one shown in Settings → Remote Access.

**"My phone keeps asking for the PIN."** The phone isn't keeping its cookie. Leave private/incognito browsing, allow cookies for that address, and don't clear cookies on exit. Also check you're opening the **same address** every time: if your computer's IP changed, that's a different site as far as the browser is concerned, and the session doesn't follow. A VPN address (below) doesn't change.

**The PIN** — one PIN covers every device, and it is set (or changed) only at the computer in Settings → Remote Access. At least 4 characters (letters and symbols work, digits are easiest on a phone). Changing it signs every device out.

- Three wrong tries are free, then each further attempt has to wait longer — and after **ten** wrong attempts the app assumes someone is guessing and **locks the whole vault**: the server stops serving, the desktop drops back to its login screen, and nothing is readable again until the account password is typed at the computer — the one thing a guesser on the network can't do. If that happens to you (a cat on the keyboard counts), it isn't broken: unlock at the desktop and carry on.
- **Ask for it again after**: 5, 15 or 30 minutes, 2 hours or 12 hours of *not using it*. It's 30 minutes by default and it slides: reading and sending push it out, so it never interrupts a conversation. Locking your phone or switching apps doesn't end the session; the timer and**Log out** (at the top of the phone's **More** tab) do. **Lock with PIN**, also under More, ends it at once, back to the PIN pad.
- **Forget the PIN** in the settings panel locks *every* device out until a new one is chosen.

**What the phone keeps** — chats and the character list are **never** stored on the device. Character art is cached for an hour so a long chat doesn't re-download the same face on every message; the *Keep character art for 3 days* option extends that beyond the session.

**"It stopped working when I left home."** Expected: the numbered address only works while the phone is on the same Wi-Fi as the computer. Away from home you need a VPN address, below.

**Reaching it from outside the house** — install **Tailscale** (or another private VPN) on both devices, sign both into the same account, and a **VPN address** appears in the panel — open that one from anywhere and everything works exactly as it does at home. A note on exposure: the server listens on all of the computer's network interfaces, so on a typical home network behind a router it is reachable only from your own devices — but on a network you don't control (public IP, hotel or coworking Wi-Fi) treat it as reachable by anyone on that network, and either leave remote access off there or use the VPN address. Never port-forward it to the open internet.

**On iPhone:** Share → **Add to Home Screen** (**More → Add to Home Screen** on the phone shows how): it opens without the address bar and behaves like an app. When Rin Chat is updated on your PC, the phone shows a **Reload** button to switch to the new version; **More → Reload** does the same any time.

**The phone can't connect at all?** That's almost always the firewall, not Rin Chat — the request never arrives. Windows usually marks home Wi-Fi as a *Public* network and blocks incoming connections whatever you've allowed: set it to *Private* (Windows Settings → Network & internet → your Wi-Fi). Some routers also have *AP isolation* or a guest network that stops devices seeing each other; a VPN sidesteps both. The Remote Access panel has the full walkthrough.

**While the desktop is locked or signed out**, the phone gets a page saying so and picks up by itself once you unlock. Use **Lock screen** (in the `☰` menu, or on the phone icon while remote access is on) when you want the computer covered but the phone still working. Revoke a device any time in Settings → Remote Access.

**Starting it from the command line with no window**: for a computer that is only there to serve your phone, start Rin Chat with `--tray`. It starts with just the tray icon, and closing the window hides it again until you choose **Quit** from the tray icon, even with *Closing the window hides it to the tray* off. Remote access still has to be on in Settings → Remote Access for the phone to reach it.

- Windows: `rin-chat --tray` (the installer adds Rin Chat to your PATH; open a new terminal after installing or updating)
- macOS: `open -a "Rin Chat" --args --tray`
- Linux: the AppImage's path, then `--tray` (`~/Apps/Rin-Chat.AppImage --tray`), or `rin-chat --tray` with the `.deb`.

It opens your vault with **Remember me**. Windows Hello and Touch ID can't ask while nothing is on screen, so with those on, or without Remember me, give it the password with `--password-stdin`: Rin Chat reads the first line piped into it, uses it once and forgets it. Never type the password into the command itself, where your shell history and other programs can see it; pipe it from a file or your password manager:

- Windows (PowerShell): `Get-Content "$env:USERPROFILE\rin-pass.txt" | rin-chat --tray --password-stdin`
- macOS (run the app's program itself, since `open` can't pass a pipe): `security find-generic-password -s rin-chat -w | "/Applications/Rin Chat.app/Contents/MacOS/rin-chat" --tray --password-stdin`
- Linux: `secret-tool lookup app rin-chat | ~/Apps/Rin-Chat.AppImage --tray --password-stdin`

**A password kept in a plain file is only as safe as that file**: anyone who can read it can open your vault. A password manager, or Remember me, is safer. With more than one account on the computer, add `--account "Name"` with the account's username (capitals don't matter). If the command line can't unlock (no Remember me, no password or a wrong one, an account name that isn't here), the window opens at the sign-in screen and says why, so Rin Chat never sits hidden and locked. Starting it again while it already runs opens nothing new: a `--tray` start leaves the window as it is, and its password is never read.

**What a command-line start reports**: a few lines in the terminal that started it (Rin Chat prints them after the prompt comes back, since it keeps running): whether the vault unlocked and how, or why not; whether Remote Access is on and the addresses your phone can use; and, on a second start, that Rin Chat was already running. The same lines go to `cli.log` in Rin Chat's data folder, for a start with no terminal (Task Scheduler, a login script, a service):

- Windows: `%LOCALAPPDATA%\chat.rin.desktop\cli.log`
- macOS: `~/Library/Application Support/chat.rin.desktop/cli.log`
- Linux: `~/.local/share/chat.rin.desktop/cli.log`

It never holds your password, your chats or anything else from inside the vault. A normal start from a shortcut writes nothing there.
