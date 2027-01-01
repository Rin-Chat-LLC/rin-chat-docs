# Getting Started with Rin Chat

> Read this on [rin.chat](https://rin.chat/guide/getting-started/), with screenshots. Generated from the guide in Rin Chat 1.2.4; changes made here are overwritten by the next release.

## Getting started

#### Three steps to your first chat

1. Connect a provider. First-run setup already offers this as its **Set up an AI** step, which walks you through a cloud service or a model on your own PC (see Set up an AI), or shows the plain provider form if you know your way around; if you did it, this step is done. You can run it again from Settings → LLM Providers → Set up an AI, or add a provider yourself in Settings → LLM Providers with its URL and API key, then pick your **model** in Settings → Generation Configs, which is where a provider and a model are paired up.
2. Go to the **Library**. A few characters are already there to try (see **The built-in cards** below). Add your own by importing a card (drag in a `.json`/`.png`, or use Import) or creating one with **New character** (the first button of the library toolbar).
3. Open the character → **New chat** → type a message and press `Enter`.

> **Tip:** No provider yet? A local one like LM Studio or Ollama needs no API key — just point the URL at it and pick a model.

Rin Chat is a local-first roleplay chat app. Your characters, chats and API keys are stored **encrypted on this device** and are never uploaded; everything that does leave your machine is listed in Terms of use & privacy. You set up a local account with a password at first run; see Account & security. For a list of common tasks, see How do I.

#### The built-in cards

Your library starts with these, each a card like any other:

- **Rin's Arcade**: six mini-games in one card, hosted by Rin. The showcase for interactive replies (choice buttons, picks, timed choices and reveals), with a document style of its own. A good first chat.
- **Belden Falls 4:17**: a small mystery in a living town. The showcase for the world sim: a clock with timed events, places with opening hours and travel, a map, relationship meters, gifts, texting, a calendar, endings, achievements and a gallery, with its own chat style and pictures.
- **Game Mode DM — Game Master**: a Game Master card for Game Mode, a fantasy adventure with choice buttons, dice and a character sheet. Nothing to configure.
- **Jinx Wilder**: an ordinary character card, a young witch whose spells rarely go to plan. Plain roleplay, no game features.
- **Rin**: Rin herself, to hang out with, with her outfit pictures. Not in the Android app.

New here? Start with **Rin's Arcade** or **Belden Falls 4:17** to see what a card can do beyond text. Changed one and want it back? *Tools → Restore as shipped* in its editor puts it back field by field, saving your version to History first. Deleted one? Settings → Card Library → Restore built-in cards brings it back as it shipped.

#### Finding your way around

**The app at a glance.** Everything is reached from the title bar: **Library** (your characters, and where chats start; its **Personas** row is who *you* are. Tabs along its top hold **Lorebooks** for reusable lore, **Generators**, **Document styles**, **Bundles**, **Multiplayer** for games with friends and, with a linked aicharactercards.com account, **My listings** and **Browse AICC**), **All chats** (every chat with every character in one list, newest first), **Tools** (tabs for **The Forge**, which builds a character, a lorebook, a generator or a document style by talking it through, **Image Studio**, **Story Maker** and **Direct Chat**; hover either button to jump straight to a tab), and **Guide** (this page). To their right: the **☰** menu, the **gear** for Settings, a **phone** icon for reading chats on your phone, the **bell**, and a **search** button — `Ctrl`+`K` from anywhere.

**The bell.** Every message the app shows you, like an import's result, a saved file, an error in a chat or an extension's note, is also kept under the bell, newest first, with where it came from and when (hover the time for the exact one). A number on it counts the ones you have not seen, red when one is an error; opening it marks them seen, and the ones that arrived since you last looked are marked **New**. At most four stay on screen at once; the rest go straight to the bell. Where a message had a button, such as Show in folder, Copy, Open chat or an import's Show what's inside, it is there too. It keeps the last 100 and forgets them when you sign out or close Rin Chat, since they can quote your chats; Clear all empties it sooner.

**Simple and Full view.** The **View** switch, under the search box at the top of the Settings list, picks how much the app shows. **Simple** keeps the essentials: in Settings, setting up a provider, chatting and making things look the way you like, without System Prompts, Task Models, the samplers, Macros & Regex or the expert tools in Diagnostics (getting help, reporting a bug, the debug log and settings fixes stay); in a chat, the everyday buttons, with one rolling memory (the Summary) and no context meter; in the card editor, the writing (description, personality, greetings, examples, pictures, tags and the lorebook) without the author's tools such as prompts, regex scripts, styles and generators. **Full** shows everything, from sampler tuning and regex scripts to the Author's Note, Session info, Director and Course. Search and Ask Rin always find every setting, and opening an advanced one switches to Full. An advanced setting you changed stays visible in Simple, marked *changed*, so a tweak is never hidden. A new install asks whether you have used an app like this before: new, or from a site like Character.AI or JanitorAI, starts in Simple; from SillyTavern, in Full.

**Features.** Settings → Features has a switch for each big mode: Game Mode (with the living-world tools such as a clock, weather or a map), Story mode (Story Maker), the Story Director, Image generation, Voice, Multiplayer, Extensions and the Discord bot. Off hides a mode's buttons, menus and settings pages, and deletes nothing. A button, page or tool you remember but cannot find is most likely switched off there, or hidden by Simple view. With Game Mode off, a Game Master card's chat plays as a normal chat, and a bar says the card may not work properly without Game Mode, with **Turn it on** and **Not now** (that chat stops asking); a chat with a Story Director run opened while the Director is off gets the same bar. A link to a mode that is off asks to turn it on. Character chat, group chats, lorebooks, the card editor, the Forge and phone remote access are always on.

▶ Take the app tour the quick look around, whenever you want it.

**Questions, bug reports, or just want to hang out?** Join the community Discord: discord.rin.chat.

## How do I

Common tasks, each with the section that explains it and, where there is one, the Settings page it is done on.

- Find a button, page or mode I can't see (Game Mode, pictures, voice, multiplayer): Getting started, Settings → Features, or the View switch at the top of Settings
- Connect an AI provider or a local model: Providers & the LLM API, Settings → LLM Providers
- Change which model writes the replies: Providers & the LLM API, Settings → Generation Configs
- Run background jobs on a cheaper model: Providers & the LLM API, Settings → Task Models
- Change the system prompt: Prompting & steering, Settings → System Prompts
- Import a character card: Characters & the library, Settings → Import & Export
- Move everything over from SillyTavern: Import from SillyTavern
- Make a character by talking it through: the Forge, Settings → The Forge
- Edit a character card: The card editor
- Set who I am in a chat: Personas (who you are), Settings → Personas
- Add lore the model sees only when it matters: Lorebooks, Settings → Lorebook Activation
- Keep a long chat on track: Memory & context, Settings → Memory & Context
- Regenerate, swipe or steer a reply: Chatting: the essentials
- Find or replace text in a chat: Chatting: the essentials, Settings → Shortcuts
- Get a sound or notification when a reply is done: Chatting: the essentials, Settings → Notifications
- Chat with several characters at once: Group chats
- Play a game with dice and a character sheet: Game Mode
- Let replies look things up on the web: Web search, Settings → Web Search
- Make pictures in a chat: Image generation in chats, Settings → Image Providers
- Have replies read aloud, or dictate: Voice: text to speech & dictation, Settings → Voice Providers
- See exactly what was sent to the model: Session info (debug inspector)
- Use Rin Chat from my phone's browser: Phone remote access, Settings → Remote Access
- Keep my phone and computer in sync: Sync between your devices, Settings → Account & Security
- Play a chat with friends online: Multiplayer, Settings → Multiplayer
- Put a character in my Discord server: Discord bot, Settings → Discord bot
- Install an extension: Extensions, Settings → Extensions
- Back up or restore everything: Export, import & backup, Settings → Data & Backup
- Change the theme, colors or background: Appearance, themes & backgrounds, Settings → Theme & Colors
- Rebind a keyboard shortcut: Shortcuts & tips, Settings → Shortcuts
- Get back in if I forget my password: Account & security, Settings → Account & Security
- Report a bug: Troubleshooting & FAQ, Settings → Diagnostics

## Ask Rin (pop out, float, size)

Rin is the little animated character beside the Guide. Press **Ask Rin** under her, type a question about Rin Chat and press Enter: she answers in a bubble above her head, from this guide's own text and the list of every setting, with links to the sections she used. The answer is written by your active AI provider, so each question costs a small generation; she only knows what this guide and the settings say. Close the bubble with its **×**. She shrinks to fit the margin beside the Guide, down to the width of her bar. On a window too narrow for even that, a question box at the top of the Guide takes her place and works the same way, and the speech-bubble button at the top right of the Guide pops her out to float instead.

She thinks while an answer is being written, celebrates when it arrives and keeps an eye on it while it is open, and looks embarrassed if something goes wrong or you click her. When she has nothing else to do she glances at your pointer, then rests for about ten seconds before she looks again.

**Her bar**, under her:

- **Ask Rin** opens the question box. Its **×**, or Escape, closes it.
- **S / M / L** cycles her size: small, medium (the default) or large. The size is shared by both places she can stand; beside the Guide it is the largest she gets, and a narrow window shows her smaller.
- **↗** pops her out into a small window that floats above every other app, so you can ask about Rin Chat from anywhere. Drag her by her body to move her; she stays where you leave her, comes back when Rin Chat starts if you left her out, and steps away while the app is locked. A link in her answer opens that section here, or Settings at that setting. Her **×** puts her back beside the Guide.

**She finds settings from here too.** When a setting does what you asked ("how do I set up Chatterbox?"), the first link under her answer names it with a ↗; click it and Settings opens on that page, scrolled to the setting and highlighted. Without an AI provider, or if the call fails, she still points at the closest section or setting rather than giving up. To keep her still, turn off *Animate Rin* in Settings → Sizing & Layout.

**She helps in Settings too.** While Settings is open, an **Ask Rin** button waits in the window's bottom-right corner; press it and she appears, smaller, ready for your question, and she goes back to the button when you close her box and her answer. Drag her (or the button) anywhere and she stays there. Ask her about a setting ("how do I set the context limit?") and she opens its page, scrolls to it and highlights it, with a line on what it does and links to the guide sections behind it. Without an AI provider she still jumps to the closest match.

## Updates

Rin Chat checks for a new version once when it starts, and shows a strip at the top if there is one. It **never installs or restarts by itself** — a surprise relaunch could interrupt a reply. **Later** dismisses the strip until next launch.

- **Check manually** with **Check for updates** in the **This version** card of Settings → Updates, which also shows the version installed now. Unlike the launch check it tells you when you're already up to date, and shows the release notes *before* you install.
- Installing downloads in the background and applies on the **next restart**. A **Restart now** button appears when it's ready.
- On Linux, a `.deb` install can't replace its own files, so the update is handed to your package manager behind the system password prompt. If your desktop has no way to ask for that password, the app points you at the download page instead of a button that can't work.
- If an update is rejected for a **bad signature**, that's the release, not your install — the app refuses to run a file that doesn't match what was published.

> **Tip:** **Only move forward.** Installing an *older* version can leave your vault in a mixed state — the storage layout and account format change between releases, and older versions can't read newer data. Keep your recovery kit saved before updating, and don't run an older installer.

## Shortcuts & tips

[Screenshot] Settings → Shortcuts — every in-chat shortcut, rebindable, with *not while typing* marking the ones suppressed while your cursor is in a text box.

**In a chat**, most of these act on the *last* message. All of them can be rebound or switched off in the **In-chat shortcuts** card of Settings → Shortcuts, which also has **Reset to defaults**.

- `Ctrl`+`R` Regenerate last reply.
- `←` Previous swipe / `→` Next swipe / new one: step through that reply's alternates, and `→` past the last one generates a new alternate. In a chat you haven't started, they page through the character's greetings instead.
- `E` Edit last message · `C` Continue last reply.
- `/` Jump to composer (the message box) · `?` Show shortcuts (this list, in the chat).
- `Ctrl`+`F` Find in chat: searches every message, with find and replace (see Chatting: the essentials).
- `Ctrl`+`Shift`+`C` Copy with formatting: highlight text in a message first; it copies the markdown behind it (`*italics*`, `**bold**` and the rest) instead of the plain text. With nothing highlighted in a message, or in a text box, the keys do what they always did.

> **Tip:** A shortcut with **no modifier** (←, →, E, C, /, ?) is ignored while your cursor is in a text box — otherwise typing "certainly" would fire Continue. Click away from the message box, or use the buttons.

**Writing:**

- `Enter` send · `Shift`+`Enter` newline. Flip this in Settings → Chat Display and `Ctrl`+`Enter` sends instead.
- `Ctrl`+`Shift`+`Enter` send with directions for the reply (the same as Shift-clicking Send).
- `Ctrl`+`I` italics · `Ctrl`+`B` bold · `Ctrl`+`Q` quotes · `Ctrl`+`E` inline code — they wrap whatever is selected, in the message box, a message editor, or the full-screen editor. Change them, or add your own wrappers, in the **Text formatting shortcuts** card of Settings → Shortcuts; they're in the right-click menu too, and a wrapper with no key is menu-only.
- Type `/` for slash commands, `{{` for macros, `[` for tags, and a colon with two letters for emoji by their Discord codes (`:smile`; a whole `:fire:` turns into the emoji). `↑`/`↓` to move, `Tab` or `Enter` to accept, `Esc` to dismiss.
- `Ctrl`+`Shift`+`V` opens the clipboard-history picker (arrows + `Enter` to pick), a reliable alternative to Windows' `Win`+`V`, which doesn't paste into the app on some PCs. It's also *Paste from history* in the right-click menu. Rebind it, or switch the built-in picker off, in the **Clipboard history** card of Settings → Shortcuts.
- `Ctrl`+`Enter` confirms the Regenerate / Continue / Impersonate directions boxes.
- The **function keys** jump to a screen from anywhere. Out of the box: `F1` Guide, `F2` Settings (again to close), `F3` the Library's Characters, `F4` its Lorebooks, `F5` its Generators, `F12` sign out (locks the vault). In Settings → Shortcuts → Function keys you can move each one to another key or combination, switch any of them off, or turn the whole row off. Desktop only.

**Mouse:**

- **Shift-click** Regenerate, Continue, Impersonate, or a group member's chip for one-off directions. Shift-click **Delete** to also remove everything after that message.
- **Right-click** a highlighted span in a message → **Regenerate this section**. Right-click in a text box for spelling, cut/copy/paste and formatting.
- `Shift`+**right-click** in a text box gives the webview's own system menu instead. (**Add to dictionary** is in the app's menu now — it teaches Windows, so the word stops being underlined everywhere.)
- Your mouse's **side button** goes back a screen (closing Settings or search first — inside Settings it first retraces the sections you visited, as does `Alt`+`←`). Rebind or switch it off in Settings → Shortcuts.

**Everywhere:** `Ctrl`+`K` global search (characters & chats — start it with `?:` to ask this guide a question instead) · `Esc` closes the top-most dialog.

`Enter`, `Esc` and `Tab` can't be rebound — the app needs them.
