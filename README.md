# CFD lecture slides

Reveal.js slides for the Computational Fluid Dynamics course, with versioned Reveal Ink handwriting and Reveal Flashcards review plugins.

Requires Node.js 22.12 or newer:

```bash
npm install
npm start
```

Build the static site with `npm run build`; output is written to `dist/` and can be hosted from any static web server or GitHub Pages.

Open the root `course_intro.html` directly in Firefox or Chromium. Its CSS is embedded, its classic JavaScript runtime is stored in `public/deck-runtime.js`, and its figures and videos come from `public/media/`. Edit `course_intro.html` directly, including in the local Reveal editor. Run `npm run build` to copy the deck and its local assets into `dist/` for publication; this does not overwrite the editable deck. Equations use the local KaTeX renderer and fonts in `public/libs/katex/`, copied from the general slides repository, without requiring an internet connection.

## Reveal Ink

The deck pins Reveal Ink 0.3.7 in `plugin/ink/v0.3.7/`. Annotations are stored locally in the browser. Use **More → Export JSON** for a durable backup. Give every slide a stable, unique `id` so its annotations survive reordering.

To adopt a later plugin release, build it in the separate `reveal-ink` repository and run its `scripts/copy-release.mjs` script against this repository, then update the imports in `src/main.js`.

## Lecture 1 structure

`course_intro.html` contains 24 slides in six horizontal groups, with topics arranged vertically. The deck begins with the title and AI-learning guidance, followed by the CFD introduction, equations, and belt-flow example. The final slide provides 20 flashcards based on Lecture 1. Presenter notes carry explanatory prompts. Figures and videos are copied from the course repository into `public/media/`; refresh these copies when the lecture assets change.

## Reveal Flashcards

The deck pins Reveal Flashcards 0.1.2 in `plugin/flashcards/v0.1.2/`. The final **Review — Lecture 1** slide contains 20 questions and answers. Reveal an answer, then select **Again**, **Hard**, or **Good** to manage the current review session. Progress is local to the current page load; **Start again** reshuffles the cards. The review controls remain above the annotation toolbar, and long answers scroll within the card.

When changing plugin imports or configuration in `src/main.js`, run `npm run build:runtime` to regenerate `public/deck-runtime.js`, then run `npm run build`. The runtime stays an external classic script, so direct HTML opening and the editor's global `window.Reveal` integration are preserved.

## Lecture 2 structure

Open `classification.html` for transport phenomena and PDE classification. The deck contains 41 slides in eight horizontal groups (including the title); move vertically through each topic. Titled blank canvases leave room for live derivations. All 18 sketches and animations from the course's Lecture 2 are included in their dark variants, with automatically playing inline videos and explanatory presenter notes. Its annotation storage is separate from Lecture 1. Both decks are included by `npm run build`.

Lecture 2 ends with **Review — Lecture 2**, containing 20 flashcards based on `cfd-lecture/notebooks/lecture_02.py`. The review uses the same answer-reveal and Again/Hard/Good controls as Lecture 1.

## Lecture 3 structure

Open `finite_difference_foundations.html` for **Finite difference method foundations**. It contains 51 slides in 10 horizontal groups, with vertical navigation within each topic. Titled blank canvases support live derivations; all six manuscript sketches and both animations are included in their dark variants. Videos have local WebM and MP4 sources, autoplay inline, and loop without native playback controls. The deck reuses the local runtime and has separate Lecture 3 annotation storage. `npm run build` includes it in the static export. Asset provenance is recorded in `public/media/fd-slide-assets.json`.

Lecture 3 ends with **Review — Lecture 3**, containing 20 flashcards based on `cfd-lecture/notebooks/lecture_03.py`. It uses the same answer-reveal, Again/Hard/Good, and Start again workflow as Lectures 1 and 2.

## Lecture 4 structure

Open `consistency_stability_convergence.html` for **Consistency, stability, and convergence**. The deck follows the Lecture 4 manuscript from the consistency residual through Fourier stability and convergence. It uses vertical topic groups, presenter notes, all eight manuscript figures, and the upwind animation in the dark theme. The final **Review — Lecture 4** slide contains 20 flashcards. The deck has its own annotation storage and is included in the static export. Asset provenance is recorded in `public/media/csc-slide-assets.json`.

### Mobile video recovery

Safari can report zero decoded frames while playback is advancing. The player now checks time progress, coalesces pending checks, and permits only one recovery reload per video element. A rejected recovery play request restores native controls. Autoplay and looping settings are preserved. Run `node tests/mobile-media-recovery.mjs` to check recovery behavior. Rebuild the player after changing the helper (`npm run build:runtime && npm run build` for CFD; `npm run build` for ML). The ML Lecture 2 vendored player in `public/libs/reveal/6.0.2/reveal.js` must also be refreshed from `dist/reveal.js`.

Course videos use `preload="auto"` with lazy `data-src` sources. Reveal loads nearby slides (desktop view distance 3, mobile 2); distant sources remain unset. The `data-lazy-loaded` video marker also lets Reveal release child sources when a slide leaves that range. Browsers control actual buffering and may retain cached data.

## Lecture 5 structure

Open `conservation_laws.html` for **Finite difference methods for conservation laws**. Six topic groups contain handwriting canvases, eight manuscript sketches, and four animations. The final review contains ten flashcards. Asset provenance is recorded in `public/media/cl-slide-assets.json`.
