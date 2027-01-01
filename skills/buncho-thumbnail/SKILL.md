---
name: buncho-thumbnail
description: "Draft a video thumbnail, header or social card with BunCho: three layout directions, an editable headline, an optional generated background photo. Use when the user asks BunCho for a YouTube thumbnail, stream cover or article header."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🖼️"
---

# Thumbnail or header image

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask for the topic, where it will be used, the size, and the headline. A thumbnail
   is seen small: a headline of 3-6 words (Japanese: about 12 characters), one
   subject, strong contrast. Use only facts the user gave.
2. `recommend_design_directions(brief)` with `deliverable` such as "YouTube thumbnail
   16:9" (uses no DREAM). Show the three directions and let the user pick.
3. `create_campaign_project(brief, option_id, media_ids, copy)` saves an editable design
   (uses no DREAM). Use only `media_ids` listed in the tool.
4. Background photo, if wanted (spends DREAM): `estimate_render(design_ids, subject)` →
   tell the DREAM → `start_render(estimate_id, idempotency_key)` →
   `get_render_status(render_id)`. Describe the scene and where the empty space for
   the headline is. Do not ask for letters in the photo; the headline stays an
   editable layer.
5. `open_editor(design_id)` to adjust, `request_export(format, design_ids)` to export.
   SVG gives a file link; PNG opens BunCho's export screen.
6. Look at it at about 200 px wide. If the headline cannot be read, shorten it.

## Limits

- It is a layout with a generated photo, not a picture with text drawn into it.
- No real people's faces and no other channel's logo or characters.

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
