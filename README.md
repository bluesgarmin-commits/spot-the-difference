# Spot the Difference — Three Storybook Scenes

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/bluesgarmin-commits/spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/bluesgarmin-commits/spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

A cozy, self-contained **spot-the-difference** browser game. Three original
storybook scenes, one recurring cat, and a handful of sneaky changes in each
picture. Tap every difference you can find — clean streaks and a fast finish
are worth real points.

## Play

Open **`game/index.html`** in any modern browser. That's it.

No build step, no server, no dependencies, no external assets, no network
requests. The artwork, CSS, and JavaScript all live in that one file, so the
game also works completely offline (about 112 KB total).

## The scenes

1. **Harbor Morning** *(warm-up, 6 differences)* — a lighthouse, a waving
   sailor, fresh fish, and a cat in a scarf. Or was she wearing a scarf?
2. **The Cat Bookshop** *(cozy & sneaky, 6 differences)* — dusk outside,
   tea inside, and at least three cats where the inventory says there
   should be two.
3. **Moonlight Festival** *(the finale, 7 differences)* — a lit Ferris
   wheel, warm popcorn, glowing mushrooms, and an owl judging your
   technique.

Every picture is original artwork drawn in code as inline SVG — no stock
photos, no copyrighted images, no image files at all.

## Features

- **Tap either picture** — generous, resolution-independent hit detection,
  with numbered ring markers that pop onto both panels when you find a
  change, and a shake + red ✕ when you miss.
- **Scoring that rewards sharp eyes** — +200 per find, streak bonuses for
  consecutive finds (up to +100 extra each), −40 per wrong tap, and a speed
  bonus of up to +480 for finishing fast.
- **Hints with a price** — 3 per scene at −100 points each. A hint gives you
  a written clue ("The owl was dressed for a party. Was.") and pulses a
  dashed ring around the hiding spot.
- **Timer, progress dots, and a finds checklist** — unfound differences show
  only a vague zone ("Down in the grass"); their names appear as you spot them.
- **Win celebration** — confetti, a 1–3 star rating based on wrong taps and
  hints, final score / time / accuracy, and one-tap next scene or replay.
  Finished scenes keep a checkmark on their tab.
- **Pause** (blurs the pictures, stops the clock — also auto-pauses when the
  tab is hidden), **restart**, and **sound on/off**. The chimes are tiny
  WebAudio tones generated in code; there are no audio files.
- **A running joke** — every find, miss, and hint has its own line of
  commentary, mostly at the cat's expense.
- **Mobile-friendly** — panels stack on phones, the score toolbar stays
  pinned while you scroll, tap targets are large, and `prefers-reduced-motion`
  is respected. Light and dark mode follow your system.
- **Keyboard shortcuts** — `H` hint, `P` pause, `R` restart.

## How it works

Each scene is one JavaScript function that returns SVG and takes a variant
flag (`"a"` = original, `"b"` = changed). The changed variant flips exactly
the differences listed in a data table — a flag vanishes, a clock jumps
several hours, a balloon escapes — so the two pictures can never drift apart
in any other way. Shared drawing helpers (the cat, bookshelves, string
lights, gulls, plants) keep the three scenes in one consistent storybook
style. Difference coordinates live in the scene's 800 × 600 viewBox, so tap
detection scales perfectly to any screen size.

## Publish it yourself (GitHub + GitHub Pages)

1. Create a new **public** repository on GitHub, e.g. `spot-the-difference`.
2. Add `index.html` and this `README.md` to the repository root —
   drag-and-drop in the GitHub web UI (**Add file → Upload files**) is fine,
   or from a terminal:

   ```bash
   git init
   git add index.html README.md
   git commit -m "Spot the Difference — three storybook scenes"
   git branch -M main
   git remote add origin https://github.com/<your-username>/spot-the-difference.git
   git push -u origin main
   ```

3. Optional but recommended, so anyone can play it in one click: in the repo
   go to **Settings → Pages**, choose **Deploy from a branch**, select
   `main` / `(root)`, and save. After a minute the game is live at
   `https://<your-username>.github.io/spot-the-difference/`.
4. Use the public repo URL (and the Pages link, if you enabled it) wherever
   a submission form asks for your source or a live demo.

## License

MIT — play it, fork it, draw a fourth scene. The cat insists on appearing
in it.
