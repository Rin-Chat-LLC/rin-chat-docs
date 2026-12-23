# World Sim Cards: Clock, Places, Relationships and Endings

> Read this on [rin.chat](https://rin.chat/guide/world-sim/), with screenshots. Generated from the guide in Rin Chat 1.1.9; changes made here are overwritten by the next release.

## World sim: clock, places and relationships

1. Open the card in the card editor (click it in the **Library**) and go to its **Game features** section.
2. Press **Dating sim**.
3. In **Places and travel**, rename the example places to your own.
4. In **Relationships**, give the meter a name, such as Trust.
5. In **Dates and events**, write one event: a *Title* and *What happens*.
6. Save the card and start a chat with it.

A card can give its chats a living world: an in-story clock with a calendar, places to go, characters with routines, relationship meters, gifts, dated events, an end-of-day diary, texting between scenes and endings to collect. Each is a card feature that works in any chat, with or without Game Mode or the visual novel stage. The app keeps the world's state, tells the AI where things stand every turn and undoes it with the reply: swipe, delete, regenerate or branch, and the clock, place and meters go back too. A card that uses none of it behaves exactly as before. In a group chat the main card's world runs the chat.

#### What you see in a world chat

- **Status chips** in a strip above the chat (the Game Mode one, when that's on): the time (*Tue 14:20*, a sun or moon by the time of day), the place you're in and each relationship meter. The strip folds away, and starts folded on a phone.
- **Story** and **See** at the start of the tool row change how your next message is sent. Story sends it as narration for the AI to continue from, and See asks what your character notices without any time passing (empty See looks around). Click one to pick it; it applies to that one message, then goes back to sending what you type as it is. Click it again to unpick it. They show in Game Mode and on the visual novel stage, and in any chat whose card turns them on.
- **Calendar** lists your plans first: what you and the character agreed to do on a later day, such as a doctor's appointment in 12 days. The AI writes them down when you agree on one, you can add, edit or delete them by hand, and on the day the character is reminded so she brings it up herself. Below them come the events still to come, with what each needs (a day, a time, a place, a relationship level), marked when available now. Every card with the clock has plans. A plan can repeat every week, and on a card with calendar dates every month or every year: a birthday or an anniversary shows at its next date with how many years it has been, and the AI is told the count on the day.
- **Map** shows the card's map with a pin per place. Hover, focus or tap a pin for its travel time, whether it's open and who is there; click it (Go there on a phone) to head there. A pin can open another map, with Back.
- **Text** lets you message a character who isn't in the scene. Each message passes a little time; Done keeps the exchange in the chat as one message, and closing with messages asks before throwing them away.
- **Give** offers the gifts you hold to whoever is in the scene.
- **Trophies** (*2/5*) counts the card's endings and achievements you have found across all its chats. One not found yet has no fill, a dashed edge and a lock, with *Not found yet* (a secret one shows as ???); a new chat with the card is how you try for another ending.
- **Gallery** (*7/20*) shows the card's pictures you have found, large with their captions, and the rest as silhouettes.
- **Notices** for what the world did on its own: a scheduled beat, a relationship level changing (*Mara: Friend → Close*), an event, an ending reached. Several in one turn queue, so each is readable.

Each control shows only when the card uses that feature. On desktop the world tools (Calendar, Give, Map, Text, the card's sound mute, Trophies and Gallery) are icons in the rail at the chat's right edge, with the counts as small badges; hover one for its name. On a phone, or with the card panel open, they sit in a **World** row of their own just above the message box. The first world chat an account opens says where they are, once. Buttons in the reply or the action bar do the rest: travel, give a gift, take an event, wait until morning.

#### Turning it on

The card editor's **Game features** section has one switch per feature, in groups: **World** (clock, places, character schedules, events, map), **People** (relationships, gifts, texting), **Story** (diary, endings, achievements, gallery, outfits) and **Play** (Story and See buttons, Emoji reactions, on-screen stats). Each row says in one sentence what the player gets, and a quiet line says when it needs another feature to work, such as a diary without the in-story clock or a map without places.

**Presets only add.** **Dating sim**, **Life sim** and **Game Mode** each turn on their own features and leave everything else as it is, so they stack (on a world card, Game Mode adds a game master and keeps the world). A preset shows pressed while all of its features are on, and a short note under the row names what it changed. **Clear all**, at the end of the row, turns every feature off, Game Mode included; Story and See buttons and Emoji reactions go to Default, which can still show them, and Always off hides them. A feature turned off keeps its settings in the card, so turning it back on brings them back. The game master, dice and on-screen stats are in Game Mode.

The ids that conditions and directives use are under **More** in each entry; a new entry takes its id from its name the first time you leave it, and keeps it when you rename it later.

**Forms, with the JSON one click away.** Turning a feature on fills in an example fitted to your card (its character, places, pictures and meter) and opens it as a form. Fields that name something on the card are pick lists: its places, times of day, weekdays, characters, meters, pictures and outfit folders. **Form** and **JSON** at the top of each row's settings switch between the two at any time; the form edits only what you change and keeps any setting it doesn't show. A JSON slip names its line and column, the card keeps the last valid version until it's fixed, and the form waits until the JSON is valid again. **Reset to example** puts working settings back, after asking. A few forms draw what you built:

- The **In-story clock** shows its day midnight to midnight, a colored band per time of day and a tick per scheduled beat.
- Under each character in **Character schedules**, a **Week** grid shows where they are, day by day and hour by hour, as the game will place them.
- Changing a place's id asks whether to update what names it: the starting place, travel, schedules, events, map pins, outfits by place, and the conditions and `world_go` choices in the features and the card's text. **Rename only** leaves those as written. Deleting a place names what still uses it.
- A condition box says in one line why a condition won't read (an unclosed bracket, "and" where `&&` belongs), and suggests what the card defines while you type: meters and levels, gifts, places, the clock, schedules, events, achievements, endings and your own variables.
- **Build** beside a condition box opens it as rows in plain words: a variable, a test (is, is at least, has the item, is set and so on) and a value, picked from a list when the card defines them, joined by **All of these** or **Any of these**. The text box stays the condition, and nothing changes until you edit a row. **Build** beside a beat's or an event's *Then set* does the same for its changes: a variable, set to, add or take away, and a value.
- The **Map** form is its pin editor: pick one of the card's pictures or backgrounds, click to drop a pin, drag it or move it with the arrow keys, and choose its place.

Everything is saved under `metadata.features` and travels with the card in every export. **How these work** at the top of the section opens this page.

Or ask the Forge for it in plain words ("a life sim with a town map and three endings"). **Ask the Forge**, beside the presets, opens it on the card you are editing with "Add game features to this card:" already typed; nothing is sent until you finish the request and send it. It writes the features and teaches the AI the directives in the card's greetings and rules. A value it can't use leaves the card's world as it was. Calendar dates only go on when the idea needs a calendar (a historical date or year, time travel, a made-up calendar, birthdays and anniversaries, skips of months or years); a date it can read another way is rewritten, a skip limit past 10 years is cut to 10, and a date it can't read is flagged in the review.

#### The features

Each field's label in the form is in italics, with its JSON key beside it.

- **In-story clock** (`world_clock`): `true` for the defaults (day 1, 08:00, Monday, 10 minutes a reply; morning, afternoon, evening and night), or an object with *Start* (`start`), *Each reply moves the clock* (`per_turn`), *Longest time skip* (`max_jump`, the most one reply may skip: 12 hours unless set, at most 7 days), *Time format* (`format`, `"12h"`), your own *Times of day* (`periods`) and *Weekdays* (`weekdays`), and *Scheduled beats* (`beats`): things that happen at a time, daily, on given weekdays, or once on one day number (`day`), with an optional condition, variable changes and a notice. Without calendar dates the clock counts days, times and weekdays only. The background follows the time of day: with a background named `cafe-night` on the card, `cafe` draws as that at night; without one, a light tint for the period goes over the picture (unchecking *Tint the background by time of day*, `"tint": false`, turns it off, and a time of day's own *Tint color* under More, `tint`, takes a color and a strength, written as a color with alpha such as `#10204080`).

  ```
  "world_clock": { "start": { "time": "07:30", "weekday": "Monday" }, "per_turn": 15,
    "beats": [{ "at": "09:00", "every": "day", "text": "The shops open.", "toast": "The shops are open." }] }
  ```

  **Calendar dates** are opt-in: tick *Use calendar dates* under Start and pick the start date (`start.date`, `"1969-08-15"`). A card without it behaves exactly as before. With it the clock keeps real months, years and leap years, the weekday follows from the date (the card's own weekdays are not used), the top bar reads `Fri, Aug 15, 1969 · 4:32 PM`, and the AI is told the full date. Cards can read `world_date` (`1969-08-15`), `world_year`, `world_month` (its name), `world_month_num` and `world_dom` (the day of the month); `world_day` still counts days. A made-up world lists its own *Months* under *Calendar* (`calendar.months`, a name and a number of days each), with an optional *Year label* (`era`, `"AR"` for 312 AR) and *Leap years* (`leap`, a day added to one month every so many years; none unless set); its weekdays then cycle as written, and its start date is written `"312-3-15"`.

  With dates, *Longest time skip* may be written as `"2w"`, `"6mo"` or `"4y"`, up to 10 years (still 12 hours unless set), and a beat can happen on a date (`"date": "1969-08-16"`), every year (`"every": "year", "date": "08-20"`, or `"1950-08-20"` to start that year; a Feb 29 one falls on Feb 28 in other years) or every month (`"every": "month", "date": "15"`, on a shorter month's last day when it has no 31st). An event's `when` can take `"dates": ["1969-08-15", "1969-08-18"]` beside `days`.

  ```
  "world_clock": { "start": { "date": "1969-08-15", "time": "16:32" }, "format": "12h", "max_jump": "10y",
    "beats": [{ "every": "year", "date": "08-20", "at": "09:00", "text": "It is Mara's birthday." }] }
  ```
- **Weather** (`world_weather`): new weather every in-story day, picked from a *Climate* (`climate`): `temperate` (the default, and what `true` gives), `city`, `mountain`, `coast`, `desert`, `tropical` or `arctic`, each with its own weather for each season, or `custom` with your own *Weather by season* (`table`: for each of `spring`, `summer`, `autumn`, `winter`, or `all` for a world without seasons, a list of names with a `weight`, and an optional icon `kind`: sun, cloud, rain, snow, storm, fog or wind). A table beside a preset replaces just the seasons it lists. The name is plain text, shown on the HUD and told to the AI. With calendar dates on the clock the season follows the month (*Hemisphere*, `"hemisphere": "south"`, flips it; a made-up calendar maps its own months with `"months": { "Thaw": "spring" }`). Without dates, *Seasons* is one *Season* throughout (`season`; none means the year round) or `"seasons": "rotate"`, moving on every `every` days. The weather changes at *Changes at* (`roll_at`, 06:00) and keeps the day before's with the *Chance it stays* (`keep`, 50 percent), so it does not flip daily. The chat's first day can be set with *Starting weather* (`start`). A long skip picks the landing day's weather only. Each chat rolls its own, and a regenerate, swipe or branch gets the same.

  Cards read `world_weather` and `world_season` in conditions, lorebook entries and choices (`| if world_weather == blizzard`), an event's `when` can take `"weather": ["blizzard", "heavy snow"]`, and a choice can `set world_weather = blizzard`, which holds until the next day's weather. The AI writes `[[weather: blizzard]]` on its own line when the story needs other weather, until the next day's, or `[[weather: blizzard | 2d]]` to keep it up to a week, and it is told when the weather changed overnight. A background named like the scene's plus a kind, such as `cafe-rain`, `cafe-snow`, `cafe-storm`, `cafe-fog`, `cafe-wind` or `cafe-cloud`, is shown in that weather; at night `cafe-night` wins. The Forge adds weather only when the idea brings up weather, climate or seasons. A card's own `weather` variable is not touched.

  ```
  "world_weather": { "climate": "mountain", "keep": 60, "start": "light snow" }
  "world_events": [{ "id": "pass", "offer": "auto", "when": { "weather": ["blizzard"] },
    "script": "The blizzard closes the mountain pass." }]
  ```
- **Places and travel** (`world_places`): *Start at* (`start`), and each place has an `id` (under More), a *Name*, a *Description*, optional *Open hours* (`hours`; `"16:00-02:00"` runs past midnight) and *Open on* (`days`). A row of hours can have its own *Days*, written `{ "hours": "08:00-20:00", "days": ["Saturday", "Sunday"] }`; a row without them follows *Open on*. A place also takes a *Background* (`background`) that shows when you arrive, *When closed* (`closed_text`), and *Travel time to* other places (`travel`, else the row's *Travel time*, `default_travel`). A closed place can still be entered; the AI is told it's closed.

  ```
  "world_places": { "start": "home", "places": [
    { "id": "home", "name": "Home", "travel": { "cafe": 10 } },
    { "id": "cafe", "name": "The café", "hours": "09:00-18:00", "closed_text": "The chairs are up." },
    { "id": "gym", "name": "The gym", "hours": [
      { "hours": "05:00-23:00", "days": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"] },
      { "hours": "08:00-20:00", "days": ["Saturday", "Sunday"] }] }] }
  ```
- **Character schedules** (`world_npcs`): where each character is by day and hour, as *Routine* rows of *Days*, *Hours* and *At* (`days`, `hours`, `place`), the first that fits winning, then *Otherwise at* (`default`), else away. Only the characters at your place are in the scene. A group member's own card can carry its routine as `world_routine`.

  ```
  "world_npcs": [{ "name": "Mara", "default": "home", "routine": [
    { "days": ["Saturday", "Sunday"], "hours": "10:00-16:00", "place": "park" },
    { "hours": "09:00-18:00", "place": "cafe" }] }]
  ```
- **Relationships** (`relationships`): up to six named *Meters* (`meters`), each with a range (*Lowest* and *Highest*, `min` and `max`), *Starts at* (`start`), *Most per reply* (`per_turn`, the most the AI may move it in one reply), an *Icon* and *Levels* (`levels`) with names. *Characters* (`characters`) lists who has them; left out, it's the card's own character. *Notice* (`toast`) picks notices on a level change (the default), on every change, or `"off"`.

  ```
  "relationships": { "characters": ["Mara"], "meters": [{ "id": "affection", "max": 100,
    "per_turn": 3, "levels": [{ "at": 20, "label": "Friend" }, { "at": 50, "label": "Close" }] }] }
  ```
- **Gifts** (`gifts`): items from the inventory list (`items`), each with *How each one feels* (`reactions`): who `loves`, `likes`, `dislikes` or `hates` it, else the *Reaction when not set* (`default`); and *Meter changes* (`effects`), the change each reaction makes. Giving takes the item out of the inventory and tells the AI to play the reaction. Something has to fill the inventory first, such as a choice with `| set inventory += rose`; on a Game Mode card, `"inventory": "game"` gives from the sheet's inventory instead. *Getting it* (`get`) fills it for you: pick *How the player gets it* (`verb`: `buy`, `pick_up` or `accept`) and the action bar offers the gift while the player holds none, at the places in *Where to get it* (`where`, only while the place is open) and while someone in *Who has it* (`who`) is in the scene. Leave both empty to offer it anywhere. Its *Choice text* (`label`) is sent as the player's turn; blank, it is the verb and the name, such as Buy rose.

  ```
  "gifts": { "items": [{ "id": "rose", "reactions": { "Mara": "loves" },
    "get": { "verb": "buy", "where": ["florist"], "label": "Buy a red rose" } }], "default": "likes" }
  ```
- **Dates and events** (`world_events`): scenes with a *What happens* (`script`) for the AI, *Offered* (`offer`) as a choice (`"choice"`, the default, with its *Choice text*, `label`) or happening on their own (`"auto"`) when every *When* (`when`) rule holds: place, weekdays, periods, a time window, a day range, a condition. An automatic one whose time a wait or a trip skips past still happens, told as having happened meanwhile. Once by default; unchecking *Can happen only once* (`"once": false`) allows one a day (without the clock, a chosen one can come back each reply, an automatic one once each time its rules come true again). *Then set* (`set`, under More) changes variables when it happens.

  ```
  "world_events": [{ "id": "sunset", "title": "Sunset walk", "label": "Ask to watch the sunset",
    "when": { "periods": ["evening"], "if": "rel_mara_affection >= 40" },
    "script": "The two of them watch the sun go down.", "minutes": 30 }]
  ```
- **Diary** (`diary`): `true`, or settings for *Written by* (`writer`), *Page title* (`title`) and *Length* (`words`). When a reply crosses midnight, a diary page for the day that ended is added to that reply and, unless `"lore": false`, filed in the chat's lorebook. Needs the clock.
- **Texting between scenes** (`texting`): `true` for the chat's characters, or a *Contacts* list (`contacts`), with *Minutes per message* (`minutes_per_message`) and *Messages per conversation* (`max_messages`). Someone in the scene can't be texted. A texted character knows what the lorebooks say about them, the scenes their own card was in, and earlier texts with you, never the rest of the story;*Remember scenes they are named in* (`named_scenes`) also counts every scene a reply names them in, for a narrator card whose characters live in lorebooks.
- **Map** (`world_map`): pictures from the card's own images, with pins at percent positions that point to a place or to another map. Easiest to build in its form, the pin editor.
- **Endings** (`endings`): a *Deadline* (`deadline`) day and time (no time: the start of that day), a list of *Endings* (`list`) with an *Only if* condition each (`if`; the first that holds wins), *If none holds* (`fallback`), and *Ends the story as soon as its condition holds* (`"early": true`). The AI is asked to write the epilogue.

  ```
  "endings": { "deadline": { "day": 7, "time": "21:00" }, "fallback": "goodbye", "list": [
    { "id": "together", "title": "Together", "if": "rel_mara_affection >= 60", "text": "Mara asks {{user}} to stay." },
    { "id": "goodbye", "title": "Goodbye at the station", "text": "{{user}} leaves on the last train." }] }
  ```
- **Achievements** (`achievements`): up to 50, each with an `id`, a `title` and an optional `description`. The AI unlocks one with `[[achievement: first_kiss]]`, a choice with `| set world_achieve = first_kiss`, and an *Unlocks when* condition (`if`) unlocks it by itself once it holds. *Hidden until unlocked* (`"hidden": true`) lists it as ??? until found, and the AI is told only its *Hint* (`hint`). They count on the trophy beside the endings; one found stays found in every chat with the card, and the chat that found it has `world_ach_first_kiss` for conditions.

  ```
  "achievements": [{ "id": "first_kiss", "title": "First Kiss", "description": "Share a kiss with Mara." },
    { "id": "night_owl", "title": "Night Owl", "description": "Still awake at 3 AM.", "hidden": true }]
  ```
- **Unlockable gallery** (`gallery`): the card's **Pictures** become a collection. Each unlocks the first time a reply shows it, and the gallery button (*2/5*) lists them, locked ones as ???. A picture found stays found in every chat with the card. `true`, or *Pictures unlock* at *All from the start* (`{ "unlock": "all" }`) to open them all from the start; *Pictures* (`names`) picks which pictures it holds, in order. An ending's or achievement's `image` unlocks with it.
- **Outfits** (`outfits`): which set of the card's expression sprites the character wears, for sprites named in sets such as `swimsuit/joy` (a feeling missing from the set falls back to the plain sprite). The AI changes it with `[[outfit: swimsuit]]` (`[[outfit: default]]` goes back), a choice with `| set world_outfit = swimsuit`, and *At a place* (`by_place`) or *At a time of day* (`by_period`) put one on when you arrive somewhere or the time of day turns; *Usual outfit* (`default`) is worn otherwise.

  ```
  "outfits": { "default": "casual", "by_place": { "beach": "swimsuit" }, "by_period": { "night": "pajamas" } }
  ```
- **Emoji reactions** (`reactions`): one emoji you put on the newest reply, which the character is told about on its next turn (see Reactions). Its row under Play has Default (follow the Chat Display setting), On and Always off.
- **Story and See buttons** (`composer_modes`): `true` shows both in any chat, `false` hides them even in Game Mode, or `{ "modes": ["see"], "see_text": "*Glances around.*" }` for one of them and the line an empty See sends (*See with nothing typed*). Its row in Game features, under Play, has Default (Game Mode and visual novel chats only), On and Always off.

#### What the AI writes

The AI moves the world with directives, each on a line of its own, which the app applies and never shows. The app teaches it the ones the card's features use:

```
[[time: +2h]]              also +90m, +1d, next morning, next day, 07:00, Saturday 08:00
[[rel: Mara affection +2 | she liked the joke]]
[[go: cafe]]
```

- Without `[[time:]]`, the first reply to each of your messages moves the clock by `per_turn`; a Continue or the next group member's reply adds nothing. One reply can't skip more than `max_jump`; when it asked for more, its next reply is told how far the clock really moved and what time it is. `[[time:]]` and `[[go:]]` also count at the end of a line of story.
- A weekday (`Saturday 08:00`, `next Saturday`) goes to its next such time. With calendar dates, `[[time:]]` also takes a date (`1969-08-17 14:00`, `August 17 2 PM`; without a year, the next one) and long stretches (`+2w`, `+3mo`, `+4y`, counted by the calendar: August 31 plus a month is September 30). The clock never goes back: a date already past is ignored.
- With calendar dates, `[[plan:]]` takes a date (`August 20`, `1969-08-20 evening`), and `every week`, `every month` or `every year` in the when makes it repeat: `[[plan: March 2 every year | Mara's birthday]]`. A repeating plan can start on a past date (a birth date), so its count is the years since. Without dates, plans repeat every week only.
- `[[rel:]]` needs a sign on its number and is capped at the meter's `per_turn`. The name can be left out on a single-character card.
- A `[[background:]]` that names a place moves you there too, and travel adds its minutes to the clock.
- The AI can't set the world's variables itself: a reply's `[[set:]]` of a `world_` or `rel_` variable is ignored. Your clicks can.

#### Each greeting can start somewhere else

The same lines at the top of a greeting set where and when the chat begins, so alternate greetings can open at different times and places. They apply as soon as that greeting shows: no time passes, nothing on the way fires, and the first reply carries on from there. Three arrivals:

```
Greeting 1: no lines, so it starts at the clock's start (7:20 AM, the main field)

Greeting 2:
[[time: 09:15]]
[[go: hurd_road]]

Greeting 3:
[[time: 06:55]]
[[go: barnyard]]
[[weather: fog]]
[[set: met_farmer = yes]]
```

A clock time is on the start day, even an earlier one; `day 3 09:15` picks another day, and with calendar dates a date works (`1969-08-16 09:15`). `+2h` or `next morning` count from the card's start. `[[go:]]` adds no travel time, `[[weather:]]` holds until the next day's weather, and `[[set:]]` sets your own variables. The lines are hidden in the chat, and the AI reads the start from the World block rather than from them. Paging through the greetings in a new chat switches the start with them; once anything follows the greeting, the world keeps running from where it is.

#### Buttons that ask the world for something

A choice makes a request by setting one of these, and the next reply carries it out:

```
[[choice: Sleep until morning | set world_wait = next morning]]
[[choice: Wait here | set world_wait = +1h]]
[[choice: Walk to the café | set world_go = cafe]]
```

`world_wait` takes the `[[time:]]` forms (`0` means no time passes, and a weekday works too) and wins over the reply's own, skipping up to 7 days (10 years with calendar dates) whatever `max_jump` says. On a skip of a week or less, the beats it crosses all happen in order (each daily one once per day); a plan on the day the clock lands on gets its notice, and the plans it passed are told to the AI in one line. An automatic event whose time the skip passes still happens once; a choice event is only offered while its conditions hold, so one whose `days` window falls inside the skip is missed. A longer skip, which only calendar dates allow, is told as one line instead (*About 4 years passed, from ... to ...*), and the AI is asked to sum up those years before going on; the dated and yearly beats in it still happen in order (the first five are named, the rest counted), the daily, weekday and monthly ones are skipped, and the plans it passed are listed in one line. `world_go` a place; `world_event` an event id; `world_gift` an item and a person, `rose:Mara`. The app also builds four menus to put in a reply or the card's action bar: `[[menu: world-travel]]` (every other place with its travel time), `[[menu: world-gifts]]` (each held item for each person), `[[menu: world-get]]` (each gift the player can get here and now) and `[[menu: world-events]]` (the events available now). Travel, events and getting gifts join the action bar by themselves; write the menu line in the bar only to choose where they sit. If two waits such as `+1h` are asked for before the next reply (several players in one round), the longer one stands; a set time such as `next morning` replaces a pending wait. Texting's minutes count as time already spent, so the next reply's own time still moves the clock.

#### Gating content on the world

The world is plain chat variables, so the conditions you already use read it: `world_day`, `world_time`, `world_period`, `world_weekday`, with calendar dates `world_date`, `world_year` and `world_month`, `world_place` (a place id), `world_here` (who is at your place), `world_ending`, and `rel_mara_affection` with its level in `rel_mara_affection_level` (names are lowercased, spaces become `_`).

```
[[choice: Tell Mara about the letter | if rel_mara_affection_level == Close | hide]]
[[choice: Ask her to dance | if rel_mara_affection >= 40 && world_place == pier && world_period == evening]]
[[choice: Wave Mara over | if world_here has Mara]]
{{if world_period == night}}The street is empty.{{else}}The street is busy.{{/if}}
```

- **Lorebook entries** take the same `{{if}}` condition, without the braces, in **Only while this condition holds** under the entry's Scope: `rel_mara_affection >= 40 && world_here == cafe`. Constant plus a condition is lore that appears only in that state; keywords plus a condition need both.
- **Numbers for thresholds, levels for names.** `>=` on a level label compares alphabetically, not by rank. Below the first level there is no label, so `== Friend` is false.
- **Two dialects.** A choice's `== night` ignores case and has `has` for a list item; in `{{if}}` and a lorebook condition `==` matches case exactly, and there is no `has`: use `contains`, which matches any part of the text. In `{{if}}` a plain name reads the variable unless a macro has that name (`char`, `user`, …); write `.world_place` to be sure.
- **Greetings rewrite themselves.** A greeting's macros are read against the current variables, so one gated on the time or a meter changes as they do. Use alternate greetings instead.

> **Tip:** Build the story from what the player does: let choices set `world_go` and `world_wait`, and gate the scenes that matter on meters and places, rather than asking the AI to remember where everyone is.
