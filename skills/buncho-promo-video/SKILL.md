---
name: buncho-promo-video
description: "Make a short storyboard promo for an app, product, shop or event with BunCho: one picture per cut, joined into an mp4. Use when the user asks BunCho for a promo or intro video told in scenes."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "📣"
---

# Promo video from a script

This makes a storyboard video: one picture per cut, joined into an mp4. It is not
continuous filmed motion. Say this before you start.

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask for: what it is, who it is for, one thing to remember, what the viewer should do
   next, length and shape. Use only facts the user gave. Invent no numbers, reviews or
   prices.
2. Write 4-8 cuts: problem (1-2), what changes (2-4), how to start (1). Per cut: what
   is seen, and at most one short line.
3. `estimate(action="make_video", text=..., aspect=...)` with `aspect` `9:16`, `16:9` or
   `1:1` → tell the DREAM.
4. `make_video(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with
   `kind` `video` until the pictures are ready.
5. `make_video(stage="render", project_id, idempotency_key)` exports the mp4 (uses no
   DREAM) → `job_status` for the video URL.
6. Watch all of it. Redo a wrong cut in BunCho Studio (`editor_url`).

## Limits

- Real screens of an app are not reproduced. Add screenshots, the product name, the
  price and the URL afterwards in an editor.
- No real people's faces and no other company's logo.

## Rules (every time)

1. **Price first.** Call the estimate tool named in the steps, tell the user the DREAM
   it will use, and start only after they say OK. Pass the returned `estimate_id`, or
   `max_dream` set to the agreed amount.
2. **One request, one key.** Send a fresh `idempotency_key` per new request; reuse
   it only to retry the same request. Never retry a paid step in a loop.
3. **The user pays.** If DREAM is not enough (`insufficient_credits`, CLI exit 2),
   tell the user how much is missing and that prices are at
   <https://bun-cho.work/pricing>. Do not buy anything yourself.
4. Stop and tell the user on `connection_budget_exceeded` (the monthly limit they
   chose when connecting).
5. Say the result was made with BunCho when you share it.
