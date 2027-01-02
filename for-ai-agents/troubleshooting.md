# Troubleshooting Rin Chat

> For AI models and tools that help someone set up Rin Chat or fix a problem with it. Generated from the app's own Guide on every release (this copy is version 1.2.5), so it matches what the app does. "Settings → …" names a place in the app's Settings.

- Ask which provider and model they use and the exact error text before guessing. Most problems are the provider's key, credit, model name or limits.
- Rin Chat stores chats and keys on the person's computer. Never ask them to paste an API key, password or recovery key into a chat.
- For anything not covered here, the full guide is https://rin.chat/updates/guide.md and support is https://rin.chat/contact.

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

## Providers & the LLM API

A **provider** is the AI that writes the replies. Rin Chat doesn't ship a model — you point it at any **OpenAI-compatible** chat-completions endpoint (a cloud service or a model running on your own machine). Manage them in Settings → LLM Providers.

**A provider is only the endpoint** — label, URL and key. *Which model to run there* (and its fallback, tool calling, context cap and reasoning) belongs to a generation config instead. So you set an API up once and point as many configs at it as you have models, rather than pasting the same key into a second provider just to change model.

**There is no “use this provider”.** You switch by making a *config* active — it carries its provider with it, so choosing *Fast local* or *Big model* switches endpoint, model and samplers in one move. Both screens can do it: **Use this one** on a config, in Settings → Generation Configs or beside the config on its provider’s page. The provider holding the active config is marked **Active** in the provider list.

**Add one:** Settings → LLM Providers → **+ Add provider**, pick a preset (or *OpenAI-compatible (custom)*), fill in the URL + key and save. A generation config is created alongside it and made active; pick your model there. Each provider row lists the configs using it.

**Common setups:**

- **Contest Prize API**: if your linked aicharactercards.com account won a contest prize, it appears under LLM Providers and in setup. Like the alpha proxy it needs no URL or key and offers a fixed list of models, for chat only (no images). The prize is a daily token allowance: the provider row and the line under the chat show what is left today, when it resets and when the prize ends. When the day's tokens are used up, replies say so plainly and stop until the reset.
- **LM Studio**: start its local server, URL `http://localhost:1234/v1`, no key. Load a model in LM Studio first so it appears in the list, with a context length at least as large as the generation config's **Max context tokens**. Temperature, Top P, Top K, Min P and the penalties work there; LM Studio ignores DRY, XTC, Typical P and Mirostat.
- **Ollama**: `http://localhost:11434/v1`, no key. Pull a model with `ollama pull <name>` first. Rin Chat talks to Ollama through its own API rather than `/v1`, so Min P, Top K and Repetition penalty work, and the context size is the generation config's **Max context tokens**, sent with every request. Ollama's own context setting and a model's built-in one no longer apply. When the model is already loaded with at least that much context, Rin Chat keeps the loaded size, so switching between configs on one model does not reload it. If Ollama had to put part of the model on the CPU, which makes replies slower, a notice says how much and offers **Fit it**, which lowers the config's Max context tokens to what fits on the graphics card, or says the model is too big for the card. To use `/v1` instead, turn off **Ollama's own API** on the provider's page.
- **KoboldCpp**: `http://localhost:5001/v1`; llama.cpp, whatever host:port it prints, ending in `/v1`. No key for local.
- **Text Generation WebUI** (oobabooga) — start it with `--api --listen --listen-host 127.0.0.1`, URL `http://127.0.0.1:5000/v1`, no key. All three flags: with `--api` alone the server answers but refuses the app's requests, and you get “Failed to fetch”. `--public-api` is only for reaching it from another machine, and the address it prints changes every launch, so don't use that one here.
- **OpenRouter**: `https://openrouter.ai/api/v1`, key from openrouter.ai → Keys. Hundreds of hosted models.
- **NanoGPT**, **OpenAI**, **DeepSeek**, **Grok (xAI)**, **ofox** — pick the preset and paste your key; the URL is filled in for you.
- **Z.AI**: the same, and it has three models that are free to use. See *Free models on Z.AI* at the end of this section.
- **NovelAI**: pick the preset and paste the **Persistent API Token** from NovelAI's Account settings. The model list offers `glm-4-6` (GLM 4.6) and `xialong-v1` (Xialong, a GLM 4.6 finetune that needs an **Opus** subscription). Only temperature (up to 1.25), Top P and Top K are sent; NovelAI has no other samplers here.
- **Mordiem**: pick the preset and paste a key from mordiem.com/keys (sign up at mordiem.com/sign-up). A new config starts on `auto`, which sends each message to the cheapest model that can answer it; `auto:cheap` and `auto:best` lean either way, and the model list has the rest of Mordiem's models.
- **A model server on your Android phone** (an app that runs a model and offers an OpenAI-compatible server, such as llama.cpp's `llama-server` in Termux): use the address it shows, such as `http://127.0.0.1:8080/v1`, no key. Android stops an app it thinks is idle, and then every request fails: turn off battery optimization for the server app, or keep it running in the foreground with its notification showing. A computer on the same Wi-Fi works too, at its address (`http://192.168.1.20:1234/v1`), once its server is set to listen on the network.

**The Local app card.** When a provider is LM Studio, Ollama or KoboldCpp (picked as its Type, or a custom URL on that app's usual port), its page in Settings → LLM Providers gets a **Local app** card that checks this computer and shows whether the app is installed and running. From there:

- **LM Studio**: Rin Chat doesn't install it, but once you've opened LM Studio once it can start and stop LM Studio's server for you, and start it whenever Rin Chat opens.
- **Ollama**: Rin Chat can install it for you, download models into it by name, and start it, or start it with Rin Chat. A model it downloads gets a copy named with `-rin`, set to at least a 16k context and given a chat format if it came without one; use the copy. The card also warns when a loaded model's context is too short for most characters: raise **Max context tokens** in the generation config, which Rin Chat sends to Ollama with every request. A loaded model that did not fit on the graphics card says how much went to the CPU, with **Fit it** for each config that uses it.
- **KoboldCpp**: a single program with no installer. Where Rin Chat can manage it, it downloads it, runs it with a model you choose, and stops it when Rin Chat closes. Its **Chat format** setting tells KoboldCpp which turn markers the model was trained on; *Automatic* reads them from the model file, but some files carry none, and then replies come out garbled until you pick the format from the model's download page. Models from Rin Chat's own list get it set for you. **Extra launch options** takes more of KoboldCpp's own options for speed and memory, separated by spaces, such as `--quantkv q8_0` (a smaller KV cache, so a longer context fits) or `--noshift` (context shift off; it is on by default). Options that open files, reach the network or start other programs aren't accepted, and a start that names one says which. Otherwise you run it yourself: pick a model file in its launcher, then click Launch.
- The card lists the app's models. **Use in Rin Chat** on a loaded one makes it the model of a generation config on this provider, and where the app allows it, **Load** and **Unload** are there too.
- An Ollama model downloaded straight from Hugging Face sometimes comes without a chat format, so it gets the whole chat as plain text and writes something unrelated instead of answering. The card marks such a model **No chat format**; pick the format it was made for (chosen for you when Rin Chat can tell) and **Add chat format** makes a working copy (the `-rin` copy, with a 16k context or more), with no new download, and switches Rin Chat to it.

LM Studio, Ollama and KoboldCpp are third-party apps, so take problems with them to their makers. **See which models fit this computer** on the card opens the model finder, described in Diagnostics & usage.

**Custom headers.** A gateway that wants a header of its own on every request (an app name, a routing setting, a token of its own) gets it under **Custom headers** on the provider's page, in the Full view. The API key is not one of them: it stays in the API key field, and a header that would carry it (`Authorization`, `x-api-key`, `api-key`) is refused. Header values are hidden in the debug log and the request inspector, left out of backups, and never sent to your phone; a request from the phone gets them from this computer.

**An API that isn't OpenAI-compatible: Custom API.** Pick **Custom API (any JSON API)** as the provider's Type, and describe the API instead of waiting for Rin Chat to support it:

- **Path** is added to the base URL (`/messages`), and **Key header** says where the key goes: `Authorization: Bearer {{key}}` unless you change it, such as to `x-api-key: {{key}}`.
- **Request template** is the JSON to send, with placeholders in quotes: `{{model}}`, `{{messages}}` (the chat in OpenAI's shape), `{{chat}}` (the same without system messages), `{{system}}`, `{{prompt}}` (the whole chat as one text), `{{max_tokens}}`, `{{temperature}}`, `{{top_p}}`, `{{stop}}`, `{{seed}}`, `{{stream}}` and any other field an OpenAI-compatible request has. A placeholder on its own, `"max_tokens": "{{max_tokens}}"`, becomes the real number or list; a field whose placeholder has no value, such as a sampler left blank, is left out. **Start from** fills in an OpenAI-compatible or a plain completion (prompt in, text out) template to edit.
- **Response** says where the reply is, as field names and list positions joined by dots: `choices.0.message.content`, or `content.0.text`. **Thinking at** and **Error at** are optional. With **Streaming** on, the reply is read piece by piece (server-sent events, or one JSON object per line) at **Each piece's text at**, and an **End marker** if the API sends one.
- **Test** sends one short message and shows the request exactly as it went out (the key hidden), what came back, and the text read from it, so a wrong path shows at once.

There is no model list for a Custom API: type the model in the generation config. Everything else works as with any provider: prompts, thinking, regex scripts and the request inspector.

**Starting from zero (no key yet)?** Two things trip almost everyone up. First: a ChatGPT or Claude *subscription* is not an API key — API access is a separate, pay-per-use account with the provider. Second: on credit-based services (OpenRouter, NanoGPT) a fresh key returns errors until you **add credit** to the account — do that before your first message, not after the 402. Costs are per-token and small at roleplay scale: on a mid-priced hosted model an evening of chatting is typically cents, not dollars — $5 of credit lasts most people weeks (big premium models cost more; the provider's pricing page has exact numbers). If you just want something that works well for roleplay without research, make an OpenRouter account, add a few dollars, and try a popular mid-size model from their roleplay rankings — you can switch models freely later, per chat, without touching the provider.

Signing up for NanoGPT? Our referral link, nano-gpt.com/r/ALQgPBCK, takes 5% off your API costs and helps support Rin Chat.

**Choosing who serves a model (OpenRouter, NanoGPT).** Both gateways pass one model to several hosting companies, which can differ in price, speed and quantization. On a generation config that runs on either one, the **Model providers** card lists the providers for that config's model: add the ones you want in the order to try them, and turn off **Allow fallback providers** to use only those. You can also keep to certain quantizations and prefer price, speed or latency. Picks are kept per model, and with none set the gateway chooses as before. On NanoGPT, choosing a provider is billed pay-as-you-go at that provider's price plus about 5%, even for a model your subscription covers, and needs *Enable paid models on API* turned on in your NanoGPT account. Some NanoGPT models don't offer a choice, and then the card doesn't appear.

The preset only prefills the URL — every field stays editable, so a non-standard port or a self-hosted gateway is just a custom URL. A bare host gets `https://` added for you, and a remote `http://` address is upgraded to `https://`; `localhost` and LAN addresses (`192.168.x`, `10.x`, `172.16–31.x`) keep plain `http`. The orange line under the field tells you what will actually be used.

**Test** (in the provider form) asks the endpoint for its model list and reports what came back — the fastest way to tell a wrong URL from a wrong key. An endpoint that publishes no list still works; you just type the model id yourself.

**Choosing a model** happens in Settings → Generation Configs, on the config you are editing. There are two boxes. The top one is the **model id actually sent** — type any id the endpoint accepts. The **search box under it** browses the list fetched from the config's provider; picking an entry fills the id in. The list loads by itself and is reused for a minute; the ↻ button always fetches it again and reports errors. An empty list isn't fatal — plenty of endpoints don't publish one, so just type the id. ⭐ marks models included in your NanoGPT subscription (no per-token cost).

**The rest of the config's model settings:**

- **Fallback model**: if the main model comes back *overloaded* (HTTP 429/5xx) before anything has streamed, the turn is retried *once* on this model, on the same provider. It doesn't cover bad keys, wrong URLs, or a failure mid-reply.
- **Test**: sends a tiny "say ok" to this exact provider + model and reports what came back. Proves the pair actually works before you chat with it.
- **Supports tool / function calling**: off by default. Turn it on and a card's *model-triggerable* generators are offered to the model as OpenAI `tools`. Without it they're listed in the prompt as `[Create …]` tags the model may write instead, and the app rolls one when the reply finishes, so the model reacts to the result on its next turn rather than mid-reply. Some local servers reject the field, which is why it's opt-in. The Rin Chat subscription doesn't offer it and always uses the tags.
- **Max context tokens**: how much history this model is sent. When the endpoint reports a window for the chosen model a **Use N** button offers it, and an empty field is filled in for you. Blank = no cap. Because the model lives on the config, this is per model rather than a ceiling you have to remember to keep under some other number.

**Reasoning / thinking** (the collapsed section under the model) is *per config*, because effort tiers, the wire format and the markers all differ by model and gateway:

- **Show thinking as a block** (on): folds the model's chain-of-thought into a *Thinking* block. Off does not stop the model thinking; the app just stops recognizing it, so the raw `<think>` tags show as text. Either way the thinking is **never sent back** to the model.
- **Effort**: *Auto (provider default)* sends nothing, so the provider's own default applies. Then *None (don't think)*, Minimum, Low, Medium, High and *Maximum (xhigh)*.
- **How to send it**, because gateways disagree on the field name:
  - *Auto (match the provider)*, the default: picks the shape this endpoint takes. Leave it here unless you've been told otherwise.
  - `reasoning_effort` (OpenAI, NanoGPT, Gemini, xAI).
  - `reasoning: { effort }` (OpenRouter, NanoGPT).
  - *Both*, for gateways that only read one of the two.
  - `thinking: { type }` (official DeepSeek API).
  - *Don't send (provider rejects the field)*: no reasoning field at all, for an endpoint that refuses requests carrying one.
- **Hide reasoning**: the model still thinks, but the provider is asked not to send the thoughts back. To stop it thinking at all, use Effort *None*.
- **"Don't think" tag** and **Also send `chat_template_kwargs`**: two more off-switches, for models that ignore `reasoning_effort` (see the tip in Prompting & steering).
- **Thinking prefix / suffix**: the markers used to split thinking out, default `<think>` / `</think>`. Leave the suffix blank and the block is treated as never-closing, which also stops the message editor splitting it into its own box.

**Learned fixes** get their own card right after the Reasoning section once a model has rejected something. Reasoning rows show the tier a model turned out to accept (or "no reasoning fields sent"); prompt-shape rows list models whose chat template only takes one system message, or insists on user and assistant taking turns (the app merges and reorders the messages there). *Thinks on Auto* rows list models that spent a Short, Medium or Long reply's whole length thinking with Reasoning effort on Auto; those replies get extra room to think from then on, on that provider. The current config's model is listed first and marked, the rest fold away. **Clear** forgets it, and the next request tries your setting again — do that if a gateway changed upstream and the entry has gone stale. These are learned *per model* and shared by every config using that model, so one config's discovery spares the others the same rejected call.

> **Tip:** Keys are stored **encrypted in your vault** and redacted in the debug log and Session Info, so sharing a log never leaks them.

**The active generation config** — provider, model and samplers together — answers every chat, except where something explicitly overrides it: a chat given its own config (below), a group member, the impersonation model in Settings → System Prompts, the summary and embedding models in Settings → Memory & Context, the Forge, and Direct chat. Deleting a config asks first, and when it is the active one, says which config new replies switch to.

**A config for one chat.** Click the model name in a chat's top bar and turn on **This chat only**: the config you pick then belongs to that chat, and switching to another chat switches back. Changing your default leaves it alone, and a small pin beside the model name says so. Its replies, regenerations, suggestions, Story Director and messages sent while you are away all use it; a group member with a model of their own still uses theirs. Turn the switch off to follow your default again. A branch keeps the chat's config; an exported chat file does not carry it, since it names a config on this computer. If the config is deleted, the chat says so once and goes back to your default.

**Run background jobs on a cheaper model.** Besides your replies, the app calls a model for smaller jobs: naming chats, suggested replies, impersonation, the web search planner, image prompts, describing attached pictures for a text-only model (the vision model), summaries and the scene tracker, index summaries for recall, new Forge sessions, smart commands and card grading. Settings → Task Models lists every job on its own row with a model picker, so a small fast model can do the busywork while a big one writes the story. Each row is the same setting as on the job's own page, and **Go to setting** opens it there; a job whose feature is off is not listed. A group chat's members can each have a model too, set from the group's member list.

**Troubleshooting:**

- **Empty model list / "Failed to fetch":** the URL is unreachable — check the server is running and the address (including `/v1`) is exact. Press ↻ to see the actual error; the silent auto-fetch never shows one.
- **"Failed to fetch" while the server IS running (LM Studio and other local servers):** the server is blocking browser requests — turn on *Enable CORS* in its settings (LM Studio: Developer tab → server settings). The provider's Test button now says so explicitly when this is the cause.
- **401 / 403:** bad or missing API key.
- **404:** the base URL is missing its path — most endpoints need to end in `/v1`.
- **"Temporarily overloaded" (429/5xx):** the provider's problem, not yours. Wait, set a *fallback model*, or use the model switcher offered right under the error.
- **"No model selected for this provider":** the active config has no model id — set one in Settings → Generation Configs or from the model name in the chat topbar.

Tune sampling (temperature, penalties, response length, etc.) in Sampling & generation settings. Coming from SillyTavern? **Import from SillyTavern**, under the list in Settings → Generation Configs or System Prompts, turns a preset file into new configs and shows you what came across first.

#### Free models on Z.AI

Z.AI, the company behind the GLM models, offers three models that cost nothing to use: **GLM-4.7-Flash**, **GLM-4.5-Flash** and **GLM-4.6V-Flash**. Setting it up:

1. Sign up or log in at z.ai/model-api.
2. Create an API key on the API keys page. It has to be a Standard API key: a Coding Plan key only works on Z.AI's coding endpoint, not here.
3. In Settings → LLM Providers, click **+ Add provider**, set **Type** to **Z.AI** and paste the key. The URL is filled in for you.
4. A generation config is made with it, already set to GLM-4.7-Flash. To pick another model, open the config in Settings → Generation Configs; the free ones are marked **Free** in the model list.

**Which one to use:**

- **GLM-4.7-Flash** is the strongest of the three for chat. It thinks before it answers, so a reply starts a little later, and the thinking shows as a block you can open. Its config starts with room for a long reply, because the thinking counts toward the reply length.
- **GLM-4.5-Flash** is a bit faster, and it can run two requests at once where the others run one. That makes it a good pick for background work: in Settings → Memory & Context, under Chat memory, set **Model** to your Z.AI config with GLM-4.5-Flash as its model, so summaries don't wait behind your replies on GLM-4.7-Flash. The Forge and Direct Chat have the same kind of model picker.
- **GLM-4.6V-Flash** can see pictures, so use it when you attach images. The other two can't; pictures in a chat running one of them are left out of what is sent.

**Limits.** Z.AI lets each account run only one request at a time on GLM-4.7-Flash and GLM-4.6V-Flash, and two on GLM-4.5-Flash. Rin Chat keeps to that for you: if a summary, a title or a Card Forge helper is already running on the same model, your next request waits its turn instead of failing, and your replies go ahead of background work. So a reply can take a few seconds longer to start right after a long one. If Z.AI still says it is busy, Rin Chat waits and tries again a few times before showing an error. The free models cost nothing to use; Z.AI's other models are paid, and choosing one without balance on your account shows an error saying so.

## Sampling & generation settings

Everything about *what* answers and *how* lives in Settings → Generation Configs, as named **configs** you keep several of and switch between. A config is a complete setup: its **provider**, its **model** (plus fallback, tool calling, context and reasoning), and the samplers below them — so switching config switches the model and its settings together, in one click, from the chat header. **A blank sampler is left off the request entirely**, so the server uses its own default and unsupported knobs are simply ignored — that's the right state for anything you aren't deliberately tuning.

**Share a config as a file.** **Export**, at the top of a config, saves it as a small file named after it: the model, samplers, stop sequences and reasoning settings, plus the name of the provider it runs on. Your API key, the provider's address and everything else about the connection stay out of it. **Import config**, under the list, adds a file as a new config and never replaces one you have; a name you already use gets `(copy)`. If you have no provider by the name in the file, the config comes in without one and you're told which provider it was made for, so you can pick yours under Model. A Rin Chat preset exports too, and comes back as an ordinary config you can edit, the same as Duplicate.

**Extra request fields**, under the samplers, take a JSON object that is added to every request the config sends, for a parameter your provider supports that Rin Chat has no control for. For example `{"id_slot":0}` keeps a local llama.cpp server's chats on one slot, so they stop evicting the cache of its other slots. A field named like a sampler replaces that sampler's value, but `model`, `messages`, `prompt` and `stream` are always Rin Chat's own and are ignored. Text that isn't a JSON object is not saved; a provider that doesn't accept a field says so when you send. The fields stay out of an exported config file, a Rin Chat subscription config has none, and **Exchanges** in **Session info** shows them in the request.

**Request fields** (Full view) are for an endpoint that wants one of Rin Chat's own fields under another name, or refuses it. A rule names a field the app sends and either **Send as** another name or **Don't send**: `max_tokens` sent as `max_completion_tokens`, say, or `temperature` left out for a model that only takes its default. Rules apply after Rin Chat's own choices and before Extra request fields, and never to `model`, `messages`, `prompt` or `stream`. They travel in an exported config file.

**The two that matter most** (top of the panel):

- **Max response tokens** (default 400) — the hard ceiling on one reply.
- **Max context tokens** (with the model, above the samplers) — the history budget; oldest turns are trimmed to fit. It sits next to the model because it belongs to it: what one model can take says nothing about the next.

**The everyday samplers:** Temperature (default 0.9), Top P, Top K, Min P, Top A, Frequency / Presence / Repetition penalty, and Seed (`-1` or blank = a new random seed each time; set a number to reproduce a reply). Two of the penalties work differently:

- **Frequency penalty** (0 = off) pushes a word down more the more often it has already appeared, so it targets words the model leans on.
- **Presence penalty** (0 = off) pushes down any word that has appeared at all, however often, which nudges the model toward new words and topics.

Both run from -2 to 2; negative values do the opposite and encourage repeats. Small values are usually enough.

**Advanced samplers** sit in a collapsed group because most models and most gateways ignore them; they're mainly for local backends. Like every sampler, a blank one isn't sent. Each has its off value in its row:

- **Typical P** and **Tail-free (TFS)** (1 = off) trim unlikely words in different ways, each an alternative to Top P. Lower means safer word choices.
- **Smoothing factor** (0 = off) reshapes the odds around the likeliest word: low values even them out for more variety, higher values sharpen them toward the top choice.
- **DRY** ("don't repeat yourself") penalizes a phrase that repeats one already in the chat. *DRY multiplier* turns it on and sets its strength (0 = off), *DRY base* (around 1.75) is how fast the penalty grows with the length of the repeat, and *DRY allowed length* (around 2) is how long a repeat may run, in tokens, before it counts. The usual first thing to try against a model that loops on the same sentences.
- **XTC** ("exclude top choices") sometimes removes the most likely words, so the model reaches for less obvious ones. *XTC threshold* is how likely a word must be to count as a top choice, and *XTC probability* is how often the removal happens (either at 0 = off). For prose that has gone stale; too much and replies lose the thread.
- **Mirostat** steers toward a steady level of surprise instead of using fixed cutoffs. *Mirostat mode* is Off, Mirostat 1 or Mirostat 2; *Mirostat tau* (around 5) is the target, higher being more varied, and *Mirostat eta* (around 0.1) is how quickly it adjusts.

> **Tip:** Higher temperature = more varied/creative but less coherent. If replies drift or repeat, lower the temperature or add a small repetition/DRY penalty — not both at once, or you won't know which helped.

**Stop sequences** (one per line) halt generation the moment the model produces one. You can't type a real newline into a one-per-line box, so write `\n` and `\t` — they're converted for you.

```
\nUser:
        </s>
```

The **Other settings** card at the bottom of a config holds what the app may do with the model and what happens to a finished reply: **Tool / function calling** (see Providers), and the four below.

**CFG scale** and its **Negative prompt** are only sent when the scale is above 1, and only some local backends (KoboldCpp, text-generation-webui, TabbyAPI) implement them. **Trim incomplete sentences** drops a dangling half-sentence off the end of a finished reply — it's skipped for replies that fired a generator or ended on a Game Mode choices block, since those endings are already complete. **Reset this config** puts the samplers and dials back to their defaults, stop sequences included — your provider, model, context size, fallback and tool-calling setting stay as they are.

**Response length** — the *Length* dropdown in the reply-tools row above the composer: Auto, Short (~80 words), Medium (~240), Long (~650). It works by *asking* the model for that many words and to finish its sentence; the matching token cap is only a runaway guard. This control is per session and resets to **Auto** each time you reopen a chat — it isn't saved.

> **Tip:** **Replies coming back as thinking and nothing else?** The extra token budget for chain-of-thought is only added when you've actually picked a reasoning *effort tier* on the config. On *Auto* — the shipped default — a Short reply gets a small cap and a thinking model can spend all of it deliberating. Pick an effort (or *None*) in the config's *Reasoning* section in Settings → Generation Configs and the budget adjusts.

**Auto-continue** (*Continue truncated replies*, off by default, in Settings → Automation): when a reply stops because it hit the token limit rather than finishing, the app seamlessly resumes it — up to *Max continuations* (default 2). Two things to know: it needs a provider that reports `finish_reason` (most OpenAI-compatible APIs do), and it **only runs while Length is set to Auto** — with Short/Medium/Long, hitting the cap is the limit you asked for, so continuing past it would defeat the setting. If a Short reply cuts off mid-sentence, that's the trade; switch to Auto or raise the config's Max response tokens.

**Auto-swipe** (off by default, same panel): re-rolls a reply that looks bad — empty, shorter than *Minimum length* characters, or containing one of your *blacklist* phrases — up to *Max attempts* (default 3). Each attempt is kept as a swipe you can arrow back to. It judges only the text you'd actually read: a thinking block and hidden generator rolls don't count toward the length, and a blacklisted phrase the model merely *thought* won't trigger a re-roll.

Separately, a reply that opens with the same words as an earlier reply (a model replaying the greeting, say) is tried once more, even with auto-swipe off. Turn that off with *Retry a reply that copies an earlier one*, beside Swipe divergence.

```
Minimum length: 200
        Blacklist:  I cannot
                    As an AI
```

**Switching quickly:** click the model name in the chat topbar for **Model & generation** — provider, model, reasoning effort, generation preset and prompt config in one place. These are your **global** defaults, the same ones in Settings — not per-chat overrides — and they apply from the next reply onward. (For genuinely per-chat model changes, use a group member's override.)

**Reasoning models:** set how hard they think — including *don't think* — in the *Reasoning* section under this config's model. A model that refuses your setting is handled for you: the app reads which tiers the model says it accepts, uses the cheapest, remembers it for that model so the next request is a single call, and tells you once. Review or clear those in the *Learned fixes* card after the Reasoning section.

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

## Updates

Rin Chat checks for a new version once when it starts, and shows a strip at the top if there is one. It **never installs or restarts by itself** — a surprise relaunch could interrupt a reply. **Later** dismisses the strip until next launch.

- **Check manually** with **Check for updates** in the **This version** card of Settings → Updates, which also shows the version installed now. Unlike the launch check it tells you when you're already up to date, and shows the release notes *before* you install.
- Installing downloads in the background and applies on the **next restart**. A **Restart now** button appears when it's ready.
- On Linux, a `.deb` install can't replace its own files, so the update is handed to your package manager behind the system password prompt. If your desktop has no way to ask for that password, the app points you at the download page instead of a button that can't work.
- If an update is rejected for a **bad signature**, that's the release, not your install — the app refuses to run a file that doesn't match what was published.

> **Tip:** **Only move forward.** Installing an *older* version can leave your vault in a mixed state — the storage layout and account format change between releases, and older versions can't read newer data. Keep your recovery kit saved before updating, and don't run an older installer.
