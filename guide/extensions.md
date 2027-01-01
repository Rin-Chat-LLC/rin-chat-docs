# Extensions: Install, Permissions and Network Access

> Read this on [rin.chat](https://rin.chat/guide/extensions/), with screenshots. Generated from the guide in Rin Chat 1.2.4; changes made here are overwritten by the next release.

## Extensions

Extensions are add-ons people write and share, which add to what a chat can do. They run in the desktop app only: not in the Android app, and not for turns sent from the phone remote. Each one runs closed off from the rest of the app and can do only what its permissions allow, and **nothing you install runs until you turn it on**. Manage them in Settings → Extensions.

#### Installing one

- **From aicharactercards.com:** **Browse AICC** on the **AICC** card of Settings → Extensions lists the extensions reviewed there. Search, open one for its **Read me** and **What's new**, and press **Install** (or **Update to** a newer version). **Open on aicharactercards.com** opens the site in your browser instead. *Reviewed* means the code is readable source, automated checks compare what it asks for with what the code calls, and an AI audit reads it before a person signs the release. It is not a security guarantee: neither AICC nor Rin Chat LLC accepts liability for any extension.
- **From a file or an address:** turn on **Trust extensions from any source** (it asks twice), then **Install from file** for a `.rinext`, or **Install from URL** for an `https://` address of one. These are marked **Unreviewed**, and turning the switch off later stops every unreviewed extension. **Developer mode**, under it, adds **Load folder** for an extension you are writing; its files are read again every time it runs.

#### The permissions prompt

Before anything installs, a window shows the extension's name, version, author, description and author key, and what it asks for: **Needs these to work** lists the permissions it cannot run without, and **Optional** the ones you can switch on or off later on its row in Settings. One that needs no approval says so. Installing runs nothing. An update that asks for more than you approved stays off wherever it was on until you turn it on there again, and its new optional abilities start off.

#### Turning one on

In a chat, hover **Session info** (the magnifier in the topbar) and pick **Extensions**. Each installed extension has three kinds of switch:

- **This chat:** this chat only, while it is open.
- **Every chat with** a character: every chat with that character, group chats included. A group chat lists one such switch per member.
- **Every chat:** all your chats, new ones included. The extension's row in Settings → Extensions has the same switch. Any one chat can still turn it off for itself with **Off in this chat**.

Turning one on shows its permissions again, with what that switch means: in a group chat an extension reads the whole conversation, the other characters' turns too. Turning one off takes effect at once. An extension that styles the chat has **Use its styling in this chat**, and one that runs a model in the background has **Run analysis in this chat**. One that fails three times in a row is paused in that chat, with **Resume** beside it.

#### Network approval

An extension that wants the internet names the hosts it may reach. Its row in Settings → Extensions sets **Network access**: **Blocked** refuses every request, **Ask every time** shows each one first, and **Allowed hosts** sends to the hosts you allowed and asks for the rest. When it asks, a window shows exactly what would be sent: where to, the headers and the body, with text that repeats words from your chat highlighted (a hint only, since an extension can disguise text). Choose **Deny**, **Allow once** or **Always allow** that host. **Local services** lets one reach a program you run on this computer or your network, by host and port; with Allowed hosts, the extension may keep a connection open to it while the chat is open. **Block network for all extensions**, under **All extensions**, refuses every request from every extension, whatever each one's own setting says. An extension that wants to open a link in your browser asks first too.

#### Turning extensions off, and removing one

- Untick its switch in a chat's Extensions, or its **Every chat** switch in Settings.
- **Turn off all extensions**, under **All extensions**, stops every one at once; nothing is removed.
- The trash button on its row removes it: **Remove, keep data** (a reinstall must be signed by the same author key, and finds its saved data again) or **Remove and delete data**.
- If Rin Chat closes unexpectedly twice in a row with an extension running, extensions stay off until the next start, and Settings says why.
- Extensions from aicharactercards.com run only once Rin Chat has checked AICC's list of withdrawn extensions, and pause if it has not checked for 30 days; **Check now** on the AICC card checks again.

Each installed extension is one folded row: click its name to open it. With two or more installed, a search box above them finds one by name, description, id or author. The open row also holds its own settings, the model and request allowance it may use, how much storage it keeps, and its log.
