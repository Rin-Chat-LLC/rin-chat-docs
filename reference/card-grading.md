# How character cards are graded

Source: https://rin.chat/card-grading/

This is the Markdown copy of the card grading rubric, for AI models and tools. Use it to check a card before it is graded; write cards with https://rin.chat/card-format.md.

Cards on aicharactercards.com get a letter grade from S to F, and Rin Chat can grade a card on your own machine with the same rules and the same scale, so its grade predicts the site's. This page publishes those rules: what counts as a serious issue, what counts as a smaller one, what earns extra credit, how the score is worked out, and the reasoning behind every choice.

The grade answers one question: does this card work in roleplay? It is not a measure of taste, and it never scores content.

Writing a card from scratch? Start with [The AICC card format guide](https://rin.chat/card-format/)

## What gets graded

Both graders read a card the way SillyTavern lays it out, as seven fields: `name`, `description`, `personality`, `scenario`, `first_mes`, `mes_example` and `alternate_greetings`. A native AICC card is folded into those fields first, exactly as a SillyTavern export folds it: `appearance` joins the description, behavior rules and speech style join the personality, and background joins the scenario. The [format guide](https://rin.chat/card-format#compat) shows the mapping.

Nothing else is scored. The system prompt, post-history instructions, depth prompt, lorebook, generators, regex scripts, images and metadata do not raise or lower a grade. Rin Chat shows whether a card has a system prompt, post-history instructions or a lorebook beside the grade, for information only.

The judge is a language model, and it never picks a number. It reports issues from a fixed list, and code turns that list into the score, so every point gained or lost traces back to a named issue. On [aicharactercards.com](https://aicharactercards.com/) the model is GLM 4.7. In Rin Chat it is the model you choose.

## How a card is judged

1. **The model names what kind of card it is:** one character, a fixed cast of several, a narrator who voices whoever the scene needs, a world to explore, or a game or tool with rules to run.
2. **It says who the card is built for,** in one sentence: what the card delivers and to whom, for example a slow-burn story with a reluctant mentor. The card is judged against that goal, not against an ideal card. A bleak card is not marked down for being bleak, and a light comedy is not marked down for being light.
3. **It reports only clear problems,** and only from the list below. Each finding is one sentence that names the field and quotes or points to the exact place. A finding that does not say where it is gets dropped.
4. **Code adds what it can measure:** the length of the opening, the size of the card, the size of the text sent on every turn, and whether there is example dialogue.
5. **Code works out the score** from the findings, as shown under [the score](https://rin.chat/card-grading/#scale).

## The issue list

### Must fix: serious issues

| Issue | What it means |
| --- | --- |
| Nothing to play from | For one character: no personality, look or voice. For a cast: the characters are not told apart. For a narrator: no setting, premise or voice. For a world: no places, rules or factions. For a game: no rules or loop to run. |
| The opening cannot start a roleplay | The first message is empty or a few words, is meta text or instructions to the user, or is a backstory or summary with no present scene. Code also flags any first message under about 12 tokens. |
| Speaks for the user | The greetings heavily decide what the user does, says or feels. See [user agency](https://rin.chat/card-grading/#agency). |
| Too thin | The card as a whole has too little to play from. Code also flags a card under about 130 tokens across description, personality, scenario and first message. One short or empty field never counts on its own. |
| Stuffed | Everything crammed into one field in a way that hurts use, such as the opening message written inside the description. |
| Incoherent | The character or premise contradicts itself across fields. |
| No example dialogue | Measured by code. Applies to character, cast and narrator cards; a world or game card does not need examples. |
| Bloated | Measured by code: the description, personality and scenario together come to more than about 6,000 tokens. |

An opening that puts the character in a present scene, even with a single line, is never the serious version. If the scene gives the user nothing to answer, that is a generic opening, a smaller issue. On a game card, a weak opening is always the smaller issue.

### Worth improving: smaller issues

| Issue | What it means |
| --- | --- |
| Typos | Spelling or grammar errors. Costs more when they recur throughout the card. |
| Broken formatting | Broken roleplay markdown, such as an unclosed `*` or mixed action and dialogue marks. |
| Misplaced | Information clearly in the wrong field. |
| No `<START>` tags | Example dialogue exists but its exchanges are not separated with `<START>`. |
| Generic opening | The opening is in a scene but gives the user nothing specific to answer, or the situation could open any card. |
| Mild user agency | One or two small moments of acting for the user. Not counted when the heavy version is already reported. |
| Weak examples | Example dialogue that does not show the voice: one line, narration only, or acting for the user. |
| Long | Measured by code: the description, personality and scenario together come to between about 3,000 and 6,000 tokens. |

### What works: extra credit

| Strength | Up to | What earns it |
| --- | --- | --- |
| Varied greetings | 6 | Alternate greetings that open genuinely different situations. |
| Strong examples | 5 | Example dialogue that teaches the character's voice and reactions. |
| Real choices | 4 | Hooks and choices for the user that change where the story goes. |
| Fresh concept | 3 | A concept or angle that genuinely stands out. Most cards get none. |

### Never marked down

- Whitespace, blank lines or indentation.
- The choice of format, whether prose, W++, PList or lists, as long as it is readable and consistent.
- The point of view or tense of the opening, unless it acts for the user.
- Content rating, themes or ethics.
- An empty personality or scenario field when that information lives in another field.
- Having no alternate greetings.
- Length, except through the measured rules above.

## The score

The score is out of 100. The number of serious issues sets the letter's range; smaller issues and extra credit move the score inside it. An opening that cannot start a roleplay, or a card with nothing to play from, counts as two serious issues, because the card cannot start at all.

| Serious issues | Score | Letter |
| --- | --- | --- |
| None | 85, minus smaller issues, plus extra credit; never below 80 | A, or S at 90 and up |
| One | 79, minus smaller issues; extra credit can win back points lost but not pass 79; never below 60 | B |
| Two | 59, minus smaller issues, the same way; never below 30 | C or D |
| Three | 29 at most | F |
| Four or more | The ceiling drops 5 points for each one past three | F |

- Each smaller issue costs 2 points; typos that recur throughout cost 3. Each kind counts once, however many times it appears.
- Extra credit adds at most 16 points in all.
- So a card with no serious issues is an A, each serious one drops a letter, and only a clean card can reach S, by earning more extra credit than its smaller issues cost.

| Grade | Score | Meaning |
| --- | --- | --- |
| S | 90 and up | Follows every convention and adds something extra: varied greetings, strong examples, a fresh concept or real choices. |
| A | 80 to 89 | Follows the conventions with no serious issues. Ready to play. |
| B | 60 to 79 | One serious issue, often missing example dialogue or a thin card. Usually still plays fine. |
| C | 40 to 59 | Two serious issues, or an opening that does not start a scene. |
| D | 30 to 39 | Two serious issues plus several smaller ones. |
| F | Below 30 | Three or more serious issues. Expect to fix it before playing. |

> **B is the Verified Creator bar** On aicharactercards.com, B or better is the grade the Verified Creator program counts. A B card has at most one serious issue and usually plays fine; fixing that issue is what lifts it to A.

## Card size

Permanent tokens are the card text sent to the model on every turn of a chat: the description, personality and scenario, as the grader sees them. Because a native card is folded first, appearance, behavior rules, speech style and background all count toward this figure. The greetings and example dialogue do not.

| Measured (estimated tokens) | Result |
| --- | --- |
| Permanent text up to about 3,000 | Nothing |
| Permanent text over about 3,000, up to 6,000 | A smaller issue (Long) |
| Permanent text over about 6,000 | A serious issue (Bloated) |
| First message under about 12 | A serious issue: the opening cannot start a roleplay |
| Description, personality, scenario and first message together under about 130 | A serious issue: too thin |

Both graders measure these in code, the same way, so the model never judges length. The estimate counts about four characters of English text per token, and one per Chinese, Japanese or Korean character.

## User agency (puppeteering)

A card puppeteers when it writes the user's part for them. Both graders judge this in the first message and the alternate greetings only. Example dialogue is exempt from this rule, because it writes `{{user}}` turns by design, though examples that act for the user can still count as weak examples. `{{user}}`, second-person 'you' and the user's persona all count as the same person.

The test is grammatical: who performs the action or has the feeling? When the user is the **subject** acting, speaking, deciding, thinking or feeling, that is puppeteering. When the user is the **object** of someone else's action, is being placed in the scene, or is told what they see or hear, it is not. When in doubt, the verdict is no puppeteering.

**Counts as puppeteering:**

> "You take her hand and follow her inside."
> "You nod." / "you say"
> "You blush" / "you can't help but smile"
> "{{user}} decides to stay."
> A `{{user}}:` line of dialogue in the greeting.
> Ending the greeting with the user having already replied.

**Does not count:**

> "She pulls you into the shadows."
> "The guard shoves you aside."
> "You find yourself at the edge of the market."
> "You step into the tavern." (an opening frame)
> "You hear music drifting from upstairs."
> "What do you think?" she asks.

| Verdict | What it looks like | Counts as |
| --- | --- | --- |
| Mild | One or two small instances, such as a single emotional reaction ('you blush'). | A smaller issue |
| Heavy | The greetings heavily decide the user's actions, words or feelings. | A serious issue |

## Why the rubric works this way

### Issues, not category scores

Asking a model for a number out of 20 invites drift: the same card lands a few points apart from run to run, and nobody can say where the points went. Asking it for named problems, each pointing at a place in the card, gives a result you can check and act on. Code then does the arithmetic the same way every time.

### Judged against its own goal

A grim survival card and a light comedy succeed at different things. Naming who a card is built for first keeps the grader from marking a card down for being what its author meant it to be.

### Serious issues set the letter

A card that cannot start, has nothing to play from, or writes the user's part fails in play no matter how polished the rest is. Letting a serious issue cost a whole letter means good prose cannot average its way past a broken card. Smaller issues and extra credit only move a card within its letter, and an opening that cannot start counts double because nothing else on the card matters until it does.

### Format and brevity are free

W++, PList and plain prose all work, and a short field that does its job costs nothing. A lean card leaves more room in the context for the conversation itself. What does harm is information in the wrong place: a backstory in the personality reads as a trait, and an opening inside the description gets copied into replies.

### The grade is content-neutral

SFW or NSFW, gentle or dark, ethical or not: none of it is scored. A grade answers whether a card works for roleplay, and a dark card can be as well made as a wholesome one. Mixing taste or moderation into the number would make it mean two things at once and be useful for neither. Site rules are enforced by a separate moderation process, not by the grade.

### Puppeteering is penalized

The opening message is the first and most direct example of a reply that the model sees, and models imitate it. A greeting that writes what the user does or feels teaches the model that writing the user's turn is part of the job, and it will keep doing it. That takes the one thing roleplay depends on away from the user. Scene-setting stays allowed because placing the user somewhere is how an opening works.

### Example dialogue matters

Examples are how a model learns how a character talks and reacts. Without them it falls back on a generic voice. That is why missing examples are a serious issue for characters, casts and narrators, and why strong ones earn extra credit.

### Size matters

Permanent text is paid for on every reply, for the whole length of the chat. A bloated card fills context that the conversation needs, so the chat forgets its own history sooner, and a few key traits buried among thousands of words get less weight. The limits are generous on purpose: a large card is a smaller issue, and only a very large one is serious. Situational detail belongs in a lorebook, where it costs tokens only when the scene needs it.

### Extra credit only for what adds play

Varied greetings make one card replayable, strong examples teach the voice, and real choices give the user a hand in the story. None of these are required, so leaving them out costs nothing, but a card that does them well is better to play, and S is reserved for that.

## Where the two graders differ

Rin Chat uses the site's grader rule for rule: the same issue list, the same measurements and the same arithmetic. The differences are in which model judges and what you get around the grade.

|  | aicharactercards.com | Rin Chat |
| --- | --- | --- |
| Grading model | GLM 4.7 | The model you pick in Settings, Card Forge, Card grading; a note says so when it is not GLM 4.7 |
| Issue list, measurements and score | As described on this page | The same |
| What you see | Who the card is built for, then Must fix, Worth improving and What works, each a one-sentence note, and a short paragraph | The same lists, each finding with a Fix that rewrites the field it points at, or asks in the chat when it covers the whole card |
| Free checks | None | The Grade button shows what code can measure without calling a model, plus a note when the same passage is pasted into several fields; that note is never scored |
| Grades kept | Saved with the card | Kept only while the app is open |

## Limits of a grade

- **It is model-judged.** The score is worked out in code, but which issues get reported is the model's call. Different models report differently, and the same model can report differently on two runs. A grade from another model in Rin Chat is a prediction of the site's GLM 4.7 grade, not a copy of it.
- **The measured rules are steady.** A first message that is too short, a card that is too thin, oversized permanent text or missing examples are found by code, so they show up every time, whichever model grades.
- **It measures whether a card works in roleplay,** not whether you will like the character. A B card you love is still a card you love.
- **Writing to the rubric reads flat.** A card tuned to tick boxes tends to lose the voice that makes people want to talk to it. Write for play first; the rubric mostly rewards what good play needs anyway.

### Getting a grade

- On **aicharactercards.com**, cards published there are graded by the site.
- In **Rin Chat**, use the award button in Card Forge, or Tools, Grade card in the card editor. Persona cards have no grade.

## How to raise your grade

- Write a first message that puts the character in a present scene and gives the user something specific to answer.
- Add example dialogue that shows how the character talks and reacts, with each exchange starting with `<START>`.
- Give the model enough to play from: who the character is, how they act and talk, and the situation. Any format works.
- Read every greeting for the user as the subject. Rewrite any line where they act, speak, decide or feel.
- Put each piece of information in the field it belongs in, and make sure the fields agree with each other.
- Keep the description, personality and scenario under about 3,000 tokens together. Move places, factions and side characters into lorebook entries.
- For S: add alternate greetings that open different situations, give the user real choices, and proofread.
- Grade it in Rin Chat, fix the findings it lists, and grade again.
