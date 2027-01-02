# Rin Chat Troubleshooting and FAQ

> Read this on [rin.chat](https://rin.chat/guide/troubleshooting/), with screenshots. Generated from the guide in Rin Chat 1.2.5; changes made here are overwritten by the next release.

## Troubleshooting & FAQ

The questions that come up most, and what to check first.

**I have a ChatGPT / Claude subscription — can I use that?** No. A consumer subscription only covers those companies' own apps. Rin Chat needs **API access**, which is billed separately: you sign up with a provider, create an **API key** (a long secret string you paste into Settings → LLM Providers), and pay per message instead of monthly. Providers that resell many models behind one key — OpenRouter, NanoGPT — are the easiest start. The alternative is free: run a model on your own machine with LM Studio, Ollama or KoboldCpp, where there is no key and no bill.

**Where is everything stored?** By default in `Documents/rin-chat/<your account name>/`. You can move it in Settings → Data & Backup.

**The model returns nothing, or only thinking.** A reasoning model spends its token budget thinking before it writes. Extra headroom is only added when you pick an explicit effort tier — on *Auto* there is none. Set an effort level in the config's *Reasoning* section, or raise **Max response tokens** — both in Settings → Generation Configs.

**The developer gave me a fix code.** Paste it into Settings → Diagnostics → **Apply a settings fix** and press **Check the fix**. A window lists every change beside what is set now; untick any you want to keep, then apply. **Undo** in the same place puts them all back. Only codes signed by Rin Chat's developer are accepted, and a fix can only change generation and chat display settings, never keys, providers or your data, so a code posted by anyone else will not work.

**The update offer comes back every time I open the app (Windows).** Rin Chat is installed in two folders. Updates go to the folder the installer last used, but your shortcut opens the other, older copy, so each launch is the old version asking to update again. The app says so in a strip at the top and lists every copy in Settings → Updates, with a button to show each one in its folder. Open Rin Chat from the updated copy and uninstall the others in Windows Settings → Apps, leaving *delete app data* unticked: your characters and chats are stored apart from the app and are not touched.

**Updating asks for administrator access (Windows).** Rin Chat is installed in a folder only an administrator can change, so Windows asks for approval when an update installs. Settings → Updates shows the folder and a **Fix permissions** button that gives your account permission to change that folder, after one administrator prompt, so later updates install without asking. In Program Files or another system folder, the prompt is expected and stays.

**Replies get cut off mid-sentence.** Raise *Max response tokens* in your generation config, or turn on *Continue truncated replies* (Settings → Automation, off by default), which carries on a reply that hit the technical token cap. It *only runs while Length is set to Auto* — with Short/Medium/Long, hitting the cap is treated as the limit you asked for. Either switch Length to Auto, or raise the cap.

**An error number came back:**

- **401 / 403**: the API key is missing, wrong, or lacks access to that model.
- **404**: the model id doesn't exist on that endpoint. The model field is free text; check the spelling against the provider's list.
- **402**: out of credit. A brand-new key with no money on the account returns this.
- **429**: rate-limited, or too many requests too quickly.
- **400**: often the prompt is longer than the model's context window; lower **Max context tokens** in Settings → Generation Configs.
- **Connection refused / failed to fetch**: a local server (LM Studio, Ollama, KoboldCpp) isn't running, or the URL/port is wrong.

> **Tip:** Use **Test** in Settings → LLM Providers, or ask the same question in Direct Chat — it sends no card, persona or lore, so a clean answer there means the problem is your card or settings, not the provider.

**My lorebook entry never triggers.** Keyword scanning reads only the **last 4 messages** by default — a keyword mentioned earlier has already scrolled out of the scan window. Give the entry a keyword that keeps recurring, raise that entry's own scan depth, or set it to always-on. Check what actually fired in **Session info → Lorebook**.

**Keyboard shortcuts do nothing.** Shortcuts with no modifier (`E`, `C`, `←`, `→`, `/`, `?`) are deliberately ignored while your cursor is in a text box, so typing can't fire them. Click outside the message box first.

**There's no Regenerate button on an older reply.** Regenerate, swipes and Continue act on the *last* message only — rewriting an older one would strand every reply written against it. Delete back to it (Shift-click Delete removes that message and everything after), or branch from it.

**Where is my data, and can I move it?** Everything lives in the app's data folder, which you can relocate in Settings → Data & Backup. To move to another computer, export a full backup there and restore it on the other machine — see Export, import & backup for what the file does and does not protect.

**I forgot my password.** There's no master reset — the vault key is derived from your password. Two things can get you back in, and both must exist *before* you're locked out: your **recovery kit**, or an **AICC account linked while unlocked**. With neither, the data cannot be decrypted by anyone, including us. Set one up now if you haven't: Account & security.

**My browser says the connection isn't private (phone remote).** Expected — the desktop serves HTTPS with a certificate it generated itself, which no public authority has signed. The traffic is still encrypted. Compare the fingerprint shown in Settings → Remote Access and continue. Phone remote access covers pairing problems.

**Something looks wrong / I want to report a bug.** Session info → Exchanges shows the exact request and response (your API key redacted) — that, and what you expected instead, is almost always enough to diagnose it.

**Reporting a bug.** **Report a bug** is at the top of Settings beside Get support, in Settings → Diagnostics, and in the title bar's ☰ menu. Say how to reach you (email, Discord username, a name, or anonymous), pick where it happened, describe what you did and what went wrong, and add up to five screenshots by choosing, dropping or pasting them. **Attach the debug log** is on by default: the log holds your recent prompts and replies, so it carries chat text, and **Include the prompts and replies** leaves those out while keeping the errors. API keys, tokens, passwords, email addresses and your user folder's name are taken out first, and **View what will be sent** shows the exact text. **What's included** lists the system details that go with every report: the app version, your system, CPU, memory, graphics card, screen and language, and which kind of provider is active, never its address, key or model. Closing the form keeps what you wrote until you quit the app. After sending, you get a report id to mention on Discord. Reports are sent from the computer or the Android app, not from the phone remote.

## Diagnostics & usage

Two pages for checking on the app itself: Settings → Diagnostics and Settings → Usage. Both are desktop only.

**Diagnostics** holds these cards:

- **Card health check**: the tips at the top of the card editor. *Show health check tips* turns them on or off, and *Dismissed tips* brings back the ones you hid.
- **Debug log**: records the last ~300 exchanges with your AI provider, plus errors, and expires them after 24 hours. *Export the log* writes a plain-text file that includes your prompts and chat content (keys redacted), so only share it with someone you trust. *Clear the log* discards everything recorded, and *Get help* opens the community Discord, which is the support channel. More in Export, import & backup.
- **Database**: *Compact database* rebuilds the encrypted database file to give back the space deleted data leaves inside it, such as old Chat Inspect exchanges once they are trimmed; Rin Chat pauses while it runs, and it needs about as much free disk space as the database.
- **Local API for tools**: lets a program on this computer file bug reports, and read or import your cards if you allow it; see below.
- **Apply a settings fix**: for a fix code from the developer; see Troubleshooting & FAQ.
- **Models that fit this computer**: measures this computer's RAM and graphics memory, lists GGUF models on Hugging Face (search them with the box), and shows the largest version of each one that fits: *Fits on the graphics card*, *Partly in RAM, slower*, or *Too big*. Sizes include about 1.5 GB for the conversation, so treat the verdict as a guide. Rin Chat runs none of these itself; each row hands the model to an app that does.
- **Guided tours**: *Tour of the app* (the title bar, the library, lorebooks, and how providers and generation configs fit together) starts straight away; *Tour of the chat* starts the next time you open a chat.

On a row of the model finder: **Download in Ollama** while Ollama is running (otherwise **Copy Ollama command**), **Open in LM Studio**, **Open on Hugging Face**, and **Run with KoboldCpp** once Rin Chat has a KoboldCpp of its own, which downloads that file into your models folder. To set one of the apps up as a provider, see the Local app card in Providers & the LLM API.

**Local API for tools** (desktop app, off until you turn it on) lets a program on this computer, such as an AI assistant that hits a bug while working with Rin Chat, file a bug report through the app, and, only if you turn on the card switches below, read, import and update your cards. It never sees your chats, keys or settings. It listens at `http://127.0.0.1` on the port shown (47823 unless you change it), only while Rin Chat is unlocked (locking it stops the API at once), and only for requests carrying the **Access token**; **Regenerate** makes a new one and the old one stops working. Requests from web pages are refused.

- `GET /v1/status` answers `{"app": "Rin Chat", "version", "apiVersion": 1, "ok": true}`.
- `POST /v1/bug-reports` takes JSON (or multipart with the same names): `tool` (its name, required), `message` (required), and optionally `title`, `area`, `contact`, `includeDebugLog` and `screenshots` (up to five base64 PNG, JPEG or WebP pictures, 5 MB each). Rin Chat adds the same system details as Report a bug, takes out secrets the same way, and answers `201` with the report id.

```
curl -X POST http://127.0.0.1:47823/v1/bug-reports \
  -H "Authorization: Bearer <access token>" \
  -H "Content-Type: application/json" \
  -d '{"tool": "Quill", "title": "Save failed", "message": "What happened, step by step."}'
```

Errors: `401` a missing or wrong token, `403` a request from a web page, `413` too large, `415` not JSON or multipart, `422` a missing or invalid field, `423` Rin Chat is locked, `429` over **Reports per hour** (10 unless you change it), `502` the report server could not be reached; the report server's own refusals come back as they are. The debug log goes with a tool's report only when the tool asks for it AND you turned on **Debug log in tool reports**, and even then without your prompts and replies. Every report a tool files shows a notice with **View**, and the last ten are listed under **Reports filed by tools** with exactly what each sent.

**Cards through the Local API.** Two more switches, both off until you turn them on, let a program such as your own card manager work with your library:

- **Read and export cards**: it can list your cards (id, name, creator, folder, tags, when each was last saved, a fingerprint that changes when the card does, and the program's own information about it), or only those saved since a given time, list your folders, and export any card as Rin Chat or SillyTavern JSON or PNG, the same file the Export menu writes.
- **Import and edit cards**: it can import cards, up to 100 at a time, through the same import as the Import button: the same formats, repairs and duplicate checks, filed in the folder it names or in none, with the tags it names or your **New tags on import** choice (Ask brings every tag). A card you already have is skipped, and one with the same name and creator but different content is left alone for the program to update on purpose. It can update one card or up to 100 at a time: its content and art (like Replace on import), its tags, its folder (one that exists; it never makes folders), or any of these alone. Notes, favorite and chats stay. Before each update, **History** in the card editor keeps the card as it was, so you can undo it; an update that would change nothing is skipped.

A program can keep its own information on a card, an `external` object, so it needs no list of its own matching its cards to yours. Rin Chat keeps it beside the card, never inside it: an export and aicharactercards.com never carry it, while a full backup and sync between your devices do. Its `id`, when it has one, is unique across your library, and the program can read or update a card by it. If several programs share your library, each should keep its own details under a key of its own (`{"id": "…", "quill": {…}}`); `id` is the one key they share. Deleting a card deletes its `external` too. A restore or a sync never moves an `id` off the card that has it here: that card keeps it, and the restore or sync lists the card that wanted it.

Importing a card you already have answers `duplicate`. If that card had no `external`, it takes the one sent, and the answer says so in `changes.external: {"from": null, "to": {…}}`. If it already had a different one, it keeps it: the answer has `externalKept: true` and a `message`, and its `externalId` is the card's own.

Adding `?dryRun=1` to an import or update answers exactly what it would do, card by card, without changing anything, saving any History or showing a notice.

Nothing can be deleted through the API. A program's card changes show one notice that counts up while it works ("Cards from Quill: Imported 12 · Updated 3 cards"), and its recent requests are listed under **Card requests from tools**. With a switch off, the program is told which one to ask you to turn on. The endpoints are `GET /v1/cards` (`?modifiedSince=` an ISO 8601 time), `GET /v1/cards/<id>` and `GET /v1/cards/by-external/<external id>` (add `?format=png` for the PNG, `?format=entry` for the list's entry), `GET /v1/folders`, `POST /v1/cards`, `PUT /v1/cards` (up to 100 updates), `PUT /v1/cards/<id>` and `PUT /v1/cards/by-external/<external id>`. Each card a write names gets its own answer in the same shape: `ok`, `status`, `id`, `externalId`, and `error` with a `message` when it was refused. A JSON card leaves the art as it is; a PNG card, or an `image` beside it, replaces it. Send writes one after another: there is no rate limit, only one write at a time.

```
curl -X POST http://127.0.0.1:47823/v1/cards \
  -H "Authorization: Bearer <access token>" \
  -F tool=Quill -F cards=@Mira.png -F cards=@Theo.json

curl -X PUT http://127.0.0.1:47823/v1/cards/by-external/quill-42 \
  -H "Authorization: Bearer <access token>" -H "Content-Type: application/json" \
  -d '{"tool": "Quill", "tags": ["fantasy"], "external": {"id": "quill-42", "quill": {"rev": 7}}}'
```

**Usage** counts every model call made on this device: chats, the Forge, summaries, titles and every other helper, including ones made with no chat open and those from a phone using remote access. Each chat's own count is under Statistics in Session info.

- **Totals**: requests, tokens sent and tokens received for today, the last 30 days and all time, plus what was served from or written to the provider's cache, and the cost where the provider reports one. Its line says whether the counts came from the provider or are estimates.
- **Last 30 days**: tokens sent and received per day.
- **By model**, **By provider** and **By purpose** (replies, swipes, chat memory, the story director, the Forge and so on): the same numbers broken down.
- **History**: *Clear usage history* forgets every recorded request on this device. Chats keep their own counts.

## Usage statistics

Rin Chat sends anonymous counts about how it's used, to `api.aicharactercards.com`. This page lists every field and what it's *for*, because "anonymous statistics" is a phrase that has been used to mean almost anything.

**Never collected, at all:** your characters, chats, prompts, personas or lorebooks — not their text, and not their names, tags or creators. Not your API keys, file paths, folder names, usernames, or the addresses of the AI providers you connect to.

**Always sent** — part of the terms of use, and not switchable:

- **That the app was installed and launched**, and once a day that it was used: the first click or key press of a day it was left open sends one more ping. Nothing about what was clicked, only that the app was in use that day. It goes with a random identifier generated on this device. It isn't derived from your hardware, means nothing anywhere else, and resets if you clear the app's data. This is simply how we know how many people use Rin Chat.
- **App version, operating system and version, CPU architecture, system language, and which package you installed** (installer, `.deb`, AppImage, `.dmg`). This decides where the work goes: whether a Linux build is worth maintaining, whether translations are worth doing, and when it's safe to stop supporting an old system rather than carrying workarounds for one nobody runs.

**Optional**: four switches in the **Anonymous usage statistics** card of Settings → Data & Backup, all **on unless you turn them off**. There's a **Turn all off** button there (and a **Turn off everything optional** one on the last screen of setup):

- **Link these reports to my aicharactercards.com account**: so one person on a laptop and a desktop counts as one person, not two. Off, the report carries only the random device identifier.
- **Which AI providers and models I use**: the provider's *preset name* and up to eight model ids, never an address. A self-hosted endpoint reports only whether it's on your own machine or out on the internet, which is why a private URL or an embedded API key can't travel with it.
- **How big my card library is**: six numbers: cards, favorites, unfiled, missing art, never chatted, and how many distinct creators. Performance work is aimed at real libraries, and this is how we know whether a thousand cards is common or rare.
- **Which features I've set up**: how many personas and lorebooks you have, how many chats in total, and whether image generation is configured (which kind, never an address). It stops us polishing something nobody uses while a popular feature waits.

> **Tip:** Nothing is sent until your vault exists, so nothing goes out before this has been shown to you. The report is sent about eight seconds *after* you unlock, never while you're waiting for anything, and a failure is silent — statistics are the least important thing the app does.

## Session info (debug inspector)

The **Session info** button in the chat topbar opens the inspector. Clicking it goes straight to Exchanges; *hovering* it gives a menu of the views below and of this chat's own tools (**Generators** and **Playground** aren't on that menu; they are tabs once the panel is open). Some entries only appear when they apply, as noted.

[Screenshot] Hovering **Session info** (the magnifier in the chat topbar).

- **Exchanges & budget:** the exact request/response sent to the model (with your API key redacted), and a bar of what's filling the context window; click it for the token breakdown. Each chat keeps up to 5 MB of these, and older ones keep their reply text but not the raw response stream; **Settings → Diagnostics → Chat Inspect** changes both.
- **Lorebook:** which world-info entries are active right now.
- **Variables:** the chat's local and global macro variables, with a 🎲 to reroll one — or **Reroll all**.
- **Generators:** what the card's inline `[Create …]` generators rolled, and what they produced.
- **Scene:** the scene tracker (edit / update / clear) — only shown when the scene tracker is enabled in Settings → Memory & Context.
- **Statistics:** turn balance, word counts, average and longest reply, a rough token total for the whole chat, and the tokens this chat has actually used. What every chat, the Forge session and helper call adds up to, per day, model and provider, is in Settings → Usage.
- **Playground:** paste text and see side by side what the model would be sent and what the chat would show; nothing is saved. With **As** set to the character's reply, type values like `gold = 3, has_key = true` into **Test variables** and the choices lock, hide and open as a chat with those values would. Macros such as `{{getvar::gold}}` still read the chat's real variables.
- **Host multiplayer:** opens this chat to friends as a multiplayer game. Desktop only, and not in a chat popped out into its own window.
- **Story map:** the chat's path as a tree, once it has a reply. Every reply is a step with its swipes as numbered chips, a choice you clicked is marked, and other chats of this character that share its opening show as branches where they part. Click a reply to jump there (a swipe chip shows that swipe), or a branch to open that chat. Long chats show the newest part first, with **Show earlier**.
- **Chat note:** a short note for yourself, shown under the chat's name in its chat list and never sent to the model.
- **Use the card's art in this chat:** only while the chat has art of its own (see Image generation in chats); goes back to the card's picture.
- **Model for this chat** and **Images for this chat:** only while the chat has its own config or image provider pinned; each opens its picker.
- **Extensions:** which extensions run in this chat. Desktop only.
- **Fandom wiki:** the Fandom wiki web search reads for this character's canon, by its name or address (`arcane` or `arcane.fandom.com`); empty for none. Only while Settings → Web Search is on with Fandom allowed.
- **Feature tour:** replays the guided first-run tour of the chat controls, any time.

Above the message box, the **context meter** breaks the window into one segment per thing filling it — hover a segment for its share. When older turns start being dropped it says *trimming* and shows which messages are still being sent, and dividers appear in the transcript at the cut-off points. Its count starts as an estimate; once your provider reports how many tokens a request really used, the meter scales to match and its breakdown shows that last reported count.

> **Tip:** If a reply looks off, the Exchanges tab shows exactly what the model received — the fastest way to debug prompts, lore, and macros.
