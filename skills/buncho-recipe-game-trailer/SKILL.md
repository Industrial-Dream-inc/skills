---
name: buncho-recipe-game-trailer
description: "Plan a game trailer or PV for an indie game: combine the developer's own gameplay capture with story cuts made in BunCho, with an honest label on what is not gameplay. Use for \"make a trailer for my game\", \"Steam trailer plan\", \"ゲームのPVを作りたい\". A general product promo: buncho-promo-video."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🎮"
---

# A game trailer with real gameplay and made story cuts

Gameplay must be the real game, captured by the developer. BunCho makes the story cuts around it: the world, the hero, the threat.

## Connect (once)

Add the remote MCP server `https://bun-cho.work/mcp` to your client and sign in to BunCho
in the browser (OAuth). You choose this connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask for: genre, what the player does every minute, what is different, platform, release state,
   5-10 gameplay clips of 5-10 seconds, logo, and where it will be shown.
2. Plan 30-60 seconds: 0-5 s gameplay that shows the genre; then story cut, gameplay, story cut,
   gameplay; a short burst; title and "Wishlist" or the date. At least two thirds is gameplay.
3. Write only the story cuts as a script: 3-5 cuts, no text in the picture, same hero as in the game.
4. `estimate(action="make_video", text=..., aspect="16:9")` → OK → `make_video(estimate_id, idempotency_key)` →
   `job_status(project_id, kind)` with `kind` `video` → `make_video(stage="render", project_id, idempotency_key)`.
5. Edit in the user's video editor: cut on movement, game sound under the gameplay, title last.
   Put "Not actual gameplay" on story cuts that could be mistaken for the game.
6. Make a 9:16 version from the same cuts for Shorts. Do not crop away the action.

## Cost

No game trailer has been made with this recipe yet. Vertical pieces of a similar kind used 129.82 to 169.26 DREAM (20 November 2026). BunCho's prices can change; `estimate` is the amount that applies.

Work the cost out before taking a job or planning a month:

```text
material cost = (DREAM per piece × pieces + DREAM for redos) × what the user paid per DREAM
total cost    = material cost + hours of work × hourly rate + other tools + fees of the site used
```

- DREAM per piece: take it from `estimate` for the real text, not from the samples here.
- Redos: story cuts that do not look like the game are the usual reason. Plan one redo.
- Price per DREAM: on the user's own receipt or at <https://bun-cho.work/pricing>.
- Hours: time the first piece and use that. Checking and fixing count as work.

## Time

Not measured. Choosing and capturing gameplay is normally the longest part; time it separately.

## Check before you hand it over

- Someone who does not know the game can say the genre after 5 seconds with the sound off.
- Nothing is shown that the game does not have.
- The hero and the colours match the game.
- The user has the right to the music, fonts and every capture.
- The store's own rules for trailers and for AI-made material are followed. On Steam, AI-made
  content is declared in the content survey; the user fills it in.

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
