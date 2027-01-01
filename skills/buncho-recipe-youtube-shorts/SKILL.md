---
name: buncho-recipe-youtube-shorts
description: "Plan and make a repeating batch of YouTube Shorts with BunCho from a list of topics (RSS, spreadsheet, notes): script, estimate, vertical mp4, check, then hand over for upload. Use for \"automate my YouTube Shorts\", \"make this week's shorts from this list\", \"ショート動画を自動で作って\". One single video: buncho-short-drama."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "▶️"
---

# YouTube Shorts from a list of topics

For a channel that posts often. Each row of the list becomes one vertical video, kept as a draft until a person has watched it.

## Connect (once)

Add the remote MCP server `https://bun-cho.work/mcp` to your client and sign in to BunCho
in the browser (OAuth). You choose this connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask for: the list (title + facts + source), the audience, pieces per week, and the most DREAM
   to use per piece and per week. Use sources the user may use; do not copy an article.
2. Write one script per row: 4-6 cuts, one thing to learn or one turn, at most one short line
   per cut. Cut 1 shows the subject, not a greeting. Keep a row that lacks facts out of the batch.
3. Show all scripts at once. Let the user strike or edit before anything is made.
4. Make **one** piece first: `estimate(action="make_video", text=..., aspect="9:16")` → OK →
   `make_video(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with `kind` `video`.
   When the pictures are ready: `make_video(stage="render", project_id, idempotency_key)`.
5. Watch it with the user. Fix the script style, then do the other rows one at a time.
   Stop when the weekly DREAM limit is reached.
6. Keep a table: row, script, `project_id`, DREAM used, checked by, status (draft / approved / dropped).
7. Hand over the mp4 and `editor_url`. The user uploads, and marks AI content where YouTube asks.

## Cost

Three finished drama pieces used 129.82 to 169.26 DREAM each (20 November 2026). BunCho's prices can change; `estimate` is the amount that applies.

Work the cost out before taking a job or planning a month:

```text
material cost = (DREAM per piece × pieces + DREAM for redos) × what the user paid per DREAM
total cost    = material cost + hours of work × hourly rate + other tools + fees of the site used
```

- DREAM per piece: take it from `estimate` for the real text, not from the samples here.
- Redos: set aside one redo in four pieces until you have your own count.
- Price per DREAM: on the user's own receipt or at <https://bun-cho.work/pricing>.
- Hours: time the first piece and use that. Checking and fixing count as work.

## Time

Not measured for a batch. Note when each job starts and ends in the table.

## Check before you hand it over

- Every fact is in the source row. Names and numbers are read aloud correctly.
- Subtitles fit, and are not hidden by the buttons at the bottom and right of the Shorts screen.
- The first second shows the subject. The last cut ends on purpose.
- It is not the same as an earlier piece: different topic, opening and pictures. YouTube does not
  pay for mass-produced or repetitive content; read its channel monetization policies.
- No real people's faces, other people's characters, or music you have no right to.

Without an agent: the n8n workflow <https://github.com/Industrial-Dream-inc/skills/tree/main/n8n> does the same from a table of scripts.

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
