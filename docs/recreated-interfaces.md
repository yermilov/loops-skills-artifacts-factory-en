# Recreated interfaces, sessions and clips

Read this before you draw or edit a slide that shows a real product, a terminal session, a film still,
or a clip rendered from `video/`.

## What a recreation may claim

- **The slides carry no captions.** Dates and sources are spoken, so they live in the slide's `notes`,
  which is also where a reconstruction says it is one. What is verbatim is marked in the composition's
  or component's own comment. Keep both true when you edit.
- **A replayed session may only call what the assistant HAS at that point of the story.** On the
  «assistant is ready» slides that is Claude Code, a loop and a task queue: the only API of ours is
  `/api/tasks`, and everything else is a skill, a file, a public URL or an MCP connector. Endpoints
  nobody built were invented here twice. Ask «where would it really get this?»; the answer is usually
  the better line.
- **One errand runs through the whole session, and later beats pay earlier ones off** (the photo read
  early is what compaction forgets later; the artifact slide answers what the chat answered with a wall
  of text). When you change the errand, follow it through `AssistantSessionSlide.tsx` and `improve.tsx`.
- **Read the interface off the shipped artefact, never off memory.** Strings, glyphs and colours of
  released software are still downloadable, and npm keeps every version, so take the one from the era
  the slide claims and name the version in the comment:

  ```bash
  cd "$(mktemp -d)" && npm pack @anthropic-ai/claude-code@0.2.9 && tar -xf *.tgz
  grep -o 'Do you want[^"]\{0,60\}' package/cli.mjs | sort -u
  ```

  The same works for any npm or PyPI tool, and for an MCP server it gives the real tool names.
- **A third-party phone app: ask the owner for a screenshot of their own phone** before you
  reconstruct it. A store listing is not the app.
- **A terminal is a shortened REAL session.** Read one before you write its lines. Claude Code and Codex
  have different interfaces: in `improve.tsx`, `HPane` draws the first and `CodexPane` the second.

## Reusing what is already drawn

- **A Claude Code session** reuses the engine exported from `BootstrapSlide.tsx`: `Line` (`kind: 'note'`
  is a line the CLI prints by itself), `played`, `Row`, `useClock`. `AssistantSessionSlide.tsx` is the
  worked example, with a status line and a prop beside the terminal.
- **Claude Code's look** comes from `video/src/claudeTerminal.tsx` (welcome box, `⏺` for a step, `⎿`
  for its result) and the `--cc-*` tokens in `src/design-system/tokens.css`, so a React slide and a
  rendered clip look like one program. Never re-pick those colours by eye. A session already under way
  shows no banner: it has scrolled off.
- **The assistant's web app** is `ledgerApp.tsx`; the terminal multiplexer is `Herdr` in `improve.tsx`
  (its `big` mode is for walk-throughs; staged lines there are written to fit the narrow panes).
- **An app with a dozen small type sizes** is drawn at the deck's own code / body / heading sizes and
  scaled as ONE object with CSS `zoom`, so deck-lint still sees four tiers. Its colours are the
  product's (`--jg-*`, `--hd-*`, `--map-*` in `tokens.css`); the deck's own annotations on top use the
  deck's palette, so the room can tell product from commentary. Watch for `.slide p` leaking the deck's
  colour into it, and reset it on the container.
- **deck-lint rejects a literal `•`**, terminal output included: use the pane's own bullet kinds, or
  draw the dot in CSS.

## The history clips (`video/`)

The «origins of AI agents» slides play MP4s rendered with Remotion:

```bash
cd video && npm install
npx remotion studio                                    # preview; composition ids are in src/Root.tsx
npx remotion render src/index.ts <Id> out/<Id>.mp4
cd ..                                                  # the transcode runs from the repo root
ffmpeg -y -i video/out/<Id>.mp4 -vf "scale=in_range=full:out_range=tv,format=yuv420p" \
  -c:v libx264 -profile:v high -crf 21 -color_range tv -colorspace bt709 \
  -movflags +faststart -an src/assets/history/<asset>.mp4
```

The transcode is not optional: Remotion writes full-range `yuvj420p`, which browsers refuse to play.
`<asset>` is the composition id in lower case (`GptShellSession2023` → `gptshellsession2023.mp4`).
`Prototype2024` has no asset: `MusicPrototypeSlide.tsx` plays that scene live in React.

Two slides hold clip times copied by hand: `CHAT_UI_CUT` in `history.tsx` (from `PROMPT_2_AT` in
`video/src/Chat2022.tsx`) and `CLIP_FROM` in `CopilotSlide.tsx`. After re-timing either clip, update them.

## A film still or clip

Take it off the PLAYING video in the owner's logged-in Chrome. YouTube answers yt-dlp with 403, and
working around that is bot-check circumvention, so don't; a signed-out automation browser's player dies
after a few seeks.

- Still: seek the `<video>`, draw it on a canvas, download the PNG.
- Clip: `video.captureStream()` → `MediaRecorder` → download the WebM, then cut with ffmpeg one frame
  inside each edit (`select='gt(scene,0.12)'` finds them) and encode to MP4, the only video format the
  deck preloads. Save a still of its last frame too: the PDF export needs it (`AGENTS.md`, Rules).
- Look for a true HD upload first; an upscaled SD source stays soft.
- A game trailer comes from the developer's press-kit page. Read their video policy first: Factorio's
  allows videos, not extracted assets.
- Save it under `src/assets/<topic>/`. For a third party's picture that is not in the repo yet, ask the
  owner first.
