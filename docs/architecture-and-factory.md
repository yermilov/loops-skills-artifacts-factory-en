# The architecture, factory and closing slides

Covers `src/slides/factory.tsx`, `improve.tsx`, `FactoryFloorSlide.tsx`, `EngineersFactorySlide.tsx`,
`FreeModelsSlide.tsx`, `LocalModelsSlide.tsx` and `BehindScenes.tsx`. The order they run in is
`src/slides/index.ts`.

## The architecture is ONE drawing fed by a `Scene`

`Architecture` in `factory.tsx` is a 1696×904 box with everything placed in px and every line a
hand-written SVG path. A new state of the system is a new `Scene` spread from the previous one, not new
drawing code. Inserting one mid-chain, spread the NEXT scene from it too, and then read every later scene:
a field written out there as a literal (`onServer` in `SCENE_CRON`; `wires`, `laptops`, `notes`, `badges`
in `SCENE_TWO`) replaces the inherited one, so your piece vanishes from that slide on unless you add it
there as well. Look at every later architecture slide, not only the next one.

- **It is retold in pieces, each right after the slide that motivates it.** That is why staged slides
  are CUT in two to let a scene in, not reordered: they share one frame component (`MiniappsFrame`) and
  their notes are cut at the same place.
- **Each scene names what it ADDS in `fresh`**, and the element, its lines and its labels all light up
  in mint. Keys look like `screen:<kind>`, `laptop:<name>`, `daemon`, `miniapps`, `home`, `health`,
  `services`, `apptask`, `cron`; a wire or a note joins a key with `of`. Every scene sets its own `fresh`, or the
  spread carries the previous highlight over.
- **A new scene shown before `BuildsItselfSlide` also needs an entry in `BUILD_SCENES` and one in `BUILD_TASKS`**: «It
  builds itself» plays those scenes in order, and `BUILD_TASKS[N]` is the task that builds scene N+1. So
  a scene inserted at index i needs its task at index i−1.
- A line that must be seen INSIDE the server's cloud is drawn in the second SVG, after the cloud: the
  first one sits under its fill.
- `SCENE_NOW` is parked on purpose (`SCENES_SHOWN`).
- **The owner's rulings:** no boxes or frames around things, no legend, no extra titles; the server is a
  cloud, not a circle; MCP is a connected system, not a numbered step; the queue is empty until
  something was asked; a report visibly lands in the database.
- What a scene claims is read off the real system. When a claim is a guess, say so in your report.

## Loops on slides

- **A loop task is one sentence that names a skill.** `REPAIR_LOOPS` and `MINIAPP_LOOPS` hold, per real
  series, a readable name, the real series title, the real skill, and what the skill DOES in four or
  five sentences: steps, not cautions.
- **A miniapp never inserts a task.** The user's write emits an event, and a series waiting on it wakes
  after a quiet period. `MINIAPP_LOOPS` carries each series' real `wake` rule and `SCENE_APPTASK_WOKEN`
  queues the same four: change them together, from the live series.
- **A slide that «fixes» a problem carries the verdict line, not a title**: `ww-imp ww-imp--claim` with
  `ww-asst__claim ww-asst__claim--great` and `ww-asst__verdict` («✓ fixed …»). Don't invent a new badge.

## A picture shown again under a title goes inside `.ww-self`

A titled slide forces `position: relative` on its direct children, so an absolutely placed diagram
(`.ww-arch`, `.ww-gb`) put straight into one loses its place.

## Slides written by the model they are about

`FreeModelsSlide.tsx` and `LocalModelsSlide.tsx` were written by a free and a local model. Each header
says what the model did and which lines are ours; keep that true. Fix a wrong fact, but don't tidy their
layout or wording: that they are the model's own is the slide's point.

## The two factory floors

- `FactoryFloorSlide.tsx` is the factory everyone imagines, `EngineersFactorySlide.tsx` the owner's
  answer to it. They share one world (`--tf-*` tokens, `.ww-tf…` styles), and the second imports the
  belt, figures and clock from the first, so a change there moves both.
- **No words on either**, by the owner's ruling. The genre (a factory-builder game) is borrowed; the
  drawing is ours, and nothing is copied from a game.
- When a machine breaks, only the LINE's clock stops (`lineTime`, `lineClock`); people walking and cars
  on the road stay on the real clock. The script of each is in its header comment.
- The ground is a separate SVG drawn once: its grain is a filter and must not be recomputed per frame.
- `ClassicFactorySlide.tsx` is an earlier take, kept unregistered for a rollback; it is not dead code.

## The closing film (`BehindScenes.tsx`, `behindScenesData.ts`)

A film of how the deck was made, from real prompts, real replies and real tool calls. **Nothing in its
data is written for the slide.** Allowed edits only: translation into English sentence for sentence,
markdown stripped, a reply cut at a sentence end, addresses shortened, «myclaw» for the assistant's name.
Tool calls (`steps`, `total`, `minutes`) come from the transcripts; an exchange answered without tools
has none. No title and no counter on it, by the owner's ruling. The privacy rule in `AGENTS.md` applies
to every string.

It is laid out for 16:9, where the middle of that slide is only ~800 px wide, so a wide browser window
hides an overflow. The PDF's last page shows ONE beat only, `EXPORT_BEAT`. To check any other beat, watch
it play in `bun run dev` in a window whose stage is 16:9, or point `EXPORT_BEAT` at it for one
`bun run pdf` and revert.

A beat's `page` is only the KEY of its thumbnail (`src/assets/bts/p-NN.jpg`), numbered by the deck's order
when it was made; most no longer equal the slide's position. To refresh one: `bun run pdf`, find the PDF
page P of the slide the beat's prompt produced (the export prints `N/<total> <id>` as it goes; the index in
`scripts/frames.mts` output is 0-based, so add 1), then

```bash
pdftoppm -jpeg -scale-to-x 560 -scale-to-y 315 -singlefile \
  -f P -l P dist/loops-skills-artifacts-factory-en.pdf src/assets/bts/p-NN
```

where NN is the beat's existing `page`, two digits. A new beat takes a `page` no other thumbnail uses.
