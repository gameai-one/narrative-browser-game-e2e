---
name: narrative-browser-game-e2e
description: Build a complete short 2D narrative browser game end to end. Use when Codex is asked to make a visual novel, story game, interactive fiction browser game, narrative adventure, clue-based dialogue game, or similar small playable web game with authored story truth, generated or selected visual assets, deterministic runtime hooks, browser verification, and an exact playable/complete delivery boundary.
---

# Narrative Browser Game E2E

## Overview

Scope: This is a specialized skill for small 2D narrative browser games. Example demos can illustrate the workflow, but they are not dependencies.

Deliver the actual playable browser game, not a landing page or proposal. The target shape is a compact 2D narrative game: explicit story data, generated or selected visuals, a readable browser UI, deterministic hooks, and acceptance evidence that says exactly what is proven.

Prefer a small complete chapter over a broad unfinished premise. A strong default scope is 3 to 5 scenes, 4 to 8 clues or state changes, 2 to 4 endings, and a 5 to 15 minute play session.

## Product Shape

Create these product surfaces early, then keep the runtime aligned to them:

- `PROJECT_MEMORY.md`: durable project memory for accepted scope, producer approvals, selected direction, completed stages, open risks, and current delivery boundary.
- `GAME_SHAPE.md`: title, player fantasy, target session length, scene list, verbs, core loop, non-goals.
- `STORY_CONTRACT.md`: canonical scenes, characters, clues, flags, state schema, endings, allowed and forbidden story facts.
- `story/story_surface.js` or `story/story_surface.json`: the data consumed by the runtime: scene text, dialogue, choices, clue effects, ending text, and route requirements.
- `VISUAL_ASSET_CONTRACT.md`: art direction, required backgrounds, portraits, props, UI textures, negative prompts, and visual-drift rules.
- `assets/asset_manifest.json`: every visual asset mapped to an existing scene, character, prop, or UI id.
- `assets/visual_selection.json`: which candidate assets are selected for this playable build and what boundary that selection has.
- `assets/RECEIPTS.md` and per-asset receipt JSON files: prompt, file path, intended use, mapped story ids, visual claim, and story boundary.
- `game/`: the shipped browser runtime: `index.html`, CSS, app code, and local assets.
- `ACCEPTANCE_CHECKLIST.md`: evidence-tiered acceptance items.
- `FINAL_DELIVERY_REPORT.md`: run command, URL, file map, review report, evidence tiers, known gaps, and the exact delivery boundary.

Do not hide authored story truth in UI labels, CSS, screenshots, asset prompts, tests, or debug helpers. The runtime may place and transform story data, but the story source must remain the place a future agent reads to understand the game.

## E2E Workflow

### 1. Freeze A Small Game

If the user gives only a theme, choose a compact shape. Write `PROJECT_MEMORY.md`, `GAME_SHAPE.md`, and `STORY_CONTRACT.md` before implementation.

Use this default pattern unless the user asks for something else:

```text
place or situation -> 3 scenes -> 6 inspectable clues -> one central tension -> 3 endings
```

Keep the first chapter self-contained. Avoid real-time action, vague "feel" mechanics, sprawling inventory puzzles, large lore bibles, or endings that cannot be checked from exported state.

Record the producer approval state in `PROJECT_MEMORY.md`. If the user has approved the shape, say so. If Codex is proceeding autonomously from a broad request, mark the shape as `producer-draft` until the final delivery report.

### 2. Author The Story Source

Create a data-driven story surface. It should include:

- `initialState`: scene, visited scenes, clues, flags, route, ending.
- `scenes`: title, setting text, inspect actions, talk actions, optional variants gated by state.
- `choices`: ending or route choices with requirements.
- `endings`: title and ending text for each route.
- `runtimeText`: small player-facing helper text used by the UI.

Prefer plain objects or JSON over hardcoded branching in UI code. The app should consume the story source and apply deterministic state transitions.

### 3. Build The Greybox Runtime First

Use plain HTML/CSS/JS unless the repo already has a framework or the user requests one. The first running build should be text-complete and state-complete before visual polish.

Required runtime hooks:

```js
window.getState()       // JSON-safe story state: scene, visited, clues, flags, route, ending
window.__events         // append-only event list with state snapshots
window.api.reset()
window.api.moveTo(sceneId)
window.api.inspect(clueId)
window.api.talk(talkId)
window.api.choose(choiceId)
window.api.runRoute(routeId)
window.api.runAllRoutes()
```

Also add stable `data-testid` selectors for the shell, scene title, dialogue, choices, clue list, route status, ending panel, and debug drawer. Hide debug by default, but make state/events inspectable.

### 4. Create And Bind Visual Assets

Use generated, supplied, or safe existing bitmap assets. A narrative game should ship with visible backgrounds and, when relevant, character portraits or prop art.

For every generated or selected asset, create a receipt:

```json
{
  "asset_id": "",
  "file_path": "",
  "prompt": "",
  "negative_prompt": "",
  "intended_use": "",
  "story_ids": [],
  "visual_claim": "",
  "story_delivery_boundary": "",
  "status": "candidate"
}
```

Reject or regenerate assets that introduce story facts not present in `STORY_CONTRACT.md`: readable contradictory text, extra named characters, weapons, police/court framing, romance implication, supernatural elements, destroyed locations, or any other unintended ontology. Record the accepted visual set as producer-approved only in `visual_selection.json` and `PROJECT_MEMORY.md`.

Bind selected assets only through `asset_manifest.json` and `visual_selection.json`. UI code should not be the only place where scene-to-image or character-to-portrait mapping exists.

### 5. Integrate The Playable UI

Build the first screen as the game itself. For visual-novel or ADV-style games, use:

- full-bleed background;
- portrait or focal subject layer;
- readable bottom dialogue panel;
- compact scene/clue/record rail;
- choices only when actionable;
- responsive layout for desktop and mobile;
- hidden debug drawer for state/events.

Do not show internal asset ids, manifest paths, debug strings, or acceptance wording to the player. Keep them in the debug drawer or reports.

### 6. Verify In Browser

Serve over HTTP for acceptance:

```bash
python3 -m http.server 8123
```

Open the game URL, check console/page errors, and verify hooks. Use Playwright or the available browser tool when possible.

Minimum browser checks:

```js
window.getState()
window.__events
window.api.runRoute("<ending-id>")
window.api.runAllRoutes()
```

Take screenshots only as visual evidence. A screenshot alone does not prove story correctness, route coverage, or console cleanliness.

### 7. Polish For Player-Facing Readability

After route coverage works, do a focused presentation pass:

- remove greybox/debug language from the player surface;
- make dialogue and choices readable over images;
- keep important subjects visible under responsive cropping;
- make endings feel distinct;
- preserve all deterministic hooks after UI polish;
- verify no new visible text or image detail changes story meaning.

### 8. Ship With A Review Report

Create `FINAL_DELIVERY_REPORT.md` with:

- exact run command and local URL;
- files created or changed;
- accepted visual set and asset boundary;
- route ids and ending ids proven;
- acceptance table with evidence tier per item;
- known limitations;
- producer approval state;
- exact delivery boundary, such as:

```text
Complete within delivery boundary: short chapter demo, local HTTP, single-browser smoke,
three deterministic ending routes, selected demo visuals bound, no console
errors observed in the checked browser window.
Not proven: cross-browser, mobile-perfect, performance, accessibility review,
commercial art lock, future-regression-free behavior.
```

## Evidence Tiers

Use exact tiers. Do not claim above the tier actually checked.

- `L1 source`: files, contracts, manifests, and code can be reviewed.
- `L2 hook/script`: runtime state transitions pass through deterministic hooks without relying on visual inspection.
- `L3 browser smoke`: the HTTP-served game renders, hooks respond, and no blocking console/page/request errors appear in the checked browser.
- `L4 route/play coverage`: every declared ending route is driven end to end in browser or Playwright with state/event evidence.
- `L5 visual binding/drift`: selected assets are bound in runtime and reviewed against the story contract for no unintended story facts.

Only call the game `playable` after at least L3 plus at least one successful route. Only call a chapter `complete` after the checklist items for story, routes, visuals, browser smoke, hooks, and delivery boundary are all met at their target tiers.

## Acceptance Checklist

Adapt this checklist to the game:

| ID | Item | Target |
|---|---|---|
| A01 | Declared scene nodes exist in story source. | L1 |
| A02 | Declared clues/actions exist in story state. | L1 |
| A03 | Choices and actions update explicit state. | L2 |
| A04 | At least one earlier action changes later dialogue, action, or route availability. | L2 |
| A05 | All declared endings are reachable. | L4 |
| A06 | Asset manifest maps selected/generated assets to story ids. | L1 |
| A07 | Visual review finds no asset-introduced story facts. | L5 |
| A08 | HTTP browser smoke has no blocking console/page/request errors. | L3 |
| A09 | `window.getState()` exports required fields. | L2 |
| A10 | `window.__events` logs scene, inspect, talk, choice, and ending transitions. | L2 |
| A11 | `window.api` scripts each ending route. | L4 |
| A12 | Final report states the exact delivery boundary and non-proven boundary. | L1 |

## Failure And Repair Rules

- If the story expands beyond the first chapter, shrink back to a complete small chapter.
- If UI code starts authoring story facts, move those facts into the story source or remove them.
- If an image adds story meaning, reject/regenerate it or update the story contract before use.
- If routes cannot be scripted, do not claim route coverage.
- If the browser target cannot be opened, report an observability gap instead of claiming L3/L4.
- If asset generation is unavailable, ship only if the user accepts placeholders or supplied assets; label the visual boundary clearly.
- If the game feels rough but the shape is coherent, finish the deterministic path first, then polish readability.
