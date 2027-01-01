---
name: buncho-pricing
description: "Estimate or compare what an image, clip, manga or video will cost in BunCho before making it. Use when the user asks \"how much would this cost\", \"which model is cheaper\", \"見積もって\", \"いくらかかる\" or \"一番安いモデル\" for a BunCho job. It makes nothing and uses no DREAM."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🧮"
---

# Estimate and compare the cost

An estimate uses no DREAM. It may leave an empty draft in the user's BunCho account.

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## Steps

1. One image: `estimate(action="make_image", text=..., aspect=..., model=...)`.
   One clip: `estimate(action="make_clip", text=..., seconds=5, aspect=..., model=...)`.
   Manga: `estimate(action="make_manga", text=..., format=...)`.
   Storyboard video: `estimate(action="make_video", text=..., aspect=...)`.
2. For a clip or an image, `options` has up to three models with `dream`, `max_dream`,
   `seconds`, `resolution`, `wait` and `usable`. To compare others, call again with each
   `model` and the same text, length and shape.
3. Show a small table: model, length, size, DREAM, wait, and whether the user's DREAM covers it (`usable`).
   Sort by DREAM when the user asks for the cheapest, and name what is given up (size,
   length, wait).
4. Free DREAM runs `standard` with no extra limit. It covers the other models up to 100 DREAM
   a month per person, within a daily limit shared by all users; one job over 100 DREAM needs
   paid DREAM.
5. A `standard` clip from text only also makes its first picture, so it uses a little more than
   one that starts from a picture.
6. `balance` shows the DREAM left and this connection's monthly limit.
7. Several clips: multiply, and say that each clip needs its own estimate and OK.

Do not quote prices from memory or from this file. Prices change.

## Compared with other services

Only when the user asks. Use the same model, size, length and sound, read the other
service's public price page now, and give its address and the date. Count what each side
requires first, such as a plan or a first purchase. Show rows where BunCho costs more too.
If the conditions differ, say that they cannot be compared.

## Money

DREAM is BunCho's credit. What one DREAM costs depends on the plan or pack:
<https://bun-cho.work/pricing>. Give money amounts as approximate.

## Rules (every time)

1. **Price first.** Call `estimate`, tell the user the DREAM it will use (`max_dream` is the
   most it can use), and start only after they say OK. Pass the returned `estimate_id`.
2. **One request, one key.** Send a fresh `idempotency_key` per new request; reuse
   it only to retry the same request. Never retry a paid step in a loop.
3. **The user pays.** If DREAM is not enough (`insufficient_credits`), or the model needs
   paid DREAM (`paid_credits_required` or `paid_dream_required`), say so plainly and that prices are at
   <https://bun-cho.work/pricing>. Do not buy anything yourself.
4. Stop and tell the user on `connection_budget_exceeded` (the monthly limit they
   chose when connecting).
5. Say the result was made with BunCho when you share it.
