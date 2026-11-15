# GHOSTLINE — GAMEMAKER + PIXELLAB + CLAUDE EXECUTION PLAN
**15 November 2026 · Applies to `gamemaker-v5` only.**
Read **`docs/production/GHOSTLINE_V5_CANON.md`** before starting any implementation. Existing Phaser runner remains a legacy reference, **not the engine of record**.

## Team / tool contracts
| Role | Responsibility | Does NOT do |
|---|---|---|
| Project owner | Approves gameplay experience, art changes, story, spending, production gates | Manually babysit every code edit |
| ChatGPT | Creative director, script/encounter reviewer, QA gate decisions | Claim to be connected to Claude automatically |
| Claude Code | Technical lead and implementer; create GML/GameMaker assets, test builds, produce review packets; call PixelLab MCP if available | Rewrite the canon, silently rework approved Milo, invent playtest results |
| GameMaker | The **only new production runtime**, source in a native .yyp/GML project | Assume Phaser HTML prototype is engine-ready |
| PixelLab | Source-controlled 2D art generation/editing via MCP using approved style references | Change canon, consume unapproved credits, generate all new assets before mechanical tests |

**Communication reality:** Claude and ChatGPT do not have an automatic direct review bridge in this repository. Claude records a concise **REVIEW PACKET** in `docs/production/REVIEW_PACKET.md` with questions, videos/screenshots, gameplay decisions, and a proposed next task. The user can bring it to ChatGPT for creative review; review feedback becomes a new, bounded task. Do not pretend asynchronous inter-agent collaboration exists.

## Repository / migration rules
1. **`main` and `v6-runner` are frozen for this migration.** This branch (`gamemaker-v5`) is the migration branch. Do not force-push or modify existing automations without separate authorization.
2. Existing `CLAUDE.md` on this branch is replaced with GameMaker-specific instructions. Historical `src/`, `vendor/`, `prototypes/` and Phaser tests are **legacy reference only**; do not delete them as the first migration step.
3. Before creating anything, inventory the branch and any supplied GameMaker project. The repository currently contains **no `.yyp`, `.yy` or `.gml` assets**; if a later-supplied GameMaker project exists, adopt it instead of creating an unrelated second project.
4. New native source belongs under `gamemaker/Ghostline/` (e.g. `gamemaker/Ghostline/Ghostline.yyp`) **unless an existing native project is provided**. Document any deviation.
5. Avoid broad mechanical ports of `src/runner.js`. Translate V5 rules into small GML systems and GameMaker rooms; do not reuse Phaser chases, weapons, eight-world economy or boss HP.
6. One bounded milestone per work run. Preserve a clean Git diff and submit evidence of actual tests. Keep creative work reviewable.
7. The old `.github/workflows/ghostline-claude-task.yml` only triggers on **`v6-runner`** changes and only includes npm/Playwright tooling. It is **not a GameMaker compiler** and is **not configured for PixelLab MCP**. Do not assume it runs new tasks or proves a `.yyp` is valid.

## Tool verification — first actions
- **GameMaker:** Identify the actual installed IDE/runtime/version and available platform exports. `.yyp` is the project source. Build using GameMaker IDE or the **Igor** CLI *only if installed/configured with an authorized license/access key*. Do not invent successful compile/test logs. Official documentation: https://manual.gamemaker.io/monthly/en/Settings/Building_via_Command_Line.htm
- **PixelLab:** Check availability of the configured MCP connection *inside Claude's own execution environment*. Its official hosted MCP URL is `https://api.pixellab.ai/mcp`. PixelLab docs: https://www.pixellab.ai/mcp and https://api.pixellab.ai/mcp/docs. If not set up, report BLOCKED; user configures their own credential privately. Do not paste an access token into prompts, source, logs, or screenshots.
- **Claude PixelLab MCP example (in a secure user-controlled terminal):**
  `claude mcp add pixellab https://api.pixellab.ai/mcp -t http -H "Authorization: Bearer YOUR_SECRET"`
  Do not execute with a placeholder or commit a real token. Avoid generating art if usage charges/credits are unclear; ask owner approval for spending.
- **Git:** Work only in `gamemaker-v5` or an isolated feature branch off it. GameMaker advises **saving and closing the project before external Git pulls/checkout/merge** to avoid conflicting project metadata: https://gamemaker.io/en/help/articles/setting-up-and-using-source-control

## Production architecture — simple, observable, reversible
**Rendering:** 2D side-on at a logical camera resolution around **640×360** where appropriate for the existing reference art; confirm scaling and gameplay sprite readability in actual engine. Integer scaling and nearest-neighbor sampling for pixel art; no blur. Camera and background concept references need not share 1:1 scene geometry.

**Prototype rooms and systems (names are suggestions, adapt to actual GameMaker version):**
- `rm_mechanics_lab`: 1 screen test level, left entry, lamp A, obstacle/trolley, a door, lamp B, a parking point C for Boo, exit. Show two graph states with understandable consequences.
- `obj_milo`: predictable walking, collisions, state/animation hooks, action focus and origin anchored at feet. Placeholder art in Gate 0; imported approved sprite later.
- `obj_boo`: follows in traversal, can park at authored socket C, lantern radius emits a safe pool; not targetable by enemy.
- `obj_lamp`: fixture ID, on/off, authored pool shape (circle/rectangle/polygon as appropriate), authored cast-route edges and debug visualization.
- `obj_shadow_controller` / GML `struct`: route nodes/edges, active connections from outer dark to specific corridors, recompute on lamp/Boo placement. Graph state must be **independent from renderer brightness**.
- `obj_stretch_dummy`: traverses only active connected route, with visible pre-threat warning; never spawns in isolated dark.
- `obj_keeper`: safe room/checkpoint, resets test encounter **without erasing solved progress**.
- `obj_interaction` or shared `scr_focus_target`: highlights the currently selected Act target, with an explicit priority/selection method when Boo and door overlap.
- `obj_debug_overlay`: togglable route connectivity and light-pool core display, not final art.

**First implementation principle:** Build mechanics with authored rectangles/segments or graph edges; do **not** spend the first milestone on ray casting, real-time polygon clipping, shader shadow geometry, general-purpose pathfinding or enemy AI. *Rendering may feel physically believable, but truth comes from the authored graph.*

**Data contract example (conceptual, not paste-ready GML):**
```text
Lamp { id, enabled, safe_pool_region, cast_route_ids[], switches_edges[] }
Route { id, connected_to_dark, traversal_segments[], visual_edge_hint }
Boo { mode: FOLLOW | PARKED | RAISED, position, lantern_pool }
Hunter { state: INACTIVE | TELEGRAPH | TRAVERSE | RETREAT, route_id }
Checkpoint { id, solved_flags[], lit_lamps[], found_clues[] }
```
Compute reachability after state changes, render matching visual hints, and prevent hunter entry into the safe core. Gate 0 can simulate only one active branch and still validate the decision.

## PixelLab art production protocol (after mechanics approval)
**Source-of-truth references (inspect visually before generating):**
- `assets/reference/milo-approved-concept.png`
- `assets/reference/milo-turnaround-reference.png`
- `assets/reference/milo-faces-reference.png`
- `assets/reference/milo-game-size-reference.png`
- `assets/reference/ward4-approved-2026-11-09.png`
- `assets/reference/Ghostline_Ward4_Corridor_Concept_01.png`

**Unbreakable constraint:** no Milo redesign, no generic AI anime replacement, no Boo-as-old-human replacement. **Milo remains 13 in the V5 story.** The *visual discrepancy* between older approved art and age is a later explicit creative-review decision; do not resolve it by guessing. Boo is a small round ghost with cap, key ring and lantern.

**First art set, only after Gate 0 works:** two lamp states (off, on), bedside table, trolley/linen cart, curtain, an authored cast-shadow accent/edge, and one keeper lamp. Refine to approved Ward 4 palette and lighting; do not request 50 illustrations or a complete environment in one generation.

**Generation guidance:**
1. Use **image/reference guided edits** of already approved art where permitted, rather than unconstrained text-to-image redrawing. Keep each asset as a named, versioned revision with provenance (prompt, tool/params, PixelLab asset ID, generated file).
2. Output transparent-background PNGs for props/sprites, consistent canvas sizing, a known foot origin / pivot and intended render scale. Pixel edges crisp, nearest-neighbor, coherent cluster shapes and controlled palette. Beware blurry upscaled fake pixel art and accidental alpha halos.
3. For character animation, start from **existing approved direction sprites** and extend only small actions when required. PixelLab supports reference-driven animation and sprite sheets, but frames still require an in-engine alignment/identity check. See https://www.pixellab.ai/docs/tools/animation-to-animation and https://www.pixellab.ai/docs/ways-to-use-pixellab
4. Export spritesheets or individual frames, keep raw source/export alongside optimized production PNGs, and test **at actual gameplay size in GameMaker**, not just zoomed into art sheets.
5. Before approval, do contact sheets (reference vs candidate at 1× and zoom), side-on placement over the approved Ward 4 plate, and a <20 s in-engine clip with actual camera, collision, and lighting.
6. Do not swap the perspective establishing corridor painting into a flat side-scroller and call it a level. Create an authored side-on collision set with matching palette/composition.

## Plan and review gates
**Gate 0 — Prove the interesting decision (CURRENT TASK):** graybox light sanctuary vs connected shadow road; lamp A can protect Milo while opening an enemy approach; Boo park at C disconnects it; the player can cross. Show a route-debug toggle. Provide short *actual GameMaker runtime* recording and a report of tests performed. If the engine cannot build, deliver only accurately labeled unverified project source + blocker.

**Gate 1 — Opening animatic:** storyboard the non-playable 3–4-minute scene using approved art and audio placeholders. No player control until **RUN**; avoid 4 minutes of static slides. Review pacing in a playable viewer before expensive animation.

**Gate 2 — Linen Room + Matron graybox:** fixed lamp timing and readable route changes. Two safe teaching examples then the first stalking event. No randomized puzzle hunts.

**Gate 3 — Ward 4 playable slice:** all core verbs, penlight, thread, reliable reset/checkpoints, Boo interactions; one complete 18–25-minute run; consistent collision and atmosphere.

**Gate 4 — Blind tests (five outsiders):** reach end 4/5, understand route-down 4/5, explain shadow tradeoff 4/5, recognize path before second use 4/5; no unexplained Act wrong-target and no ordinary retry losing >60 seconds.

**Gate 5 — Additional chapters:** reuse the same rules; change authored situations and emotional stakes. Do not implement six chapters at once.

## Acceptance evidence template
```md
# REVIEW PACKET — YYYY-MM-DD
Branch/commit:
Native GameMaker project path:
Engine/runtime and PixelLab MCP status:
DONE: precise paths and behavior
CHECKED: exact manual/automated tests, actual results, recording/frames
NOT CHECKED: exact limitations
DESIGN REVIEW: one decision + evidence, no vague 10-page manifesto
BLOCKED: environment/license/credit/unknown data
NEXT: one bounded task; do not automatically commence
```
**Never claim** PixelLab generated an asset, GameMaker compiled, testers tried the game, ChatGPT reviewed a build, or Claude pushed an artifact unless that event actually occurred.
