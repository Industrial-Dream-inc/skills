---
name: buncho-models
description: "List the image and video models available in BunCho and help choose one by size, length, sound, wait and DREAM. Use when the user asks \"which model should I use\", \"compare Kling and Seedance\", \"what video models are there\", \"どのモデルがいい\" or \"モデルの一覧\" for a BunCho image or clip. For the cost of one job: buncho-pricing."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🧭"
---

# Models and how to choose

For stories and manga the model is chosen inside BunCho; use those skills as they are.

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## The list

Names for the `model` field of `estimate`. Each call below is one use; the tool's own
field shows the current names.

**Video (`make_clip`)**

| `model` | Size | Length | End picture | Wait (external models: one test each, 2 January 2027) |
|---|---|---|---|---|
| `standard` | 480p | 3-7 s | no | about 2-4 minutes, longer when busy |
| `seedance-2.6-flash` | 720p | 4-30 s | yes | 4 s clip: about 1 minute |
| `seedance-2.6` | 720p | 4-30 s | yes | 4 s clip: about 4 minutes |
| `kling-4.5-preview` | 1080p | 3-45 s | yes | 3 s clip: about 6 minutes; can reach about 40 |
| `kling-4.5-preview-480p` | 480p | 3-45 s | yes | 3 s clip: about 49 minutes |

Also: `kling-4`, `minimax-h3`, `minimax-h3-max-turbo`, `wan-3`, `veo-3.1-fast`.

**Image (`make_image`)**: `standard`, `nano-banana-2.1`, `nano-banana-pro`, `seedream-5.5`,
`flux-3.1-image`, `gpt-image-2.6-flare`.

## Choose with the user

1. Ask what matters most: DREAM, wait, 1080p, length, or an end picture.
2. Lowest DREAM or first try: `standard`. It runs on any DREAM, free or paid.
3. A quick clip with a named model: `seedance-2.6-flash`.
4. 1080p or longer than 30 seconds: `kling-4.5-preview`. It always has sound, is a preview,
   and its wait varies a lot.
5. `kling-4.5-preview-480p` uses less DREAM but was the slowest in the test. Do not offer
   it as the quick option.
6. The other models run on paid DREAM. Free DREAM covers them up to 100 DREAM a month per
   person, within a daily limit shared by all users; one job over 100 DREAM needs paid DREAM.
   The estimate shows `usable`.
7. Get real numbers: `estimate(action="make_clip", text=..., seconds=5, model=...)` uses no
   DREAM and returns up to three `options`. See `buncho-pricing`.

Describe models by what the table and the estimate say. Do not rank them by quality from
memory. If the user wants a model BunCho does not have, say that it is not available.

## Limits

- No audio, music, or image editing models in these tools.
- Model names belong to their owners. BunCho is not affiliated with them.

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
