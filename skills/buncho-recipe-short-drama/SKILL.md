---
name: buncho-recipe-short-drama
description: "Produce a vertical short drama with BunCho for a channel or client: one-line story, cut list, cast sheet, one test piece, full video, check and delivery. Use for \"produce a vertical drama series\", \"make a short drama for my client\", \"縦型ドラマを作りたい\". Just one quick video from a text: buncho-short-drama."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🎬"
---

# A vertical short drama you can deliver

The pictures are stills with camera moves, voices and subtitles, not filmed acting. Tell the client that before you start, and show one sample.

## Connect (once)

Add the remote MCP server `https://bun-cho.work/mcp` to your client and sign in to BunCho
in the browser (OAuth). You choose this connection's monthly DREAM limit on the sign-in page.

## Steps

1. One line: who wants what, what stops them, what changes. If the line is weak, fix the line.
2. Cut list, 8-12 cuts. Cut 1: the problem is visible. Middle: one misunderstanding or secret.
   Last two: the answer, then a look or an object that holds the feeling.
3. Cast sheet: 2-3 people only; age, hair, clothes, voice. One or two places.
4. Dialogue: at most one line per cut, short enough to say in 3 seconds. Show, do not explain.
5. Show the client the one line, cut list and cast. Get a yes before using DREAM.
6. `estimate(action="make_video", text=..., aspect="9:16")` with the cast sheet at the top → OK →
   `make_video(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with `kind` `video`.
7. Check all pictures. Fix a wrong cut in BunCho Studio (`editor_url`). Then
   `make_video(stage="render", project_id, idempotency_key)`.
8. Next episode: start from the same cast sheet. Open on the question the last one left.

## Cost

Finished pieces used 129.82 to 169.26 DREAM; the one with the lunch box is 49.5 seconds long and used 133.35 (20 November 2026). BunCho's prices can change; `estimate` is the amount that applies.

Work the cost out before taking a job or planning a month:

```text
material cost = (DREAM per piece × pieces + DREAM for redos) × what the user paid per DREAM
total cost    = material cost + hours of work × hourly rate + other tools + fees of the site used
```

- DREAM per piece: take it from `estimate` for the real text, not from the samples here.
- Redos: plan for one full extra version when a client approves the work.
- Price per DREAM: on the user's own receipt or at <https://bun-cho.work/pricing>.
- Hours: time the first piece and use that. Checking and fixing count as work.

## Time

Not measured. Time your first piece from the one line to the approved mp4.

## Check before you hand it over

- Watch without sound. A new viewer can say who wants what.
- Watch with sound, eyes closed. Each voice belongs to one person and names are read correctly.
- Faces, hair and clothes are the same in every cut.
- Subtitles match the voice and stay on long enough to read.
- No real person's face or name, no existing work's characters.

Sample: <https://bun-cho.work/static/developers/drama-bento.mp4>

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
