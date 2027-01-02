# BunCho skills

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-industrial-dream-inc-skills-091bda63/badge.svg)](https://www.tensorblock.co/mcp/servers/github-industrial-dream-inc-skills-091bda63)

Make images, video clips, manga, short dramas and 3D from your AI agent, with the [BunCho](https://bun-cho.work/developers) MCP server.

```sh
npx skills add Industrial-Dream-inc/skills
```

Then add `https://bun-cho.work/mcp` to your agent and sign in ([setup per agent](#setup-per-agent)). You need a BunCho account. Every generation shows an estimate in DREAM, BunCho's credit, and starts only after you agree. You choose a monthly limit for each connection.

日本語: AI エージェントから、画像・動画・漫画・縦型ドラマ・3D を作るための Skills です。作る前に必ず DREAM の見積もりを出し、了承を得てから始めます。

## Models and DREAM

Checked on 2 January 2027. The estimate shown before each run is the amount that applies.

| Video, 5 seconds | `model` | Size | DREAM |
|---|---|---|---|
| BunCho standard | `standard` | 480p | 20 |
| MiniMax H3 Max Turbo | `minimax-h3-max-turbo` | 768p | 72.94 |
| Kling 4.5 Preview | `kling-4.5-preview-480p` | 480p | 120.34 |
| Wan 3.0 | `wan-3` | 720p | 182.32 |
| Seedance 2.6 Flash | `seedance-2.6-flash` | 720p | 186.64 |
| Kling 4.5 Preview | `kling-4.5-preview` | 1080p | 448.52 |
| Seedance 2.6 | `seedance-2.6` | 720p | 464.66 |

| One image | `model` | DREAM |
|---|---|---|
| BunCho standard | `standard` | 0.81 |
| Nano Banana 2.1 | `nano-banana-2.1` | 18.03 |
| Seedream 5.5 | `seedream-5.5` | see estimate |
| GPT Image 2.6 Flare | `gpt-image-2.6-flare` | 81.21 |

The video figures are for a clip that starts from a picture. From text only, the first picture may be added: on `standard`, 20.81 DREAM in total.

`standard` runs on any DREAM, free or paid. Free DREAM also covers the other models, up to 100 DREAM a month per person and within a daily limit shared by all users; one job over 100 DREAM needs paid DREAM. Paid DREAM is a monthly plan's DREAM or a DREAM pack; when you connect an AI app or use an API key, you can buy a pack without a monthly plan (on the website itself, packs are for plan members). What one DREAM costs: <https://bun-cho.work/pricing>. Model names belong to their owners; BunCho is not affiliated with them.

## Made with BunCho

Each was made from the text shown, on 20 November 2026.

| Four-panel manga, 169.45 DREAM | Vertical drama, 133.35 DREAM |
|---|---|
| <img src="https://bun-cho.work/static/agents/4koma-3.webp" width="260" alt="Four-panel manga about a man who keeps buying umbrellas"> | <a href="https://bun-cho.work/static/developers/drama-bento.mp4"><img src="https://bun-cho.work/static/developers/drama-bento-poster.webp" width="260" alt="Frame from a vertical drama: a woman holding a lunch box. Opens the video"></a> |
| "The forecast says rain, so he takes an umbrella. It stays sunny all day. The next day he leaves it at home and it pours. Three umbrellas stand at the door." (translated from Japanese) | "My boyfriend says he no longer needs the lunch I make. I take it as a breakup. The real reason: he wants us to eat lunch together." Click the picture to play. |

## Skills

**Images and clips**

| Skill | What it does |
|---|---|
| `buncho-image` | One image from text |
| `buncho-video` | One video clip from text |
| `buncho-image-to-video` | A photo or picture → a video clip, with an optional end picture |
| `buncho-product-video` | A product or app picture → a short clip |
| `buncho-models` | The models, and how to choose one |
| `buncho-pricing` | Estimate and compare before making anything |

**Manga, series, video in scenes, design and 3D**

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

**Recipes for a whole job** (steps, cost, checks; no promise of views, sales or income; MCP only)

| Skill | What it does |
|---|---|
| `buncho-recipe-youtube-shorts` | a list of topics → checked Shorts drafts, with a DREAM limit |
| `buncho-recipe-manga-episode` | one manga or webtoon episode, from outline to checked pages |
| `buncho-recipe-short-drama` | a vertical short drama for a channel or client |
| `buncho-recipe-game-trailer` | a game trailer from real gameplay plus story cuts |
| `buncho-recipe-product-ad` | three product ads from the seller's own photos |
| `buncho-recipe-picture-book` | a picture book in 12 spreads |

The skills in the first table and the recipes use the MCP server only. The others also work through the `buncho` CLI, except those marked MCP only.

## n8n workflows

Two workflows to import into [n8n](https://n8n.io) (tested on n8n 2.50.24 against a mock of the API).
Both ask for an estimate first, stop above the limit you set, and save a private draft.

| File | What it does |
|---|---|
| [`n8n/rss-to-4koma-draft.json`](n8n/rss-to-4koma-draft.json) | A new item in your own RSS feed → four-panel comic draft |
| [`n8n/table-to-vertical-video-draft.json`](n8n/table-to-vertical-video-draft.json) | A table row you marked `ready` → 9:16 video draft |

They use an API key from <https://bun-cho.work/developers?utm_source=github&utm_medium=readme&utm_campaign=n8n>, saved in n8n as a Bearer Auth credential.

## Setup per agent

`npx skills add` copies the skill files. The MCP server is added separately, except in the two plugins below.

### Claude Code

```text
/plugin marketplace add Industrial-Dream-inc/skills
/plugin install buncho@buncho
```

The plugin adds these skills and the BunCho MCP server. Run `/mcp` to sign in.

To add only the MCP server, without the plugin:

```sh
claude mcp add --transport http buncho https://bun-cho.work/mcp
```

Then run `/mcp` and choose **buncho** to sign in.

### Gemini CLI

```sh
gemini extensions install https://github.com/Industrial-Dream-inc/skills
```

The extension adds these skills and the MCP server. Sign in with `/mcp auth buncho`.

### Codex

```sh
npx skills add Industrial-Dream-inc/skills -a codex
codex mcp add buncho --url https://bun-cho.work/mcp
codex mcp login buncho
```

### Cursor

```sh
npx skills add Industrial-Dream-inc/skills -a cursor
```

Put this in `.cursor/mcp.json` in the project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "buncho": { "url": "https://bun-cho.work/mcp" }
  }
}
```

Open Customize, find `buncho` under the MCP servers, and sign in. Cursor reads skills from `.agents/skills/` and `.cursor/skills/`.

### OpenCode

```sh
npx skills add Industrial-Dream-inc/skills -a opencode
opencode mcp add buncho --url https://bun-cho.work/mcp
opencode mcp auth buncho
```

Add `--global` to the second command to use it in every project. OpenCode reads skills from `.opencode/skills/`, `.claude/skills/` and `.agents/skills/`.

### OpenClaw (ClawHub)

For maintainers, to publish the skills:

```sh
npm i -g clawhub
clawhub login                       # GitHub sign-in
for d in skills/*/; do clawhub skill publish "$d" --slug "$(basename "$d")" --changelog "Initial release"; done
```

## CLI

```sh
npx @ai_buncho/cli login --no-browser   # sign in once; you pick this connection's monthly DREAM limit
npx @ai_buncho/cli cost manga --story story.md --format webtoon
```

Pricing and limits: <https://bun-cho.work/developers/pricing.json>

## License

The skill files and manifests in this repository are under the [MIT License](LICENSE). The BunCho service, its name and its logo are not covered.
