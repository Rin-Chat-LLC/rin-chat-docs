# Providers, API Keys and Local Models (LM Studio, Ollama)

> Read this on [rin.chat](https://rin.chat/guide/providers/), with screenshots. Generated from the guide in Rin Chat 1.2.5; changes made here are overwritten by the next release.

## Set up an AI (start here)

Rin Chat doesn't include an AI model; it connects to one. **Set up an AI** walks you through it: it is the provider step of first-run setup, and you can run it again any time from Settings → LLM Providers → Set up an AI. It asks whether you're new to this. Say you know your way around and you get the plain provider form described in Providers & the LLM API.

**Cloud or this PC?** New to this, you choose between the two, with this PC's own graphics card judged on the spot:

- **A cloud service** (recommended for most people) works on any computer, laptops included, writes best and fastest, and needs no download. It costs money as you use it, usually from credit you add first, needs the internet, and your chats are sent to it. Some services and models have built-in refusals; if that matters, pick a service with many models and switch model when one refuses.
- **A model on this PC** is free once set up, private (nothing leaves the computer) and has no content filter with the right model. It needs a graphics card with at least about 6 GB of its own memory, a 5 to 20 GB download, and keeps the card busy while it runs; models that fit at home write less well than the best cloud ones.

**The cloud path** covers NanoGPT and OpenRouter: make an account, add a few dollars of credit (a new key gives errors until the account has some), create an API key, paste it, and keep the model picked for you or choose another. A ChatGPT or Claude subscription is not an API key.

**Run a model on this PC** (Windows and Linux) recommends one model for your graphics card from a short list Rin Chat keeps up to date online, with two or three alternatives, each with its size and why it was picked. **Show unfiltered models**, off at first, switches the list to models without built-in refusals. One click downloads KoboldCpp (the free program that runs the model) and the model, starts it with a context that fits your card, and makes it the AI your chats use. From then on it starts whenever Rin Chat opens; turn that off on the KoboldCpp provider's page. A PC without a suitable graphics card is told so and pointed at a cloud service. Ollama and LM Studio still work if you'd rather use them.

**Found on this PC.** Set up an AI looks for LM Studio, Ollama and KoboldCpp as it opens and lists the ones with models above its two choices, and again first on Run a model on this PC, so you never download what you already have (nothing found, nothing shown; **Scan again** looks once more). Use this connects one in a click: it loads an LM Studio model with a long enough context, makes Ollama's `-rin` copy (16k context or more, and a chat format if the model came without one), or runs a KoboldCpp model you already downloaded.

**Test this connection.** Every setup ends with one short message in character, and each provider's page has the same test. It passes with the reply shown, or names the likely problem in one sentence: no credit on the account, a key the service refused, a context under 16k tokens (characters get cut short), a missing chat format (the reply carries tokens like `<|im_end|>` or turns into an unrelated document), a model that rambles instead of answering (often a broken or heavily modified version), or a model too small to roleplay. For an Ollama model, the chat format and context fix is a button there.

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
