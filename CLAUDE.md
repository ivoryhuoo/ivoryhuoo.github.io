# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Ivory's portfolio, built as a walkable 3D brick town. Each building is a section of the portfolio; walking up to one (or clicking it, or taking the taxi from the minimap) opens an HTML panel with that section's content. Stack: React 18 + TypeScript, Vite, Three.js via React Three Fiber + drei, Zustand.

## Commands

```bash
npm install
npm run dev         # Vite dev server with HMR
npm run typecheck   # tsc --noEmit
npm run build       # typecheck, then vite build to dist/
npm run preview     # serve the production build
```

There is no test suite and no linter; `npm run typecheck` is the check to run after changes. Formatting follows `.prettierrc` (single quotes, 100-column width, trailing commas).

Pushes to `main` deploy to GitHub Pages via `.github/workflows/deploy.yml` (`npm ci && npm run build`, uploads `dist/`). `vite.config.ts` sets `base: './'` so the build works on any static host; reference files in `public/` through `asset()` / `arcadeArt()` in `src/lib/assets.ts`, never with absolute `/` paths.

## Content vs. code

All site copy lives in two data files, so content edits should not touch the 3D code:

- `src/data/portfolio.ts`: welcome text, roles, projects, skills, events, clubs and community work.
- `src/data/buildings.ts`: the building registry (`BuildingId` union, name, directory text, prompt label, `status`, `origin`, `facing`, `entrance`, minimap `footprint`, taxi stop).

**Spelling: the site uses Canadian English** (colour, centre, behaviour, organize, travelled, program, etc.). Keep user-visible text and new identifiers consistent with that, e.g. `data-centre`, `CommunityCentrePanel`.

## Architecture

**Buildings are wired through parallel registries keyed by `BuildingId`.** Adding or changing a building touches several places that must agree:

1. `src/data/buildings.ts`: registry entry. Only `status: 'open'` buildings are placed in the world.
2. `src/data/roads.ts`: road graph nodes/edges for taxi stops (routing in `src/lib/routing.ts` is shortest-path over this graph).
3. `src/world/buildings/builders/<name>.ts` + `builders/index.ts` (`BUILDERS`, required for every id): pure function returning a `BrickSet`.
4. `src/world/buildings/extras/<Name>.tsx` + `extras/index.ts` (`EXTRAS`, optional): non-brick bits such as signs, animation, the plane, the crane. Mounted only after the building's brick intro finishes.
5. `src/ui/panels/<Name>Panel.tsx` + `panels/index.ts` (`PANELS`): the HTML panel shown when the building is opened.

**Brick system** (`src/world/bricks/`). A `BrickSet` is plain data (boxes, cylinders, studs, colliders) in stud units: 1 stud = 1 unit wide, brick 1.2 tall, plate 0.4. Models are authored with the front facing +z; `facing: 'north'` rotates 180°, and `src/data/placement.ts` (`toWorld`, `rectToWorld`, `entranceOf`) converts local building coordinates to the baseplate. `<BrickModel>` renders any set (studs of one colour batched into one instanced mesh) and plays the brick-by-brick build-up intro; `World.tsx` orders intros by distance from spawn. Colliders from every placed building plus scenery feed the character's collision. Scenery (`src/world/scenery/`) auto-avoids streets and building plots.

**State is split in two:**
- `src/state/useWorld.ts` (Zustand): UI-level state that React renders from: nearby/open building, zoom, riding taxi, quick view, time-of-day mode, sound.
- `src/world/player.ts` and `src/world/taxi.ts`: per-frame state (positions, heading, walk target, camera yaw, taxi route) in plain mutable objects, deliberately outside React so movement never re-renders. `rig.moved` distinguishes drags from clicks; click handlers check it.

**HTML overlay vs. canvas.** `App.tsx` renders the R3F `<Canvas>` (`src/world/World.tsx`) plus HTML overlay components from `src/ui/` (HUD, minimap, enter prompt, building panel, quick view). The canvas frameloop stops while Quick View is open.

**Quick View** (`src/ui/QuickView.tsx`) is a one-page resume. It opens when the URL hash is `#quick` (kept in sync both ways in `App.tsx`) and is forced when WebGL is unavailable, so it must stay usable without the 3D world.

Other helpers in `src/lib/`: day/night lighting maths (`daylight.ts`, follows the visitor's clock in `auto` mode), `prefersReducedMotion` (`motion.ts`, skips the intro), sound effects, building search.
