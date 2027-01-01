# Chatting in Rin Chat: Swipes, Personas and Direct Chat

> Read this on [rin.chat](https://rin.chat/guide/chatting/), with screenshots. Generated from the guide in Rin Chat 1.2.4; changes made here are overwritten by the next release.

## Chatting: the essentials

1. Open a character from the **Library** and choose **New chat**, or a saved chat from **All chats**.
2. Type in the message box and press `Enter`.
3. Hover a message for its buttons: **Regenerate** or the arrows under the last reply for another version, **Edit**, **Delete** and more.
4. Use the row above the message box for **Continue**, **Impersonate**, **Undo** and the rest.
5. Press `Ctrl`+`F` to find, or find and replace, text in the chat.

#### Sending

Type and press `Enter` to send (`Shift`+`Enter` for a newline — flip this in Settings → Chat Display, which swaps them so `Ctrl`+`Enter` sends). Clicking **Send** with an *empty* box just asks for the next reply — pressing Enter on an empty box does nothing.

You can keep typing while a reply streams; only *sending* waits for it to finish.

The ⤢ button opens the message box full screen — same shortcuts, its own Send, `Esc` to close. If you've set up dictation, the microphone works even while a reply is streaming, and sending while it's recording stops it and appends what you said.

#### Notes and attachments

The **📓 Notes** button in the chat topbar opens a scratchpad that belongs to this chat — your own notes, never sent to the model. They save as you type; if a save fails, the panel says your notes couldn't be saved (the bell keeps it too), and if they can't be loaded it says so and changes nothing.

**Attachments** (📎 beside the message box): **images** go to the model as real vision input (downscaled automatically; needs a vision-capable model — with a text-only one the app resends the turn without images and tells you). Set a **vision model** in Settings → Images and a text-only model gets that model's description of each picture instead. A model that can see gets the picture itself for the first reply. After that, a detailed description is sent in its place, written once and saved, so a picture doesn't cost its full price on every turn (**Pictures from earlier messages** on that page can send the picture every time instead). Attach it again to have it looked at afresh. A model on your own computer or network keeps getting the picture, since it costs nothing there. **Documents** — pdf, docx, odt, epub — are converted to text on your machine, and plain text files (md, txt, json, csv, code…) attach directly. Attachments stay on their message, documents are re-sent with the history every turn, and file contents can't trigger macros or generators. You can also drag files from your file manager onto the message box. The same paperclip lives in Direct Chat and the Forge.

#### Knowing when a reply is done

Settings → Notifications plays a sound when a reply finishes in a chat or in the Forge (each switched on separately; off by default on a computer, on in the phone app) while you are in another window, and, if you turn on *Also while you're in Rin Chat*, for a chat or forge that isn't the one on screen. Either way, a reply that finishes where you aren't looking puts a red count on the open-chats button and a red dot on that chat in its list, which moves to the top until you open it. Pick a built-in sound or your own Ogg, Opus or MP3 file. On a computer it can also flash the taskbar button and put a red dot on the app's taskbar icon until you come back. In the phone app, once you have left it, you get a notification naming the character instead, never what was said.

#### On each message

[Screenshot] Hovering a message reveals its actions — **copy**, **edit**, **exclude from context**, **pin**, **bookmark**, **branch**, **delete**. The header carries the message number (`#7`) and the icon for what the model can see.

Hover a message for its buttons:

- **Regenerate**: on the *last* reply only. Plain click re-rolls it; **Shift-click** opens a directions box with one-click quick prompts (Shorter, Spicier, Darker, Less repetitive…) — edit that list in Settings → Quick Actions. Directions you give the last reply are remembered and reused by the next plain click.
- **Swipes**: regenerating stacks alternates you can step through with `←` / `→` or the arrows under the reply. Stepping past the last one generates a fresh alternate. The trash icon deletes the alternate you're on. With *Swipe divergence* on (the default, in Settings → Automation), every reroll (Regenerate, a new swipe, an auto-swipe) asks the model for a genuinely different take on the same turn, shows it how the earlier versions opened and which phrases they repeat, and says to stay in character. It is sent on that reroll only, never on an ordinary reply or a Continue.
- **Edit**: inline. If the reply has a thinking block it gets its own box; that box is never sent back to the model, and clearing it deletes the block.
- **Copy**: puts the message's text on your clipboard.
- **Speak aloud**: reads the message out, when a voice is set up in Settings → Voice Providers.
- **Delete**: removes that message. **Shift-click** removes it *and everything after it*.
- **Exclude from context** (eye): keeps a message on screen but stops sending it to the model.
- **Pin to memory** (pin): always kept in context — see Memory below. With text selected in the message, it pins only the selection.
- **Bookmark** (ribbon): a place-marker you can jump back to. It changes nothing about the prompt. Once anything is bookmarked, a bookmark button appears in the topbar to jump between them.
- **Add to lorebook** (book-plus): *make it canon*. Select the text that matters (or take the whole message) and a review window lets you edit the entry, set keywords, and pick under **Save to** where it goes: **this chat's own lorebook**, read only in this chat, or the **character's built-in lorebook**, active in every chat with them from then on. It starts on whichever you used last, this chat at first. The Memory window's **Story so far** tab does the same at scale: pick how many entries (1, 3, 5, 10, 15 or 20; 3 by default) and what to read, **Recent messages** (the last 40) or **Whole chat** (read in parts that fit the model, with a count and Cancel while it works), then press **Draft entries from this chat**. The AI writes up to that many, one per distinct fact with its own keywords, and is shown both lorebooks so it skips what is already there; a draft titled like an entry already in the book it is headed for starts unticked, marked **Already in the lorebook**. They are shown together for review: accept or reject each, pick each one's book (or all at once, beside Reject all), restructure any with AI, then save the keepers in one go.
- **Branch** (git-branch): forks a new chat from that point, named `Original (Branch #1)`, leaving this one intact.

> **Tip:** Everything except Copy and Speak is switched off while a reply is streaming — including the swipe arrows, which disappear entirely. Stop the reply, or let it finish, then act.

On an *older* reply the arrows only **preview** its alternates (the counter says "2 / 3 · preview"). The chat still uses the version it was written against, and nothing is saved.

Each message shows its number (`#12`) and an icon for what the model can see: an **eye** (sent in full), a **brain** (dropped from context, but your memory still covers it), a **crossed eye** (dropped, nothing catching it), or a **ban** sign (you excluded it).

#### The reply-tools row, above the message box

[Screenshot] The reply-tools row, with the **context meter** above it — each segment is one thing filling the window, and **Summarize** appears on the right as it fills up.

Every built-in button in this row can be hidden in Settings → Chat Display, under *Reply tools* (all but *Ideas* are shown by default). Hiding only hides: slash commands, shortcuts and the Session info menu still work, and on a phone the same items leave the **+** tray. Buttons an extension adds, and its memory suggestions waiting for an answer, belong to that extension and are not listed there.

- **Course**: writes a course correction for this chat (see System Prompts, Author's Note) and opens the Author's Note window, where it shows; the same as *Run course correction* in the Session info menu.
- **Length**: Auto / Short (~80 words) / Medium (~240) / Long (~650). It *asks* the model for that length and caps the reply to match. If a thinking model spends the whole cap reasoning, see Sampling & generation settings.
- **Send with directions**: **Shift-click Send** (or `Ctrl`+`Shift`+`Enter`) to tell the model what its next reply should do ("keep it short", "have her admit the truth"). They go in right after your message for that one reply, aren't saved to the chat, and that reply's Regenerate reuses them. The wording that introduces them is the prompt profile's regenerate nudge. To redo a reply with directions, Shift-click its Regenerate; on a phone, hold it and pick **Regenerate with directions**. Tick **Course-correct first** there and the app first writes a new course correction from the chat, the reply you are redoing included, then regenerates with it; the note stays for later replies, your directions only for this one.
- **Send as a character**: write the character's next message yourself, with no AI call. Type it in the box, then **right-click Send** (on a touch screen, press and hold Send) and pick **Send as** a character; in a group chat every member is listed, muted ones too. Or type `/as Name your text` (`/sendas` works too): after `/as`  the box offers the names, and a name with spaces is typed whole. It posts as an ordinary message from that character (it counts in the story, triggers lorebook entries and is read aloud like a reply), then it's your turn: nothing replies to it. Its time shows "Written by you" on hover, and Chat statistics counts it apart from the model's replies. **Undo** takes it back into the box; **Regenerate** on it writes an AI version beside it as a swipe. Not offered in Game Mode, or to a player who joined someone else's multiplayer game.
- **Continue**: extends the last reply from where it stopped. Shift-click, or type `/continue your notes`, to steer how. Don't like where it went? **Undo** puts the reply back as it was before the Continue.
- **Impersonate**: the AI drafts *your* next message straight into the box (which goes read-only while it streams) so you can edit before sending. Shift-click (or `/impersonate …`) opens a bigger editor where you can page back through earlier drafts and highlight part of one to rewrite just that part.
- **Undo**: drops the last exchange and puts your message back in the box. If you've already started typing something else, your draft is kept instead.
- **Ideas** (off until you turn it on in Settings → Chat Display, under *Reply tools*): three one-line ideas for what you could do next. Pick one and it's written out in your voice, ready to edit and send. The same *Ideas* button is always in Impersonate's window.
- **Director**, **Image** and the **gallery** icon get their own sections below.

#### Find and replace in a chat

`Ctrl`+`F` (or the search button in the chat's header) searches every message, including ones scrolled far out of view, with `Enter` / `Shift`+`Enter` to step and a Match case toggle.

- **What it reads:** every part of a message: thinking, hidden text, and the words on choice buttons, forms, rolls, reveals and documents. Matches elsewhere in the chat (Game Mode's DM stats, the player character, the party, the chat's own lorebook, memory, the Author's Note) are counted beside it.
- **Replacing:** the **Replace** toggle adds a Replace with box. **Replace** changes the highlighted match and moves to the next, and **Replace all** changes every match in the whole chat at once, every swipe of every message included, and says where they were.
- **Undo** on the bar puts the whole replace back until you replace again or close the bar. Replace is off while a reply is being written.

**Renaming a character's stats.** A stat named after what you replace is renamed too: replacing "Odette" with "Maisey" turns `odette_hp` into `maisey_hp`, along with every `[[stat:]]` and `{{getvar::}}` that names it.

- Left alone, and said so: a stat whose new name is taken, or that the game's character sheet uses.
- Never changed: directive and tag names, option words, generator and picture names, macros, and the card itself.

#### Right-click

Highlight part of any message and right-click for **✨ Regenerate this section** — the model rewrites just that span in place, with the rest of the reply as context, **Copy selection** (the text as shown), **Copy with formatting** (the markdown behind it, marks included; `Ctrl`+`Shift`+`C`) and **Pin selection to memory**. Right-clicking in the message box gives you spelling suggestions, cut/copy/paste, and the formatting list, including **Add to dictionary** for a word the checker flags that you spell that way on purpose. `Shift`+right-click *in a text box* gets the system menu instead. Right-click any picture, in a chat, on a card or in the image generator, for **Save image** (to your Downloads folder) and **Copy image**.

#### Making an NPC into a card

**Graduate an NPC into a full card:** the Memory window's **Create character** tab. Say who to extract, pick the message range they appear in (the endpoints are previewed so you know you grabbed the right scene), and a new **Forge** session opens seeded with that excerpt — the co-writer builds them from how they actually behaved, and you refine from there.

## Multiple chats at once

You can keep up to **five** chats open simultaneously — same or different characters. A reply keeps streaming in the background while you're in another chat, so you can bounce between them.

- Open another chat from the library or a card; it opens as its own session.
- The **stacked chip** (right end of the reply-tools row, or floating bottom-right when you're not in a chat) shows a count and opens a list of the other open chats — each with its character's avatar and a pulsing dot while it's generating. Click to jump; × to close.
- Prefer tabs? Settings → Sizing & Layout → Header buttons → **Open chats** set to **Tabs** puts every open chat and Forge session on the title bar as a tab, in the order you opened them, with the one you're in highlighted, the same pulsing and red unread dots, and an × (or a middle click) to close. Closing the tab you're in moves to the one beside it. Tabs that don't fit fold into a **+N** button that lists the rest, and the stacked chip is hidden. The title bar's empty space still moves the window. On a phone, the phone remote and a very narrow window it's always the stacked chip.
- At five open, opening another closes the least-recently-used *idle* one. If all five are generating, nothing is closed — you're told to close one yourself.
- **A chat in its own window** (on a computer): the window button in the chat's header, **Open in new window** when you right-click a title-bar tab or a row of the open-chats list, the window button on a chat in **All chats** or a card's **Chat** menu, or Shift+click on a chat there. Its tab here closes and the chat goes on in its window, replies, sound and all. The title-bar tabs and the open-chats list still show it, with a small window icon and its reply and unread dots; clicking it brings its window forward. **Dock** (top of that window) puts it back as a tab here; closing the window just closes the chat. Neither works while a reply is being written: finish or stop it first, and closing the window mid-reply asks first. Another chat picked in that window opens here. A chat hosting a multiplayer game stays in this window. Chat windows don't count toward the five, remember their size and place, and reopen after you unlock.

> **Tip:** Send in chat A, switch to chat B and read/reply, then jump back — A's response will be waiting.

## Personas (who you are)

A **persona** is your side of the roleplay — and it is a **card**, like any character: give it art, tags, a folder, export it, share it. What makes a card a persona is one setting: the **Card type** dropdown in the editor header, set to **User Persona**. Pick one from the dropdown in the chat topbar, or choose **+ New temporary persona** to make one that lives only in this chat. The list opens on your folders, so personas you've filed are one click away; with more than a few, it has a search box and the one you're using is at the top. The **Personas** row in the **Characters** sidebar is the library filtered to your persona cards.

**Your default persona** is the one every new chat starts with, unless the character has its own bound persona. Set it from a persona card's right-click menu or its editor's **Tools** menu (**Set as default persona**), the star beside a persona in the chat's persona dropdown, or Settings → Personas. The default wears a *default* badge in the library.

**A persona can carry lorebooks.** Its own lorebook, and any shared lorebooks attached in its editor's Lorebook section, work in every chat where you play as it, like a character's: an entry is sent when its keywords come up. In a group chat every character can read them, since you're in every scene.

A **game persona** is a persona with a character sheet for Game Mode — abilities, gear, level. Tick **Game character sheet** in the editor's Game features section (the type stays User Persona) and the **Character sheet** appears under it; the card then shows up in the Game Mode character builder's "Load a saved game persona" list, and characters you build there are saved as these cards.

Two names, two jobs: the **name** is what the model receives as `{{user}}` and what labels your lines in the transcript; the optional **display name** is only for the app's own dropdowns and message headers. Set just the name if you want them the same.

**Pronouns**, at the top of a persona card's Character section, fill in cards written for anyone: ones that say `{{sub}}`, `{{obj}}`, `{{poss}}`, `{{poss_p}}` and `{{ref}}` instead of he or she, as many JanitorAI cards do. Pick a set, or change any of the five words to use your own. The verbs follow, so they/them reads "they were", not "they was". They are also told to the model with your persona. Until you choose, these cards say they/them.

Your persona's **appearance** and **personality** go to the model every turn — the character needs to know who it's talking to. **Dialogue examples** don't: they're sent only when something is writing *as you* (`/impersonate`, the Story Director). Example lines are the strongest style cue a prompt carries, so including yours in every reply nudged characters toward your phrasing and encouraged them to write your side of the scene.

The **link** button beside the dropdown pins the current persona as the default for new chats with this character (click again to unbind). A *temporary* persona can't be pinned that way — use the pencil beside it to edit it, or **Save to my personas** to promote it to a real one first.

## Direct Chat (no character)

**Direct Chat** (a tab of **Tools** in the title bar) talks to the model with **no character, no persona, no system prompt, no lorebook and no macros** — only the messages you see are sent. Use it to test a new provider or model, compare models on the same question, or ask something that isn't roleplay at all.

- It keeps **several conversations**, saved between sessions. The dropdown at the top switches between them (labeled from their opening line) and **+ New chat** starts another.
- **Clear** empties the current conversation; **Delete** removes it (available once you have more than one).
- It has its **own provider and model picker**, separate from the one your character chats use — so you can point it at a model you're evaluating without disturbing anything. On a phone the model, Clear and Delete are in the **⋯** menu beside the dropdown.
- Messages have **Copy** and **Speak aloud**, and dictation works here too.
- **Attachments** (paperclip): **images** go to the model as real vision input (downscaled automatically). A text-only model gets the turn again without them, or, with a **vision model** set in Settings → Images, a description of each. **Documents** — pdf, docx, odt, epub — are converted to text on your machine and attached under the file's name, and plain text files (md, txt, json, csv, code…) attach directly. The model re-reads attachments on every turn, so you can keep asking about them.

> **Tip:** If a character chat behaves oddly, ask the same question in Direct Chat: a clean answer here means the problem is in the card, lore, or settings — not the model.

## AI chat titles & suggestions

Small AI helpers that reduce busywork, all using your active provider:

- **Chat titles:** the ✨ button beside the chat name names it from its opening exchange; new chats can be auto-titled after N messages. Both only appear/run when AI chat titles are enabled — toggle it in Settings → Chat Display.
- **Rename by hand:** click the chat name. Enter saves, `Esc` cancels.
- **Pin the name:** the pin beside ✨ locks it so AI naming can't change it — useful for a chat you've named deliberately and keep auto-titling.
- **Former names:** the history icon lists the last 20 names this chat has had, with how long ago each was replaced. Click one to rename back to it.
- **Suggested replies:** **Ideas**, in Impersonate's window, offers a few things you could do next and writes the one you pick in your voice. It can have a button of its own above the message box: see *Reply tools* in Settings → Chat Display.
- **Scene & group director:** covered in Scene tracker and Group chats.
