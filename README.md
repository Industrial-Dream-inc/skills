# BunCho skills

Skills for AI agents (Claude Code, Codex and other agents that read `SKILL.md`) that make
Japanese stories, manga, vertical short videos and real-city 3D with [BunCho](https://bun-cho.work/developers).
Every generation shows a DREAM estimate first and is paid from the user's BunCho account.

```sh
npx skills add Industrial-Dream-inc/skills
```

| Skill | What it does |
|---|---|
| `buncho` | Use the `buncho` CLI: estimate first, `--max-dream`, wait for jobs, export files |
| `buncho-novel-to-manga` | Story or novel → lettered manga (4-koma, pages, webtoon) |
| `buncho-manga-to-short` | Manga script → vertical short video |
| `buncho-series` | Keep characters and settings fixed across episodes |
| `buncho-manga` | Story → lettered manga pages, 4-koma or webtoon; redraw one panel |
| `buncho-4koma` | Four-panel comic strip (起承転結) |
| `buncho-webtoon` | Vertical-scroll webtoon, one episode (or several chapters) at a time |
| `buncho-short-drama` | Script → vertical short drama (9:16 mp4), staged render |
| `buncho-story-bible` | Story bible, contradiction / foreshadowing check, "what changes if" |
| `buncho-character-consistency` | Same faces, clothes and names across episodes and videos |
| `buncho-3d-city` | Real Japanese city block as 3D (splat + collision mesh) |
| `buncho-3d-model` | 3D model (GLB / STL / OBJ) from a line or an image (MCP only) |
| `buncho-ad-design` | Banner / flyer / poster drafts, background render, export (MCP only) |
| `buncho-thumbnail` | Video or article thumbnail: three directions, then an editable draft (MCP only) |
| `buncho-game-asset` | 3D props and city scenes for a game engine (MCP only) |
| `buncho-promo-video` | App, product or event promo: storyboard video from a short script |
| `buncho-recipe-youtube-shorts` | Recipe: a list of topics → checked Shorts drafts, with a DREAM limit (MCP only) |
| `buncho-recipe-manga-episode` | Recipe: one manga or webtoon episode, from outline to checked pages (MCP only) |
| `buncho-recipe-short-drama` | Recipe: a vertical short drama for a channel or client (MCP only) |
| `buncho-recipe-game-trailer` | Recipe: a game trailer from real gameplay plus story cuts (MCP only) |

Every skill works through the BunCho MCP server (`https://bun-cho.work/mcp`) and,
except those marked MCP only, also through the `buncho` CLI.

The recipes describe a whole job: steps, how to work out the cost, and what to check before you
hand it over. They do not promise views, sales or income.

## n8n workflows

Two workflows to import into [n8n](https://n8n.io) (tested on n8n 2.50.24 against a mock of the API).
Both ask for an estimate first, stop above the limit you set, and save a private draft.

| File | What it does |
|---|---|
| [`n8n/rss-to-4koma-draft.json`](n8n/rss-to-4koma-draft.json) | A new item in your own RSS feed → four-panel comic draft |
| [`n8n/table-to-vertical-video-draft.json`](n8n/table-to-vertical-video-draft.json) | A table row you marked `ready` → 9:16 video draft |

They use an API key from <https://bun-cho.work/developers?utm_source=github&utm_medium=readme&utm_campaign=n8n>, saved in n8n as a Bearer Auth credential.

## ClawHub

```sh
npm i -g clawhub
clawhub login                       # GitHub sign-in
for d in skills/*/; do clawhub skill publish "$d" --slug "$(basename "$d")" --changelog "Initial release"; done
```

## Claude Code plugin

```text
/plugin marketplace add Industrial-Dream-inc/skills
/plugin install buncho@buncho
```

The plugin adds these skills and the BunCho MCP server (`https://bun-cho.work/mcp`, OAuth).

## Gemini CLI extension

```sh
gemini extensions install https://github.com/Industrial-Dream-inc/skills
```

The extension adds these skills and the BunCho MCP server. Sign in with `/mcp auth buncho`.

## CLI

```sh
npx @ai_buncho/cli login --no-browser   # sign in once; you pick this connection's monthly DREAM limit
npx @ai_buncho/cli cost manga --story story.md --format webtoon
```

Pricing and limits: <https://bun-cho.work/developers/pricing.json>

日本語: AI エージェントから BunCho の小説・漫画・縦型動画・街の 3D を作るための Skills です。
作る前に必ず見積もりを出し、払うのは人です。

## License

The skill files and manifests in this repository are under the [MIT License](LICENSE). The BunCho service, its name and its logo are not covered.
