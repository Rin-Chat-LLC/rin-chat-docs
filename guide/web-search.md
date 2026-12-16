# Web Search in Rin Chat: Live Lookups, Wikipedia and Fandom

> Read this on [rin.chat](https://rin.chat/guide/web-search/), with screenshots. Generated from the guide in Rin Chat 1.1.6; changes made here are overwritten by the next release.

## Web search

With web search on, a reply can look things up first. Before each reply a small model reads your message and the few before it and decides whether a lookup would help; if so, the app runs it and adds the results to the prompt for **that reply only**. Nothing searched is saved into the chat. A reply that used a search gets a **sources** line under it: open it for what was searched and a link to each source. Turn it on in Settings → Web Search, on the computer or in the Android app. On the phone remote your computer runs the searches for your phone's turns, with its own keys.

#### When to search

**When to search** is **Auto** (the model decides every turn), **Trigger phrases only** (only a message containing one of your phrases, such as "look up" or "search for", is searched) or **Off**. Pasted links are read in all three while web search is on.

#### Search providers

**Search provider** says where searches go. Four work with your own account:

- **NanoGPT**: about $0.006 a search from your NanoGPT balance. Your NanoGPT provider's key is used if you set no separate one.
- **Serper**: a key from serper.dev.
- **Brave**: a key from the Brave Search API dashboard.
- **SearXNG**: the address of your own instance, with JSON output enabled in its `settings.yml` (`search: formats: json`).

With a Rin Chat subscription, **Rin Chat subscription** is offered too, with a daily number of searches shown under **Searches left today**. **Results per search** sets how many results come back, and **Read the top pages** also fetches that many result pages for a short extract of each, which is slower.

#### Wikipedia and Fandom

Under **Canon lookups**, two free sources need no key and work even with no search provider: **Wikipedia** for real people, places, events and works (set its language code, such as `en` or `de`), and a character's **Fandom** wiki for canon. Tell the app which wiki belongs to a character from that chat's Session info menu, under **Fandom wiki**: its name or address, such as `arcane` or `arcane.fandom.com`. The model that decides picks a Wikipedia article or a wiki page when your message calls for one.

#### Reading pasted links

With **Read pasted links** on, a web address in your message is fetched and its text given to the model with that message. **Links per message** caps how many are read, and **Characters per page** cuts a long page to that length. A page that will not load is skipped, and the reply goes ahead with a note saying so.

#### Which model decides

**Model that decides** makes one short call per message and defaults to **Same as chat**. A small, fast model is enough; it is also a row in Settings → Task Models.

#### How results reach the prompt

Results are added to the prompt for one reply, like the Author's Note, under **How results reach the model**: **Result budget** is the most characters of results one reply gets, **Result template** how each search is introduced, **Depth** how many messages above your latest one they go (0 is right after it), and **Role** whether they appear as System or User. **Remember searches for** reuses the same search in the same chat for that many minutes, so a regenerate costs nothing. Search results and pages are kept as plain text: a macro or generator in a page never runs. If a search fails, the reply goes ahead without it and says so.

> **Tip:** Card Forge has its own web search switch, the 🌐 beside the attach buttons, which uses these same providers and keys whether or not web search is on for chats. See Card Forge.
