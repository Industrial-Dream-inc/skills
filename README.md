# BunCho skills

Skills for AI agents (Claude Code, Codex, OpenClaw and other agents that read `SKILL.md`)
that make manga, storyboard videos, thumbnails, ad designs, 3D and story notes in your
[BunCho](https://bun-cho.work/developers) account. Each generation shows an estimate in
DREAM (BunCho's credits) first and starts after you agree.

## Install

Claude Code:

```text
/plugin marketplace add Industrial-Dream-inc/skills
/plugin install buncho@buncho
```

Other agents:

```sh
npx skills add Industrial-Dream-inc/skills
```

The Claude Code plugin also adds the BunCho MCP server (`https://bun-cho.work/mcp`). Sign
in to BunCho in the browser on first use and choose this connection's monthly DREAM limit.

## Pick a skill

| You want | Skill | Works with |
|---|---|---|
| Manga pages, 4-koma or a webtoon from a story | `buncho-manga`, `buncho-4koma`, `buncho-webtoon` | MCP, CLI |
| A novel or chapter as manga | `buncho-novel-to-manga` | CLI |
| A vertical short drama | `buncho-short-drama`, `buncho-manga-to-short` | MCP, CLI / CLI |
| A promo for an app, product or event, told in scenes | `buncho-promo-video` | MCP |
| A thumbnail or header image | `buncho-thumbnail` | MCP |
| A banner, flyer or poster | `buncho-ad-design` | MCP |
| A 3D prop, sample pictures, or a level from a real street | `buncho-game-asset` | MCP |
| A 3D model for printing | `buncho-3d-model` | MCP |
| A real Japanese city block in 3D | `buncho-3d-city` | MCP, CLI |
| A story bible or contradiction check | `buncho-story-bible` | MCP, CLI |
| The same characters across episodes | `buncho-character-consistency`, `buncho-series` | MCP, CLI / CLI |
| Everything from the terminal | `buncho` | CLI |

## Try

1. "Turn this into a 4-koma: a cat stops the alarm every morning."
2. "Draft three directions for a 16:9 thumbnail about home coffee."
3. "Make a 20-second promo storyboard for my to-do app. Here is what it does: ..."
4. "Check this chapter for contradictions."

## Cost and limits

- Generations spend DREAM from your own BunCho account. Price table:
  <https://bun-cho.work/developers/pricing.json>. A failed generation returns its DREAM.
- The agent cannot pay. If the balance is too low, it tells you how much is missing.
- Results are AI-generated. Check them before publishing. Real people's faces are not
  supported.
- 3D models are not available in the EU, the UK or South Korea.

## Data

The skills send the text, images and requests you give them to `https://bun-cho.work` only.
Pasted manuscripts are deleted after 30 days unless saved as a work. See the
[privacy policy](https://bun-cho.work/privacy). Help: <https://bun-cho.work/contact>.

## CLI

```sh
npx @ai_buncho/cli login --no-browser   # sign in once; choose this connection's monthly DREAM limit
npx @ai_buncho/cli cost manga --story story.md --format webtoon
```

## ClawHub

```sh
npm i -g clawhub
clawhub login                       # GitHub sign-in
clawhub skill publish ./skills/buncho-manga --slug buncho-manga --dry-run
```

---

## 日本語

AI エージェント (Claude Code・Codex・OpenClaw など) から、BunCho のアカウントで漫画・絵コンテ動画・
サムネイル・広告デザイン・3D・物語の設定資料を作るための Skills です。作る前に必ず DREAM の
見積もりを出し、同意してから始めます。

入れ方 (Claude Code):

```text
/plugin marketplace add Industrial-Dream-inc/skills
/plugin install buncho@buncho
```

| したいこと | Skill |
|---|---|
| 物語を漫画・4コマ・縦読みにする | `buncho-manga`・`buncho-4koma`・`buncho-webtoon`・`buncho-novel-to-manga` |
| 縦型のショートドラマ | `buncho-short-drama`・`buncho-manga-to-short` |
| アプリ・商品・催しの紹介動画 (カットごとの絵をつないだもの) | `buncho-promo-video` |
| サムネイル・見出しの画像 | `buncho-thumbnail` |
| バナー・チラシ・ポスター | `buncho-ad-design` |
| ゲームの3D小物・実在の街のステージ | `buncho-game-asset`・`buncho-3d-model`・`buncho-3d-city` |
| 設定資料・食い違いの確認 | `buncho-story-bible` |
| 話をまたいで同じキャラ | `buncho-character-consistency`・`buncho-series` |

- 生成は自分の BunCho の DREAM を使います。エージェントは支払えません。
- 結果は AI が作ったものです。公開の前に確かめてください。実在の人の顔は作れません。
- 貼り付けた原稿は、作品として保存しなければ30日で削除します。
