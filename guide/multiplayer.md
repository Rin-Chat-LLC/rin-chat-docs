# Multiplayer: Play a Chat with Friends Online

> Read this on [rin.chat](https://rin.chat/guide/multiplayer/), with screenshots. Generated from the guide in Rin Chat 1.2.5; changes made here are overwritten by the next release.

## Multiplayer

Friends join one of your chats from their own Rin Chat and take turns in it: a Game Mode table, a group chat with several characters, or two people sharing a story. You host it on your computer, and the replies are written with your provider and keys, once per round. Hosting is desktop only; anyone with Rin Chat, on the desktop or Android, can join. Players reach you through rin.chat's relay, or straight to your computer if you choose. Everything below is in **Library → Multiplayer** (joining, the games you have joined, the chats you host) and **Settings → Multiplayer** (this device's defaults and notifications).

#### Hosting a game

1. Open the chat, then the Session info menu (the magnifier in the chat's top bar) and choose **Host multiplayer**. Once a chat has been hosted, the people button in its top bar opens the same panel: its dot shows whether the game is live (green), reconnecting (orange) or closed (red), and its number how many players are connected. On a phone it is the Players tile in the chat's menu. Library → Multiplayer also lists every chat you have hosted, with **Open** and **Host**, and marks the one live now.
2. Pick who can reach you: *Through rin.chat* (any network, keeps your address private, needs a Rin Chat account), *This network and VPNs such as Tailscale*, or *The internet, directly* (opens a port on your router and shows your internet address to the people you invite). See *Two ways to connect*below.
3. Choose **Start hosting**, then **Create invite** for each person. An invite lets one person in, once, and lasts the time you pick (1, 3, 6, 12 or 24 hours); an unused one can be revoked. When you are signed in to a Rin Chat account it comes with a short **code** (9 letters and numbers) and a link, `rin.chat/join/<code>`, which are easier to send; *Show full invite* gives the long one too. On an Android phone with Rin Chat installed, tapping the link opens the app with the code filled in. rin.chat holds the invite behind the code until it ends or you revoke it, and a code works only a few times. Send it over something you trust, such as a private message.
4. When they paste it, they appear under *Waiting to join* with their name (and their internet address when they connect directly). Choose **Allow** or **Deny**.
5. Read your **security code** (four groups of letters and numbers) to each other, by voice if you can. If theirs differs, something is in the middle: stop hosting.

A game holds six people, you included. If your address changes while players are in, the panel gives you a **reconnect code** to send them (a short code and link when you are signed in); it lets nobody new in. Through rin.chat your game's address never changes, so the panel offers one only while a player can't connect.

#### Joining a game

Open **Library → Multiplayer** and paste what the host sent: the code, the rin.chat link or the full invite. On the desktop, opening the link starts Rin Chat there with the code filled in. Read the warning, compare the **security code** with the host (by voice if you can; it matters most when the invite came by code, through rin.chat), pick which of your personas to play (someone with none can make one there from just a name), and choose **Join**. You wait until the host lets you in; then the game opens as a chat in the chat screen and works like any chat: your chat style, notes, Find, Copy, read aloud, emoji, the mic and expand. You play the persona you joined with for the whole game; it stays in your vault, and the host gets only its name, description and a small picture (your edits to it reach the host). Games you've joined stay listed there to **Rejoin** after a restart; **Forget** drops one from the list. A reconnect code from the host goes in the same box.

The host's character is a hidden stand-in card that only backs the game's chat: it never shows in your Library, pickers or search. If the host shares the character cards, the card view shows them read only, and **Save character** on the game's line adds the character to your Library as a new card, tagged *multiplayer*, with a note saying whose game it came from. With sharing off, nothing of the host's character can be saved, exported or copied.

#### Turns and rounds

A bar above the message box shows the round. Each player in turn writes a line or passes; a line appears in the chat at once, a pass never reaches the AI. When everyone has gone, the character replies to the whole round, which it receives as one message with a `Name: line` for each player. The host's own turn is their message box as usual; a player's message box sends on their turn, and until then the line above it says who everyone is waiting for, with **Pass** beside it on their turn.

- *In order, one at a time* (the default) or *Everyone once, any order*.
- The host can **Skip** whoever is up, **Reply now** to end the round early, reorder players, kick someone (their lines stay), and set a turn timeout (1, 2, 5 or 10 minutes, then the turn passes by itself).
- *Who {{user}} is*: every player's name (the default), the first player, or whoever wrote last. The character always gets every player's persona either way.
- The host can still edit, delete, swipe and regenerate; players can't.

#### Group chats: talking to one character

In a group chat, a player can address their line to one character with the **To** pick on their turn line (the host's is on the round bar). The line shows who it is to, the model reads it as "Ana (to Dottie): ...", and when the round closes the characters addressed answer, each once, in the order they were first addressed, muted ones included. With no one addressed, the group answers as it is set to. The pick resets after each turn.

#### What players can and can't do

Players see this chat as your app shows it, the other players' names and pictures, and the round. They never see your keys, your settings or anything else in your vault. What they type reaches the AI as their line and nothing else: no macros, no commands, no dice. Continue, the reply length, regenerate, edits, the Director, pictures and attachments stay with the host; so do Variables and the chat's lorebook. Each player's notes stay on their own device. The site's Alpha Tester and contest API can't be used for multiplayer.

#### This game's switches

The hosting panel holds switches for this one game, all off unless you turn them on:

- *Players may keep a copy of the chat*: players keep the transcript (and the Party Chat) after they leave. Without it, a player's copy shows only while they are in the game.
- *Let players see the character cards*: the picture, description, personality, scenario, system prompt, example dialogue, first messages, the character's own lorebook and the creator's notes, read only. Your own notes on a card, your folders and your tags are never shared.
- *Players may use my provider for Impersonate* (below).
- *Let players see the thinking*: a reasoning model's Thinking block. While it is off, the thinking is taken out on your computer and never sent; turning it on or off updates players at once.
- *Players may text the characters*, with its limits (below).
- *Untagged rolls and choices go to*, for Game Mode (below), and *Roles* when the card has player roles.

What a game you host for the first time starts with is set in **Settings → Multiplayer**, under *New games start with*: turns, timeout, who {{user}} is and every switch above. After that each game keeps its own, and the panel links back to Settings. The same page holds this device's default reach and port, the address check, and **Reset certificate**, which makes every invite and every player's saved connection stop working (not while hosting).

#### Impersonate with the host's provider

**Impersonate** (or `/impersonate`) drafts a player's line with their own provider. If the host allows it, the line above the message box offers *Use the host's provider* instead: the draft then runs on the host's provider and keys, one at a time per player, only on their turn, at most 6 in 10 minutes. Stop cancels a draft on its way.

#### Private texts

On a card with texting, *Players may text the characters* lets each player text the characters through the host's provider, quietly: nothing shows on the host's screen while they do. A player's thread is theirs alone. The host sets how many texts a player may send an hour (5, 10, 20 or 40) and how long one may be (200, 500 or 1,000 characters); one text is on its way at a time. When a player finishes a thread, it becomes their turn, so the story learns what was said.

#### Game Mode at the table

- **Sheets.** On a Game Master card, every player gets a character sheet of their own, and the GM is told whose sheet is whose. Players see the on-screen stats, the card's look and background, and their own sheet (read only); the host's sheet panel has a switcher to see and fix every player's sheet.
- **Making a character.** Each player builds one with the usual builder, or picks one of their Game Personas that fits the game; the host's app checks it against the game's sheet and seats it.
- **Addressed rolls and choices.** The GM can give a roll or a choice to one player (`| for ana`): it shows their name, and only they can take it. A player rolls on their own device, and the host's app applies the modifier and target from their sheet. Answering a roll, a choice or a form is that player's turn. *Untagged rolls and choices go to* decides who gets the ones the GM gave to no one: whoever's turn it is, or the player the host picks on the round bar.
- **World tools.** On a world-sim card, players get the Calendar (read only), the Map, Give, Endings, Achievements and the Gallery, all showing the host's game. Giving a gift is that player's turn.
- **Travel votes.** The party shares one place, so travel from the map or Go to becomes a vote: everyone sees who wants to go where, with Go and Stay. It passes when most of the connected players, host included, say Go, and the host can **Approve now** or **Cancel**. One vote runs at a time, and it closes after two minutes or when the round ends. With nobody connected, the host travels at once.

#### Player roles

A card can name parts for its players in the card editor's **Player roles** section, like *Brother: Dottie's older brother, protective* (The Forge suggests them when an idea has several player characters). Where that player's name goes, the card writes `{{role:Brother}}`. In a hosted game it is the name of whoever the host gives the role to under **Roles** in the hosting panel, and the model is told who plays what. A role nobody has, a name the card does not define, or a solo chat reads exactly as `{{user}}` does, so the card still works for one player; `{{user}}` itself never changes. In a group chat, every member card's roles are offered, the same name being one role. Players see their role on their turn line and can ask for one in Party Chat; only the host gives roles out.

#### Party Chat

The speech-bubbles button beside Notes opens a chat for everyone at the table, host included, to talk outside the story ("brb", "who's rolling?"). A number on the button counts new lines. It never reaches the story or the AI, and it is plain text. The host's chat keeps it; players keep it only if the host lets them keep a copy.

#### Turn notifications

For the host and players alike, set in **Settings → Multiplayer** on each device:

- *Another player took their turn*: a soft sound, silent while you are typing.
- *It's your turn*: a stronger sound at once. While Rin Chat is in the background its taskbar button flashes too (a switch, on by default).
- *Still your turn*: if you are away or have not typed after a minute (30 seconds to 5 minutes), a notification "Your turn in" the chat, which opens it when clicked, and the sound again; once, or every 2, 5 or 10 minutes.
- *Characters replied*: off unless you turn it on.

Each has its own sound, one of four built in or your own Ogg, Opus or MP3 file (2 MB at most, kept in your vault), with Preview and one volume for all of them.

#### Leaving a game

**Leave** on the game's line asks first. If the host lets players keep a copy, you choose *Leave, keep this chat* (it stays in your chats, marked as a multiplayer game with the host's name, opens as the game did, and is listed in Library → Multiplayer) or *Leave, delete it*. Without a copy, leaving deletes the game's chat. Either way that deletes the game's stand-in character and the pictures copied for the game with it, never another game's. You need a new invite to come back.

#### Two ways to connect

**Through rin.chat.** Your app and each player's connect out to rin.chat's relay, which passes the game between you. It works on any network, with nothing to set up on your router. Hosting this way needs a Rin Chat account with a verified email (Settings → Account & Security); the people you invite need no account.

**The internet, directly.** Rin Chat asks your router to open the port (UPnP, PCP or NAT-PMP), keeps it open while you host, and closes it when you stop or quit; one left by a crash is closed at the next start. If the panel says your router is behind another network, your provider shares one address among many customers (CGNAT) and nobody can reach you directly: use the relay or a VPN instead. The optional *Check my internet address with api.rin.chat* switch (Settings → Multiplayer) asks which address it sees you on, which catches a provider that blocks incoming connections; it is off unless you turn it on.

**Forwarding the port by hand**, when your router didn't open it:

1. The panel shows the port (8790 unless you changed it) and this computer's address on your network, such as 192.168.1.20.
2. Open your router's admin page (often http://192.168.1.1 or http://192.168.0.1; the address and password are usually on a sticker on the router) and find *Port forwarding* (also called Virtual servers or NAT).
3. Add a rule: protocol **TCP**, external port and internal port the same as the panel's port, internal address this computer's. Save it.
4. Look up your internet address (your router's status page shows it, or turn on the check) and type it into *Your internet address*. New invites carry it.
5. If Windows asks whether Rin Chat may use the network, allow Private networks; leave Public unchecked unless you host on public Wi-Fi.

**Through Tailscale** (or another VPN like it), which works even behind CGNAT and keeps your home address private:

1. Install Tailscale on your computer and sign in; your friends do the same, and you share your computer with them from Tailscale's admin page (or invite them to your tailnet).
2. Host with *This network and VPNs*. Invites include your Tailscale address, and their app connects to it.

#### How the relay works, and what it can see

The game is encrypted between your app and each player's app, end to end, with the certificate whose fingerprint is the security code. The relay only passes that encrypted data along: it sees ciphertext and nothing of the chat. The relay and Cloudflare, which sits in front of it, see the internet address each connection comes from; it is used only to limit how fast connections may arrive, and it is never logged. The relay's logs never hold chat content or internet addresses, and its statistics are totals only. Players don't learn each other's addresses or yours.

#### Limits

- Six people a game, the host included.
- A rin.chat room closes 10 hours after it opens; the panel offers **Reopen**, and invites and players carry over.
- Each host has 1 GB of relay data a day, which resets at midnight UTC, and at most two games open through rin.chat at once.
- The relay is free for now with a Rin Chat account, but the free option may go away in the future depending on usage and hosting costs.

#### What each side learns

Through rin.chat, nobody at the table learns anyone's internet address. Joining directly over the internet, every player learns the host's internet address, which shows roughly where they are, and the host learns each player's; players don't learn each other's. Through a VPN everyone sees only VPN addresses.

#### Troubleshooting

- *Hosting through rin.chat needs a free Rin Chat account*: sign in or create one under Settings → Account & Security.
- *Needs a verified email*: use the link in the email Rin Chat sent, then start hosting again.
- *You've used today's 1 GB of relay data*, *Too many games were opened through rin.chat*, *You already have two games open* or *the relay has used this month's data*: the relay refused this room. Wait, stop another game, or choose **Use direct instead**, which the panel offers (it shows your internet address to the people you invite, and never switches by itself).
- *Couldn't reach rin.chat's relay* or *Couldn't reach the host through rin.chat*: check your connection, and that the host is hosting right now.
- *Couldn't reach the host* (direct): the port isn't open or the host is behind CGNAT. Forward the port by hand, or use the relay or Tailscale.
- *Something else answered at the host's address*: the security check failed, so Rin Chat stopped. Ask for a new invite over a channel you trust.
- *This invite has been used, has expired or was revoked*, or *That invite code isn't valid* or *has been used too many times*: ask the host for a new invite.
- *Couldn't reach rin.chat to look up that code*: check your connection, or ask the host for the full invite (Show full invite in their panel).
