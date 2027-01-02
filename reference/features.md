# Everything in the Rin Chat desktop app

Source: https://rin.chat/features/

A list of what the shipped Rin Chat app does, for AI models answering questions about it. If a feature is not here or in the guide (https://rin.chat/updates/guide.md), do not claim the app has it.

Everything below is in the free app, and none of it is in your way: a new library starts in Simple view and shows the rest when you ask. Rin Chat covers the whole loop: the character card and the library around it, the chat and its cast, interactive replies, pictures and voice, Game Mode when a card asks for it, the prompt that reaches the model, and the encrypted store underneath.

## Character cards

Bring in the cards you already have, edit every field, and keep a large library in order.

- **Import existing cards.** Rin Chat reads the V1, V2 and V3 character card formats, including cards embedded in a PNG image, as well as Backyard AI archives (.byaf), Agnai characters, Pygmalion and TavernAI JSON, text-generation-webui YAML characters and older RisuAI cards with their pictures. Import one, or a whole folder at once.
- **See an import before it happens.** Importing many files at once lists them first: what each one will become, a new card, one you already have, a match for one of yours, or why it will not import. Import brings them in, Cancel leaves your library exactly as it was.
- **Import from a link.** Paste a character's page link from Chub, RisuRealm, Pygmalion, Perchance or aicharactercards.com and the card arrives with its art. It remembers where it came from, on your computer only.
- **Browse aicharactercards.com.** With your aicharactercards.com account linked, the Library has a Browse AICC tab: search the site's cards, filter by tag, sort by newest, rating, trending or most downloaded, and open a card's page right in the app. Its Card fields tab shows the card's own text before you add it: description, personality, greetings and lorebook entries. Add to library brings it in like any card you import, and a card you already have says when the site has a newer version. Cards you have uploaded to the site carry its badge on their Library tile, which opens the listing. Hide the tags you never want to see, and cards carrying them stay out of every search.
- **Bundles up to 250 MB.** Export a card with its pictures, sounds and the shared lorebooks it uses as one bundle file of up to 250 MB. GIFs are converted to animated WebP with every frame kept, so cards and bundles take a fraction of the room. Past 25 MB, the most aicharactercards.com takes, the app tells you the bundle cannot be posted there.
- **A card format that does not trap you.** Rin Chat has its own card format for the things older ones cannot express — but it never becomes a one-way door. Export back out as a standard character card any time, as JSON or as an embedded PNG, and other apps read it.
- **Forward and backward compatible.** Fields a future version adds ride along untouched instead of being stripped, so a card made in a newer build still opens here. Exports carry a classic-format mirror and write both PNG character chunks, so older apps still read them.
- **Nothing is lost on the way in.** An imported card keeps a verbatim copy of the original, so exporting it back to its own format returns everything that came in — including the parts Rin Chat has no field for.
- **Quick start.** Describe a character, or add a picture of them, check the short plan it writes, and you have a saved card and a new chat. The card's art can be that picture, a different one or newly drawn by your image provider. Advanced gives the look and the scenario boxes of their own, used as you wrote them. It works on phones too.
- **Structured editor.** Each part of a card gets its own field: description, appearance, personality, behavior rules, speech style, background, setting, greetings and example dialogue. Older cards migrate to that shape when they load.
- **Library.** Folders, tags, favorites, and sorting by recently updated, recently chatted, newest or name. Search covers the text inside a card, and inside a character it also searches the messages of every chat with them. Rename any chat or give it a short note for yourself from All chats; the note is never sent to the model. Chats with characters in a hidden folder stay out of All chats unless you choose to show them.
- **Tag manager.** Rename, merge, color and delete tags across the whole library, normalize their capitalization, and review suggested merges for near-duplicate spellings: case, spaces, hyphens and # are ignored, so #sliceoflife and Slice of Life are offered together. Find & replace changes text in every tag name at once, such as stripping # from all of them, and a result that matches a tag you already have merges into it.
- **Choose which tags come in.** When imported cards carry tags your library doesn't have, the import lists them with how many cards carry each. Keep all, only the tags you already have, none, or tick the ones you want, and have it remember the choice.
- **Export many cards at once.** Select cards and export each as its own file, as a Rin Chat or SillyTavern PNG or JSON, into one folder. Nothing there is overwritten; a name already taken gets a number.
- **Find cards with matching art.** Group cards whose picture is the same image, whatever their names, even when one copy was resized or saved in another format. Other library tools find duplicate cards and the cards that share a lorebook, and the library can filter to cards that carry embedded art or generators.
- **Find by writing style.** List cards by how their greetings and example dialogue are written: actions in asterisks or plain text, speech with or without quotes. A model copies that style, so this finds the cards that pull replies away from the formatting your system prompt asks for. Each one shows a line of its own text, and you can tag them all at once.
- **Covers for cards without art.** A character, lorebook or generator with no picture shows a holo card with its name, type and creator, in the style aicharactercards.com uses. Give a generator a cover of your own and it travels in its exports and posts.
- **Post to aicharactercards.com.** Themes, document styles and generators have Post to aicharactercards.com beside Export. The app sends the file and opens the site's submit form with it attached.
- **Version history.** The editor keeps snapshots of a card as you leave it. Open the history and restore an earlier version.
- **Checks while you write.** A live token estimate sits next to each long field, with advisory notes such as a missing first message, an oversized description or a lorebook entry with no keys.

## Chat

A writing surface built for iteration, not a single take.

- **Several chats at once.** Open as many conversations as you like and switch between them, from one button in the title bar or, on a computer, as tabs along it. A chat you leave stays exactly where it was and keeps running in the background, so a long reply finishes while you are somewhere else, and that chat is marked with a red dot until you open it.
- **Chats in their own windows.** On a computer, a chat, a Forge session or a card's editor can move to a window of its own, so you can keep two chats side by side or put the editor on a second screen. What you change in one window shows in the others without a reload, Dock puts it back as a tab, and the windows you had open come back where you left them the next time you unlock.
- **Told when a reply is done.** For a slow model: switch to something else and Rin Chat plays a sound when a reply finishes in a chat or the Forge. On a computer it can also flash the taskbar button and put a red dot on the app's icon until you come back. Off until you turn it on. On Android, leave the app and the reply carries on, for about 3 minutes on Android 14 and newer and up to 10 on older phones, and a notification tells you when it is ready.
- **Streaming replies.** Text arrives token by token, so you can read a reply as it is written. Or turn that off: the character's typing dots show, and the whole reply appears when it is done.
- **Swipes and regenerate.** Ask for another reply, or steer the retry with one-click dials for length, pace, tone and repetition. You can also write your own direction for the retry.
- **Edit, delete and branch.** Change any message in place, remove it, or branch the chat from a message to explore a different direction while the original stays intact.
- **Continue and impersonate.** Extend the last reply with more text, or have the model draft your own next line into the input box, where you read and edit it before it sends.
- **Response length and prefill.** Cap the next reply at short, medium or long without touching your sampler settings, and start a reply with exact text you supply.
- **Ideas for what to do next.** An optional Ideas button above the message box offers three things you could do next. Pick one and it is written out in your voice.
- **Quick replies.** One-tap buttons above the composer send a message you saved, or drop it into the input for you to edit first. They support macros.
- **Export and import.** Move a chat out as Markdown, plain text or JSONL, and bring it back in.
- **Characters who message you first.** Let a character reach out on their own after you have been quiet, with a desktop notification. Off by default and set per character, with a daily cap, quiet hours and a limit on unanswered messages.
- **Reminders.** A character can remind you of things at a set time, once or repeating. Add them in the card editor, or just ask in chat ("remind me in 20 minutes to check the oven"), and you get a notification, then the character's own message about it. Reminders missed while the app was closed arrive when you unlock it.
- **Calendar subscriptions.** Paste a calendar's secret iCal address from Google Calendar or Outlook into a character's Reminders, and its events become reminders a set number of minutes ahead, repeating events included. The address is stored encrypted.
- **Course correction.** One click reads the last eight replies, names the phrases and stock habits they keep repeating, and writes short directions that pull the story back on track, a dropped thread included. It sits beside your Author's Note without changing it, and can run by itself every few replies.
- **Rerolls that come out different.** Regenerate and new swipes ask the model for a genuinely different take and show it how the earlier versions opened, so six rerolls no longer start the same way.

## Casts and personas

Decide who is in the scene, including you.

- **Group chats.** Put several characters in one chat. Turns rotate, and the chat resumes from the last speaker when you reopen it.
- **Per-member settings.** Each member of a group can use its own provider, model and prompt preset.
- **Members only know what they saw.** A character added partway through is sent only the messages from while it was in the group, so it cannot repeat secrets told before it arrived. The chat's long-term memory follows the same rule and leaves out what that member missed. Send a member the whole chat when it was meant to be there all along.
- **Hidden characters and private text.** Choose who knows a member is there: everyone, or only you and the members you pick. The others are not sent what it says or told it exists, for an imaginary friend or a voice in your head. Put text in [private]...[/private] and only the character who answers next reads it, or name one with [private: Name]. Characters can answer you privately the same way.
- **The model picks the speaker.** Ask who should speak next. The model reads who was addressed and what fits, and a plain rotation takes over when that is unclear.
- **Auto mode.** Let the members answer each other for a set number of turns while you read.
- **Personas.** A persona holds your display name, the name the model sees, your pronouns, your appearance, your personality and example lines of your dialogue. Cards written with JanitorAI's pronoun macros use your pronouns, and the verbs around them follow. A persona card's own lorebook, and the shared lorebooks attached to it, work in every chat you play as that persona.
- **Switch persona from the chat.** The persona menu in a chat shows each persona's picture, keeps your library folders, and has a search box once you have more than a few.
- **Temporary personas.** Write a persona that belongs to one chat only, then promote it to your saved list if you want to keep it.

## World building

Background detail that reaches the model when it is relevant, and not before.

- **Lorebook editor.** Full control of a card's entries: keys and regex keys, secondary keys and their logic, always-on entries, insertion position and order, depth and role, and a probability.
- **Standalone worldbooks.** Keep a worldbook outside any single card, in its own editor. Turn one on for everything or attach it to a single chat. SillyTavern World Info JSON imports and exports, and NovelAI lorebooks, Agnai memory books and RisuAI lorebook exports import too.
- **Lorebook tester.** Paste sample text and see which entries would activate, and why each one matched, missed or was filtered out.
- **Macros.** Insert dynamic values into a card, a lorebook entry or a prompt: variables, comparisons, conditionals, dice rolls, random picks, date and time. A settings panel resolves any macro against a sample scope so you can test it first.
- **Generators.** Reusable weighted randomizers for NPC details, dice and outcome tables. Call one inline and the result freezes into the message, give it a chance to fire on its own each turn, or let the model call it.

## Game Mode

Light game mechanics inside an ordinary chat, for cards that ask for them. The model plays game master and the app is the referee — it rolls the dice and keeps the numbers honest.

- **The app referees, not the model.** The model asks for a roll or a stat change; the app performs it. Dice are actually rolled and results are actually applied, so an outcome cannot be quietly narrated in the model's favor.
- **Choices and rolls as buttons.** Offered actions become buttons under the reply. A roll shows the dice, the difficulty and what is at stake before you commit to it. A card can turn dice rolls or choice buttons off and keep its stats, inventory and character sheet.
- **A character sheet that keeps itself.** Abilities, level, XP, health, inventory and money update as you play, with ability scores folded into the rolls that use them.
- **Your stats on screen.** A strip at the top of the chat shows your health, level, experience, money, location and the card's meters and clocks, with a bar where a stat has a maximum. You choose which stats show and their icons, tap one for its details and recent changes, and a Changes box under each message shows what that turn moved.
- **Sliders and choices that move your stats.** A slider, choice or form in a reply can change a stat on your sheet directly, and a card can give each of its own stats a starting value.
- **Costs that are real.** A choice can carry a price. Taking it spends the coin or the health there and then, and the receipt is on the record rather than left to the model to remember.
- **Rewind puts it back.** Edit or delete your way back up the conversation and every stat change along the way is reversed with it. The sheet always matches the story you actually kept.
- **The world keeps its own numbers.** Named characters, factions, clocks and quiet countdowns are tracked separately from your own sheet, and the game master's side can stay hidden until you choose to see it.
- **A hidden plan for the adventure.** The game master steers by a campaign plan written for your character: the people, the pressure, the scenes and where it could end. It reads the card's own lorebook and the ones attached to the chat, so one Game Master card can run any world you attach. It stays hidden behind spoilers. A card can bring its own way of planning, wait until your character has been made in the chat, or go without, and you can have the plan rewritten from the story so far, or put the old one back.
- **A roster of the people you meet.** The game master writes down anyone worth meeting again: how they look, what they want, how they talk and what has happened between you. It marks who is with you, who has left and who has died, so a smuggler comes back with the same grudge and a dead guard stays dead. With spoilers on you can read and edit it.
- **Companions at the table.** Add other characters to a Game Master card's chat and they play beside you: they say what they try and the game master settles it, answering last so its rolls and choices sit on the newest reply. Give companions character sheets and the game master rolls against them; a card that carries its own sheet uses it.
- **Bookkeeping that catches slips.** After each reply the app checks it against the sheet and the roster and tells the game master when a dead character speaks or money is spent that you did not have. Turn on sheet sync and one short extra call also records what a reply narrated but never wrote down.
- **Per card, not a mode you switch on.** A card declares that it wants Game Mode. Every other chat is untouched, with no extra buttons and nothing added to the prompt.
- **A world that keeps time.** A world sim card runs an in-story clock, on real calendar dates if it likes, with places that keep their own hours on each day of the week, characters who keep schedules, events, gifts, a map and a calendar. Each morning brings the day's weather for the card's climate and season, shown above the chat and told to the AI, and each greeting can open at its own time and place.
- **Text the characters between scenes.** On a card with texting, you can message a character while the story is somewhere else. They know the scenes they were part of, your earlier texts and what the lorebooks say about them, and what happened while they were away only if you tell them.

More: https://rin.chat/game-mode/

## Multiplayer

Play a chat together: friends join from their own copy of Rin Chat and take turns, a Game Mode table or two people sharing one story.

- **Invite, and play in rounds.** Host any chat and send each friend an invite, or a short code and link when you have a Rin Chat account. Each player writes a line or passes on their turn, and the character answers once the round is done, with your provider and keys. Players need no provider of their own. On Android, from version 1.2.5, an invite link opens the app with the code filled in.
- **Over the internet, nothing to set up.** Through rin.chat, friends anywhere can join with no router changes, and nobody at the table learns anyone else's internet address. The relay passes the game along encrypted end to end, so it can't read the chat. You can also host directly or on your own network.
- **Game Mode for every player.** Players roll on their own screen against their own character sheet, and see the shared stats, the map, the calendar and the fight's turn order. The campaign plan, hidden countdowns and the game master's notes stay on the host's computer.
- **You decide what players get.** Per game: whether players keep a copy of the chat, can read the character cards, may draft with your provider, see a reasoning model's thinking, or text the characters. Your own notes, folders and tags are never shared.
- **A Party Chat and player roles.** Everyone at the table can talk outside the story in a Party Chat the AI never reads. A card can name parts for its players, and the story is told who plays what.
- **See who is typing.** A line in the multiplayer bar says who is writing their turn, and the Party Chat does the same for its own box, so you know who is about to post.
- **Turn sounds and notifications.** A soft sound when someone else takes their turn, a stronger one when it is yours, and a notification if you have stepped away.

More: https://rin.chat/multiplayer/

## Interactive replies

A reply can be more than text. Cards can put real buttons, forms and styled documents into the chat, and any card can use them.

- **Document styles.** A letter, a newspaper, a terminal, a text thread or a neon sign, drawn as the real thing right in the reply. Thirty styles are built in, each previewable in light, dark and phone width, and you can make your own. Animated styles play in the newest message, or in every message on screen if you turn that on.
- **Characters with their own chat style.** A card can carry CSS that restyles its chat window: bubbles, names, avatars, choices, dice rolls, the Game Mode HUD and every color. The look can change with the story, a single reply can wear a look of its own, and the card's own pictures and fonts can dress it. Write one in the card editor with a live preview, start from one of eight starters, or ask the Forge. It stays inside the chat window, never loads anything from the web, and you can turn it off for one card or all of them.
- **Choices as buttons.** Offered actions become buttons under the reply. They can be locked behind conditions, set variables, run on a timer, carry a tone (danger, good, warn or quiet) or disappear once they are done. Number keys 1 to 9 pick them.
- **Forms, sliders and reveals.** Cards can ask for a line of text, offer several picks at once, put up a slider, collect a short form, fold a note away until you click it open, or show status bars. Move a slider and type your own message instead, and its number goes along.
- **Several answers, one turn.** A card can group a slider, a question, choices and, in Game Mode, dice rolls. You do each one in any order, then press a single Send, which waits until everything required is done.
- **Menus, action bar and status panel.** A card can carry a shop or a talk-to list the AI opens when the scene calls for it, a row of its own buttons above the message box, and a live status panel.
- **A library for styles.** Document styles have their own tab in the Library, with folders, starter styles, import and export, and a link from any card to the styles it uses.

## Extensions

Small add-ons that give a chat new abilities, each in a sealed sandbox and on only where you turn it on.

- **Reviewed before they are listed.** Settings, Extensions has Browse AICC, where every listed extension was reviewed before it appears. Installing one runs nothing: you turn it on for one chat or for every chat with a character, after seeing what it asks for in plain sentences.
- **What an extension can do.** Add slash commands, put a line into what the model sees, react to replies, open a panel at the right of the chat, show stats on screen, add notes with buttons and live countdowns under messages, post messages, ask a model you picked for it, and restyle or theme the chat, each behind a permission you approve.
- **Sealed off from the rest.** An extension has no access to your files, other chats, your library, your settings or your API keys. It sees only the chat it is on in, and only while that chat is open. Extensions run in the desktop app; turns sent from the phone run none.
- **The network is your call.** Network access starts blocked. Let an extension ask and it can reach only the sites it names, and you see each request exactly as it would be sent before you allow it. Your own computer and home network stay off limits, except for a program you add yourself.
- **Works with programs you run.** Add a program on your computer or network under Local services, such as OBS, Home Assistant or VTube Studio, and an extension made for it can talk to it, with a connection that stays open while the chat is.
- **Changes are always labeled.** Anything an extension changes or adds in a chat carries its name, and a chip at the top of the chat lists every changed message with its original, above anything a card can draw.
- **Withdrawn means off.** If AICC withdraws an extension after review, it stops at once with a notice saying why. Extensions from outside AICC install only after you turn on Trust extensions from any source, and are marked Unreviewed.

More: https://rin.chat/developers/extensions/

## Story Maker

Turn an idea, one of your chats or a world of your own characters into a written story, a page at a time, and play it if you like: you choose what happens after every page.

- **From a plot, a chat or a world.** Write a plot, pick a chat to be retold as prose, or build a world: characters from your library, the lorebooks that go with them, and a line about where it starts.
- **A plan you can edit first.** The model drafts the cast, the setting and an outline. Change any of it, reorder the beats or ask for a new plan before a word of the story is written.
- **Choose what happens next.** In an interactive story each page ends with three things your character could do. Pick one or write your own, and the next page follows from it. A director note steers the next page without appearing in the story, and you can go back a page and choose again.
- **An outline that follows you.** Have the parts you have not reached planned again after each choice. When the outline runs out the story keeps going, until you ask for a last page.
- **A picture for each page.** With an image provider set up, each page can have a picture beside it, drawn while you read. Every version is kept.
- **Your pages, your pace.** Choose the point of view, tense, rating, page length and model. Edit a page, rewrite it with directions and keep every version, let the app write several pages on its own, and export the story as Markdown.

## Pictures

Draw the story as you play it, on a hosted image service or your own graphics card. Every picture is kept, and any of them can become the card's art.

- **Hosted, or on your own GPU.** Use NanoGPT, OpenAI, Grok, OpenRouter image models or any OpenAI-style image API, or your own Automatic1111, Forge, SwarmUI or ComfyUI server at no cost per picture. ComfyUI runs your own workflow.
- **Pictures in the chat.** Press Image to picture the character, their face, your persona, the last message, the whole story or the background. Your text model writes the prompt and you can edit it first. Rerolls sit side by side like swipes. Ask for several at once: they wait their turn and draw one at a time while you keep chatting. Any picture can become the card art for just that chat.
- **Characters who send pictures.** Turn it on and a reply can arrive with a fresh picture under it, at most one per reply, with a wait between pictures that you set.
- **The same face every time.** A card carries its own image prompt prefix, the stable look of the character, so every picture of them matches. Add a default style and your persona's look on top.
- **Image Studio.** A full workspace for pictures: presets, wildcards, image to image, a generation queue, sweeps, side-by-side comparison with a slider, and free 2x or 4x upscaling on your PC.
- **Expression sprites.** Make a whole set of expressions for a character from one picture of them, for the chat to show as the mood changes.
- **Pictures you attach, sent once.** A model that can see gets your picture for its first reply. After that it gets a detailed description, written once and saved, so the picture is not paid for again on every turn. A setting sends the picture every time instead, and a model on your own computer always gets the picture.
- **Pictures for text-only models.** Pick a vision model, a small local one is enough, and a model that can't see images gets a description of each picture you attach instead of losing it. Each picture is described once and the description kept.

## Voice

Characters can read their replies aloud in a voice of their own, and you can talk instead of type.

- **Read aloud.** A speaker button on every message, or auto-read for a whole chat. Your persona can have a voice too.
- **Voices that come with the app.** System voices, plus bundled Piper (about 123 voices in many languages), Kokoro and Pocket TTS, all running on your own computer.
- **A voice for each character.** Give a character a clip of about ten seconds in its card and it speaks in that voice, with Pocket TTS or with Chatterbox on an NVIDIA graphics card.
- **Cloud voices.** Or use an OpenAI-compatible voice API, a local voice server, NanoGPT or Mordiem.
- **Dictation that stays on your PC.** Press the mic beside Send and speak. Whisper runs offline, so your voice never leaves the computer. The Windows recognizer and online services are there too.

## Prompting and memory

The controls that decide what the model receives, and what it still knows fifty messages later.

- **System prompt presets.** Save system prompts and switch between them, along with the context template that assembles the character block.
- **Author's Note.** Hold a standing instruction near the end of the prompt, where the model weighs it most. Set a default, override it per chat, and choose its depth and role.
- **Context budgeting.** History is trimmed to the token budget you set. The system block and the newest message are always kept.
- **Summary and memory.** Condense earlier turns into a running summary, on demand or automatically, or let the memory tree keep a layered overview of a long story, summaries of summaries, as it grows, and send as much of it as your context has room for. Recall past messages brings back earlier scenes by meaning, not keywords, using an embedding engine that runs on your own computer. Pin any message, or just the part of it you select, so its content is injected on every turn. Story so far and Add to lorebook save to the character's lorebook or to the chat's own, so one story's events stay in that chat.
- **Scene tracker.** A tracked note of the current scene — place, time, who is present, the mood — injected as its own block so those details stay consistent.
- **Web search.** Before a reply, a small model can decide whether a web search would help, and the results go into that one reply's prompt without being saved into the chat. Search with your own NanoGPT, Serper or Brave key or your own SearXNG server, check a character's canon on Wikipedia or their Fandom wiki, and links you paste into a message are read. A reply that searched lists its sources.
- **Regex scripts.** Ordered find-and-replace passes over message text. Choose whether each one affects the prompt, the display or both, and try it on sample text first.

## Models and providers

Bring your own endpoint, and control how it decodes.

- **Set up an AI, step by step.** New to this? Setup compares a cloud service with a model on your own PC, honestly and for your PC, and walks you through either one. It finds LM Studio, Ollama and KoboldCpp already on your PC so you never download what you have, or downloads a model that fits your graphics card and runs it for you, then tests the connection.
- **Tune the KoboldCpp it runs.** When Rin Chat runs KoboldCpp for you, add more of KoboldCpp's own speed and memory options, such as a smaller KV cache so a longer context fits.
- **Any OpenAI-compatible provider.** Add as many providers as you need, each with its own endpoint, key and model. The key stays on your device.
- **Custom API: any JSON API.** For an API that isn't OpenAI-compatible, describe it yourself: the path, a JSON request template with placeholders such as {{model}} and {{messages}}, where the key goes, and where the reply is in the response, streamed or not. Test shows the exact request and what came back.
- **Request fields and custom headers.** Send a field under another name, leave one out, or add a gateway's own headers, for an endpoint that wants something different. The key stays in its own field.
- **Model picker.** Type a model id directly, or search the list the provider reports and pick from it.
- **Sampler settings.** Temperature, top-p, top-k, min-p, penalties, seed, stop sequences and a response token cap, plus advanced samplers including DRY, XTC, mirostat, typical-p and CFG.
- **Reasoning controls.** For models with a reasoning step: the effort level, the request format the provider expects, and whether the reasoning is shown. The reasoning is never sent back to the model.
- **Fallback and retry.** If the main model is overloaded before anything streams, Rin Chat retries once on a fallback model you named, and offers a model picker on the error itself.

## AI helpers

Optional assists that run on the provider you already selected.

- **Suggested replies.** Get candidate replies for yourself when you do not know what to write next.
- **Rewrite a section.** Highlight part of any message, add an instruction, and have only that part rewritten with the rest of the chat as context.
- **Chat titles.** Name a chat from its opening exchange, on request or automatically.
- **Story director.** Give it a storyline. A planner turns it into an outline you edit, regenerate or reject, then a second pass writes the direction for each beat. Run it beat by beat with a review step, or let it play with a pause for reading. In a single chat it can steer only the character and leave your turns to you.
- **Card tools.** Summarize a card into a private note, rewrite a single field from an instruction, and restructure a flat imported card into the structured fields.
- **Editable prompts.** The quick prompts behind the AI edit buttons and the director's own planner prompts are yours to change.

## The Forge

Guided character creation for when you have an idea but not a card. Talk it through with a co-writer, then turn the conversation into a finished card.

- **Brainstorm, then generate.** Describe what you want and go back and forth until the character is right. When you are happy, Rin Chat reads the whole conversation and writes the card from it.
- **Co-writers with their own voice.** Pick the collaborator you want to work with, or write your own. A co-writer changes how the conversation feels without changing what a finished card has to contain. The Forge can write one with you too, or improve one that asks too many questions, and you can try it on a new character straight away.
- **Edit by asking.** Ask for a shorter description or a different speech style and the change is applied to the card itself, field by field, rather than buried in a wall of regenerated text. Simple requests such as swapping two greetings or renaming the character are done by the app, with no call to a model.
- **Test drive before you save.** Chat with the character as the card stands, unsaved changes included. When a reply is off, press Not like them and say why, and the co-writer proposes a change to the field behind it. Try again answers the same line with the changed card. Nothing said there is saved.
- **Lock what is already right.** A padlock beside a field or greeting keeps the co-writer from changing it, rebuilds included, and the app enforces it whatever the model does. You can still type in it yourself.
- **Three takes, at the length you want.** Ask for three takes on a field and compare three separate versions side by side. Any rewrite can be set to short, medium, long, very long or your own number of words.
- **Find contradictions.** One read of the whole card lists passages that cannot both be true, like an orphan whose mother calls, with both quotes, the reason and a Fix button.
- **Trim to a token target.** See what a card sends with every reply, field by field, and pick a target. The longest fields are cut first, never by more than half, as changes you review.
- **Character sheets for Game Mode.** Turn it on for a session and the co-writer can set the starting sheet when you ask: abilities, class, level, health, inventory and money, for a game persona or a character that carries a sheet.
- **Clean up a card.** Ask the co-writer to merge redundant lorebook entries or drop a duplicate greeting. The kept entry and each removal arrive as separate rows, nothing is removed until you accept it, and undo puts an entry back exactly as it was.
- **Fits small local models.** A compact co-writer uses a short set of rules, so a model with a small context window has room left for the card and the conversation. It turns on by itself at about 16,000 tokens of context or less, and you can switch off the parts of its instructions you don't need. A context bar shows how full the window is and what fills it.
- **See every call.** Exchanges lists what the Forge sent to the model in a session and exactly what came back, call by call.
- **Look it up on the web.** Turn on web search for a session and the co-writer can look up a character with no wiki page to attach. Each reply that used it lists its sources.
- **It lands in your library.** The result is an ordinary card. Open it in the editor, chat with it, or export it like any other — nothing about it is locked to the Forge.
- **Sessions are kept.** Forge conversations are saved, so you can leave a character half-built and come back to it later.
- **Grade before you publish.** Grade a card by the rules aicharactercards.com uses: what must be fixed, what is worth improving and what works, with a score out of 100 and a letter from S to F. Free checks run after every change, and each problem has a Fix button that shows the change before it lands.
- **Design document styles.** Describe a style and the Forge designs it, then checks it at phone and desktop width and offers a fix if it overflows.

More: https://rin.chat/card-forge/

## Remote access

Turn the app into a small server and carry the chat to your phone or another computer — on your own network at home, or through your own VPN when you are not, without your library ever leaving the desktop.

- **Your phone as a second screen.** Open a browser on your phone and you are in the chat that is open on your desktop. Read it, reply to it, and use the same actions, with no app to install on the phone. Settings on the phone can switch the active LLM or image provider too.
- **Your whole library on the phone.** Sort characters into folders, import cards and bundles, export a chat or import one, and search characters, chats and settings at once. Manage library opens the computer's full Characters screen, with bulk actions and the tag manager.
- **Nothing leaves the machine.** The phone is only a window. Your cards, chats and keys stay in the encrypted store on the desktop, and the phone never touches storage or talks to an AI provider itself.
- **Your network, or your VPN.** The server listens on the machine it runs on, so anything that can reach that machine can reach it: your home network, or a private network of your own like Tailscale or WireGuard when you are away from it. There is no service of ours in the middle, and it runs over HTTPS with a certificate the app generates for itself.
- **PIN protected.** Connecting needs a PIN that you set. It is stored hashed rather than in plain text, and repeated wrong attempts are slowed down, so it cannot be guessed at speed by anything that reaches the port.
- **Off unless you turn it on.** Remote access is disabled by default, serves nothing at all while the app is locked, and can be switched off again at any time.
- **Post to aicharactercards.com from your phone.** Upload a card, update your listing, or post a bundle, theme, document style or generator from the phone. The desktop sends it with the account linked there, so the phone never needs your aicharactercards.com sign-in.

## Sync

Keep one library on your computers and your Android phone. Each device holds its own full, encrypted copy, and sync carries the changes between them.

- **Your library on every device.** Characters with their folders and tags, chats, Forge sessions, stories, lorebooks, personas, presets and pictures stay matched.
- **Direct, or through a folder of yours.** Devices signed in to a free Rin Chat account find each other and connect directly while both are open. A folder that an app such as Syncthing keeps matched carries changes when they are not open together. From version 1.2.5, Android also syncs about every half hour while Rin Chat is closed.
- **Sealed before it leaves.** Everything sync sends is encrypted on your device and opened only by your other devices. A new device joins only after you approve it and both show the same code.
- **Each device keeps its own setup.** Providers and API keys, text size, the theme in use and remote access stay on the device, so your phone and your computer can look and work differently.
- **Nothing lost when both change.** Two devices that add to the same chat apart from each other leave you both versions. For anything else, one is kept and the other waits for you to compare and choose.

## Discord bot

Put a character in your own Discord server, run from your PC with your own provider.

- **Your character, in your server.** Pick a character for each channel and choose when it answers: when it is mentioned, when someone replies to it, or to every message.
- **Runs from the desktop app.** The bot is online while Rin Chat is open and unlocked. There is no service of ours in the middle, and replies use your own provider and key.
- **It remembers people.** It keeps notes and feelings about each person it talks to, shows expression pictures, draws on request and uses the card's menus.
- **Pictures the way your model likes them.** Ask it to draw you a cat and it does. The bot has its own image provider, style, negative prompt and picture size, so its pictures fit the model that draws them.
- **Set up once.** Create a bot in Discord's developer portal, turn on Message Content Intent and paste its token into Settings.

## Meet Rin

Rin, the Card Gremlin, ships in every library: bratty, playful and very funny. She swears, so she is not for everyone.

- **A character to chat with.** Rin has her own apartment, named outfits with pictures, and opinions about everything. Delete her and she stays deleted.
- **Ask her about the app.** Ask Rin how to do something in Rin Chat and she answers from the app's own guide, in her voice, and says when she is not sure.
- **Ask Rin, from anywhere.** A small Ask Rin helper sits beside the Guide and in Settings. It answers from the guide and links straight to the setting you need.
- **Her own theme.** The Rin theme dresses the app in her colors: deep violet panels, orange buttons, glowing accents and her pictures behind the library and chats.

## The app itself

Desktop software you can shape to suit you — including a full theme editor, not just a dark mode switch.

- **Simple and Full view.** A new library can start in Simple view, which keeps the everyday controls in the chat, the card editor and Settings and leaves the expert tools to Full view. Switch views any time, or search for a setting by name, and everything is there.
- **Turn the big features on or off.** Settings, Features has a switch each for Game Mode, Story mode, the Story Director, image generation, voice, multiplayer, extensions and the Discord bot. Off hides that feature and deletes nothing, and a card that needs one offers to turn it back on.
- **In your language.** The whole interface is available in English, Simplified Chinese (简体中文), Japanese (日本語), Spanish (Español), German (Deutsch), French (Français) and Russian (Русский). It follows your system language, and you can switch at any time; your cards and chats are untouched.
- **Dark, Light and Rin, then your own.** Three themes are built in. Duplicate one and the theme editor lets you set every color in the app, give the character's replies their own color, add a glow to buttons, and share the result as a theme file.
- **Your own backgrounds.** Set a background image for the library, the lorebooks and the chat view, each independently, animated WebP included, with a dimmer so the artwork never fights the text. The Library's other tabs use the Library or Lorebooks image, or none. Image Studio can match your colors to a background.
- **Color-coded prose.** Give speech, narration, bold and plain text their own colors, so dialogue and action separate at a glance while you read back a long scene.
- **Lay the chat out your way.** Put your messages on the right like a messaging app or on the left beside the character's, show or hide either avatar, and move the per-message buttons to whichever corner you reach for.
- **Sized for your screen and eyes.** Scale the whole interface for a large or high-density display, and set the message font size separately. Choose whether Enter sends the message or starts a new line.
- **Formatting shortcuts.** Select text and press a shortcut to wrap it in italics, bold, quotes or code, or right-click for the same menu. The shortcuts are yours to redefine.
- **Readable messages.** Messages render as Markdown, with an option to repair a stray unclosed asterisk for you.
- **Guided tour.** A one-time tour points out the chat controls on first run, and you can replay it at any time.
- **Prompt inspector.** See the exact request and response for each call, the token budget per section, the lorebook entries that fired, your variables, and the generator log.
- **Statistics.** Per-chat counts of turns, words and estimated tokens, plus a library view of totals, favorites, unfiled cards, cards never chatted with and top tags.
- **A bell for everything it told you.** The title bar's bell keeps the last 100 messages the app showed you, from import results to errors, with where each came from and its button still working. It is never saved and is forgotten when you sign out or close the app.
- **Report a bug from the app.** Report a bug sends a report straight to the developer, anonymous if you like, with up to five screenshots and the debug log if you choose. You can read exactly what will be sent first, and keys and tokens are removed from it.
- **Updates in the app.** The app tells you when a new version is out, and one click installs it on the next restart. There is nothing to re-download by hand.
- **A local API for your own tools.** Turn on Local API for tools and a program on your computer can file bug reports, and, with two more switches you turn on yourself, list, export, import and update your cards, tags and folders, with a dry run that changes nothing. A tool can keep its own data on each card. Every update can be undone from the card's history, nothing can be deleted this way, and it never sees your chats, keys or settings.
- **Start in the tray.** Run Rin Chat with --tray and it starts with only its tray icon, unlocking with Remember me and serving your phone, with no window until you open one.

## Privacy and your data

Your library stays on your machine, encrypted, and you hold the keys to it.

- **AES-256-GCM encryption.** Cards, chats, images and settings are written to disk as encrypted blobs.
- **Encrypted index.** The database holding names, titles, tags and folders is encrypted as well, so a file listing gives nothing away.
- **Unlock on your device.** A key held in your operating system keychain unlocks the app on your machine. Windows Hello or Touch ID can gate that unlock.
- **Recovery kit.** A 24-word recovery phrase, kept as a file or written down, is the way back in if the machine or its keychain is lost.
- **Backups.** Export a full encrypted backup and restore it on another machine, or keep rolling local snapshots in a folder you choose.
- **Several vaults per account.** Keep an archive for cards you rarely open, or one vault per category, so the one you use every day stays quick to load. One sign-in and your settings cover them all, while each vault keeps its own cards, chats and lorebooks in a folder of its own. Switch from the vault button in the title bar or the Library sidebar; Move to vault takes cards with their chats, and a full backup writes one file per vault. Desktop only.
- **Separate accounts.** Several people on one computer each get their own encrypted library, with its own key and data folder.
