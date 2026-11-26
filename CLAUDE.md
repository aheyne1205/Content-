# Back-end sorting routine

The owner only dumps raw thoughts into the Rebuild Notebook page. All sorting happens here. Keep his side dead simple.

- Page: https://claude.ai/artifact/DvufVb7XNUjkStZvAfNpNL (source `app/index.html`). Don't add features to it without being asked. It's one screen: a box, a mic, a Dump it button, then his content grouped by genre (pieces carry a Posted tick and Instagram link), with his original dumps folded away at the bottom for Edit/Delete.
- Dumps live in the page's database, collection `dumps`: `{raw, createdAt, sorted, pieces?}`. The page's sort button writes `pieces` (hooks, script, caption, hashtags, carousel, quote, story, pillar, format) and sets `sorted: true`.
- A back-end sort below does the same job from a session. When you do it, also write the `pieces` array onto the dump so he sees it on his phone.
- Each piece can carry `posted: true`, `postedAt` and `igUrl` (set by his Posted tick on the page). Never drop these when rewriting a dump's `pieces`. Before sorting, look at what's already posted and don't repeat the same angle. A fresh take on the same idea is fine; say so.
- His story and voice live in `settings/profile` (`text`). Read it before writing anything.

## When he says "sort my dumps" (or similar)

1. `ArtifactData` query `dumps` where `sorted == false`.
2. For each dump, decide for yourself what it is. Split it into 1–4 pieces, one idea each, and pick a pillar (below).
3. Write each piece to `library/<pillar>/<YYYY-MM-DD>-<short-slug>.md` using the template below.
4. Update the dump to `sorted: true` (pin `if_version`).
5. Commit and push, then tell him in a few lines what's ready to film. Lead with the strongest one.

## Pillars

`owning-it`, `pit-and-back`, `dad-from-1900km`, `training-discipline`, `philosophy`, `people-can-change`, `building-the-empire`, `leading-people`

## Genres (the type of video, one per piece, stored as `genre`)

- `Perspective`: flips how you see something
- `Thought-provoking`: makes them stop and sit with it
- `Raw story`: a real moment from his life, told straight
- `Lesson learned`: a clear takeaway to use today
- `Motivation`: fire, get up and keep going
- `Leadership`: leading yourself, a team or a family

The page groups everything by genre, so every piece needs one.

## Voice

Keep it raw, direct, first person and Australian. Keep his swearing if he swears. Reuse his own phrases. No guru-speak, no emojis, no invented facts.

Framing: make it about the internal experience, what he felt, thought and learned, so anyone going through something similar sees themselves in it. Never aim it at or blame one specific person. Generalise others ("someone", "they", "the person you're into") so men and women both relate. If a dump has a `note`, follow it.

## Safety (non-negotiable)

Anything touching suicide or self-harm: write about surviving and hope, never methods. End the caption with "If you're in a dark place right now, call Lifeline on 13 11 14. Seriously. Make the call." If a dump reads like he's in crisis *now*, stop sorting and check on him first.

## Piece template

```
# <Hook 1>
Pillar: <pillar> · Genre: <genre> · Format: <Talking head reel | Running/training reel | Carousel | Quote post> · Status: idea
Source dump: <dump id>

## Hooks
- ...
## Reel script (30–60s)
...
## Caption
... #tags
## Carousel
1. ...
## Quote card
...
## Story prompt
...
```
