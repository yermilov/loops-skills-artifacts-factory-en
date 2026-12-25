# The miniapps slides (`src/slides/MiniappsSlide.tsx`)

One component, several slides. `MINIAPPS` lists the pages in reveal order, which is also the sidebar's
order. `FRAMES` turns them into frames: most pages have one, Coffee's is on a phone, Music has a second
(Spotify).

## How the run is cut

Architecture slides stand between the pages, so the run is split into several `SlideDefinition`s that
share `MiniappsFrame` and differ only in which frames they own. The cuts are found by page name
(`MOVIES_FRAME`, `HOME_FRAME`, `SLEEP_FRAME`, `MUSIC_FRAME`, `TREE_FRAME`), so:

- those five pages must stay in that order in `MINIAPPS`, or a slide gets a negative length, and Books
  must stay first, because `MiniappBirthSlide` owns frame 1;
- a new page belongs to the cut it lands in: add its line to that slide's `notes`, which are
  numbered by page (renumber the later ones), and its headline to `OWN_CLAIM` in `MiniappsFrame` (without one it reads «permanent
  artifacts»);
- a page's name is a KEY all over this file (`*_FRAME`, `FRAMES`, `BIRTHS`, `OWN_CLAIM`, `homeBirth`, the
  Movies and Music special cases). To rename any page, grep its old name, quoted and as an object key,
  and change every hit: nothing fails if you miss one, the page just loses its birth or its headline.

**To add a page:** write its component from the `Page` / `L` / `Buttons` / `Heat` parts, add one
`MINIAPPS` row, add its line to the notes. A page may carry a `tour` (Money walks its subpages by
itself).

## Pages with a birth

A page can first replay the real task it grew out of. Books' birth is a slide of its own
(`BooksBirth`); Home's plays inside its frame (`HomeBirth`, `HOME_BIRTH_MS`); Sleep, Health and Family
tree use `TaskReplay` with an entry in `BIRTHS`. The page's own clock starts where the birth ends, and
in export mode the clock is at its maximum, so the PDF shows the finished page. A replayed task keeps
its real title and dates; the notes say what was compressed.

**Family tree is the exception**: `TREE_BIRTH` has `stays: true`, so no page ever opens after the replay,
live or in the PDF: the frame is the task itself. To change what it shows, edit `TREE_BIRTH.beats`; the
`Tree` component is never rendered while `stays` is set.

## What is real on a page

Each component's header comment says what is real, what is translated or cut, and what was left out. The
notes carry the same in their «Honest about the picture» paragraph. Keep both true when you edit.

- **Explore the real page before drawing it**: its source, the live page in the owner's logged-in
  Chrome, and the skill that runs its routine. A guessed flow here was stopped by the owner, and the
  real one differed in every interesting way. No access to the product → ask, don't guess.
- **Real data only with the owner's word, per page**, and only through the privacy rule in `AGENTS.md`.
- Images are saved under `src/assets/<topic>/`, never hot-linked.

Reading the live page:

- **Read a ranking twice.** The Books order depends on scores that load after the list.
- **A page opens on the house or city the owner is in**; switch the tab, and say which one you copied.
- **A chart is data you can read**: take the points from its SVG path instead of inventing a curve.
- **A detail panel may open below the fold of the same page**, not in a dialog.
