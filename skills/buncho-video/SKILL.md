---
name: buncho-video
description: "Make one video clip from text with BunCho: a site background, app or game scene, B-roll or short social clip, with a choice of model. Use when the user says \"make a video of\", \"generate a 5-second clip\", \"動画を作って\" or names a model such as Kling or Seedance for a clip from text. Starting from a photo: buncho-image-to-video. Stories and drama with several scenes: buncho-short-drama."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🎬"
---

# One video clip from text

Stories, manga, episodes with the same characters: use `buncho-manga`, `buncho-4koma`,
`buncho-webtoon`, `buncho-short-drama` or `buncho-series` instead.

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask only for what is missing: what happens, the use, shape (`16:9`, `9:16`, `1:1`), length.
2. Write the prompt: one clip is one shot. Subject and setting, one action with a start and
   an end, one camera move, light. Up to 2,000 characters; 2-4 sentences are enough.
   Example: "Thin morning fog moves slowly from right to left over a dark green forest.
   Still camera, wide view. The left third stays dark and empty."
3. `estimate(action="make_clip", text=..., seconds=5, aspect=..., model=...)`. Leave `model`
   out to compare. Show the `options` with DREAM, length and wait, and let the user choose.
   For another model, estimate again with that `model`. See `buncho-models` for the list.
4. After OK: `make_clip(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with
   `kind` `clip` every 20-30 seconds. `done` gives `video_url`; `failed` means the DREAM is returned. For `asset_pending`, wait
   about 10 seconds and call again with the same key.
5. Watch it with the user. Change one thing at a time. Another model gives a different
   clip, not a sharper copy of the draft.

## For a web page

Download the file; do not link to `video_url`, which can expire. Play it muted with a
poster, and hide it for people who reduce motion. If `ffmpeg` is available:

```sh
ffmpeg -i clip.mp4 -an -vf "scale=1280:-2" -c:v libx264 -crf 28 -pix_fmt yuv420p -movflags +faststart hero.mp4
```

## Limits

- 3-45 seconds depending on the model; `standard` makes 3-7 seconds at 480p and draws the
  first picture before it moves it. A seamless loop is not guaranteed.
- Hands, letters and fast motion often fail. No real people's faces or adult content.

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
