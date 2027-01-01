---
name: buncho-recipe-manga-episode
description: "Produce one episode of a manga or webtoon with BunCho the way a small studio works: outline, character sheet, continuity check, draw, check every panel, redraw only the wrong ones. Use for \"make chapter 1 of my manga\", \"produce a webtoon episode for a client\", \"漫画を1話作って\". A single page or strip: buncho-manga."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "📗"
---

# One manga episode, from outline to checked pages

For an episode that has to match the ones before and after it, or that goes to a client.

## Connect (once)

Add the remote MCP server `https://bun-cho.work/mcp` to your client and sign in to BunCho
in the browser (OAuth). You choose this connection's monthly DREAM limit on the sign-in page.

## Steps

1. Agree in writing: format (`page` or `webtoon`), number of pages, language, who owns the
   characters, and how many rounds of changes are included.
2. Write the episode: what the hero wants, what stops them, the turn, the last panel that makes
   people want the next one. A 10-year-old should be able to retell it.
3. Character sheet: name, age, hair, eyes, clothes, one mark. Save it with
   `save_story_bible`, or make one with `story_bible` after its estimate.
4. `estimate(action="check_story", text=...)` → OK → `check_story`. Fix contradictions in the text
   now. A change in the text is cheaper than a redrawn panel.
5. Make one scene first: `estimate(action="make_manga", text=..., format="page")` → OK →
   `make_manga(estimate_id, idempotency_key)` → `job_status(project_id)`. Agree on the faces and style.
6. Make the rest the same way. Put the character sheet at the top of the text every time.
7. Wrong panel: `estimate(action="edit_panel", project_id, page, panel, instruction)` → OK → `edit_panel`.
   Do not remake the whole episode for one panel.
8. Hand over the pages and `editor_url`, with the list of panels that were redrawn.

## Cost

One page used 290.98 to 334.2 DREAM and a four-panel strip 167.04 to 172.02 DREAM (20 November 2026). BunCho's prices can change; `estimate` is the amount that applies.

Work the cost out before taking a job or planning a month:

```text
material cost = (DREAM per piece × pieces + DREAM for redos) × what the user paid per DREAM
total cost    = material cost + hours of work × hourly rate + other tools + fees of the site used
```

- DREAM per piece: take it from `estimate` for the real text, not from the samples here.
- Redos: count the panels you redrew in the first scene and use that share for the rest.
- Price per DREAM: on the user's own receipt or at <https://bun-cho.work/pricing>.
- Hours: time the first piece and use that. Checking and fixing count as work.

## Time

Not measured for a whole episode. Time the first scene, then multiply.

## Check before you hand it over

- Read only the speech balloons, in order. The story must still make sense.
- Put each character's first and last panel side by side: same hair, eyes, clothes, age.
- Look at every panel at full size: hands, cut-off faces, stray lines, wrong letters, balloon tails
  that point to the wrong person.
- Reading order is right (right to left for Japanese pages).
- Put this episode next to the last one. The colours and line style match.

## Rules (every time)

1. **Price first.** Call `estimate`, tell the user the DREAM it will use and the balance, and
   start only after they say OK. Pass the returned `estimate_id`.
2. **One request, one key.** Send a fresh `idempotency_key` per new request; reuse it only
   to retry the same request. Never retry a paid step in a loop.
3. **The user pays.** If DREAM is not enough (`insufficient_credits`), or the model needs paid
   DREAM (`paid_credits_required` or `paid_dream_required`), say so and that prices are at
   <https://bun-cho.work/pricing>. Do not buy anything yourself.
4. Stop and tell the user on `connection_budget_exceeded` (the monthly limit they chose).
5. Do not publish, upload or send the result. The user does that.
6. Promise no views, sales or income.
