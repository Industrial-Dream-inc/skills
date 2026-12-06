---
name: buncho-character-consistency
description: "Keep the same characters (face, hair, clothes, names, relationships) across manga episodes, webtoons and short videos made with BunCho, using a story bible as the fixed character sheet. Use for series, sequels, or when the user says a character looks different between episodes."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "📖"
    requires:
      anyBins: [buncho, npx]
    primaryEnv: BUNCHO_API_KEY
    envVars:
      - name: BUNCHO_API_KEY
        required: false
        description: Optional BunCho API key (bk_live_...). Without it, sign in once with `buncho login` or connect the BunCho MCP server (OAuth).
---

# Same characters across episodes

## Connect (once)

- **MCP** (Claude, ChatGPT, Codex, other MCP clients): add the remote server
  `https://bun-cho.work/mcp` and sign in to BunCho in the browser (OAuth). You
  choose this connection's monthly DREAM limit on the sign-in page.
- **CLI**: `npx @ai_buncho/cli login --no-browser` (or set `BUNCHO_API_KEY`).

## Steps

1. Fix the sheet once: make or load a story bible (`buncho-story-bible`). For a
   saved work, `get_work_references(work_id)` returns its characters and
   character sheets (free).
2. For each character keep: name, age, hair (color, length, style), eyes,
   clothes, one visual mark. Do not change these between episodes unless the
   story does.
3. Make episodes from the same saved work (`work_id` + `chapter_id` /
   `chapter_ids`), not by pasting new text each time: BunCho reuses the work's
   characters.
4. Before drawing each new episode, run the continuity check (`check_story`
   after its estimate) and fix contradictions in the text first.
5. After each episode, compare faces with the previous episode side by side.
   If one panel drifts, redraw only that panel (`edit_panel` with an
   instruction such as "same face as the cover: short black hair, red scarf").
6. Short videos for the same series: write the character looks at the top of
   the script so the video keeps them.

## Rules (every time)

1. **Price first.** Call `estimate` (MCP) or `buncho cost ...` (CLI), tell the user
   the DREAM it will use, and start only after they say OK. Pass the returned
   `estimate_id` (MCP) or `--max-dream <agreed>` (CLI).
2. **One request, one key.** Send a fresh `idempotency_key` per new request; reuse
   it only to retry the same request. Never retry a paid step in a loop.
3. **The user pays.** If DREAM is not enough (`insufficient_credits`, CLI exit 2),
   tell the user how much is missing and that prices are at
   <https://bun-cho.work/pricing>. Do not buy anything yourself.
4. Stop and tell the user on `connection_budget_exceeded` (the monthly limit they
   chose when connecting).
5. Say the result was made with BunCho when you share it.
