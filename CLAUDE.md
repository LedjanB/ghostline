# Ghostline — GameMaker V5 (current branch)

**Branch:** `gamemaker-v5`  
**Engine:** GameMaker / GML; **Art workflow:** PixelLab (via Claude MCP when connected/approved)  
**Role:** Claude Code = developer; ChatGPT = external creative director/reviewer; user = final creative owner.

## Read these FIRST, in this order
1. `docs/production/GHOSTLINE_V5_CANON.md` — CURRENT STORY AND GAMEPLAY design baseline.
2. `docs/production/GAMEMAKER_PIXELAB_EXECUTION.md` — migration/tooling contracts, production gates, art rules, testing.
3. `docs/production/CLAUDE_FIRST_TASK.md` — the **only authorized active development task** until reviewed.

**Priority:** New V5 docs override this repository's previous Phaser/runner `docs/design-v6.md`, `docs/story-full.md`, older `docs/owner-notes.md`, `docs/claude-next-task.md`, old `CLAUDE.md` versions, legacy tests, and old 8-world boss mechanics wherever they conflict. The old files remain reference material only; do not delete them in the first step.

## Creative locks
- Hero: Milo, **13** in the current narrative, restrained emotional characterization. **DO NOT REDESIGN MILO'S APPROVED ART** without an explicit new creative decision.
- Boo: **small round ghost**, janitor cap, keys, lantern; never depict him as a generic human janitor ghost. Approved art reference images are in `assets/reference/`.
- Ghostline: light sanctuary **creates cast shadow danger when connected**; thread to Bed 7; 3:33; six-chapter down-into-Vigil mystery; no combat, shop, score, ammo, weapon pickups, random jumpscares, or auto-run loop.
- The intro is a **3–4-minute non-playable cinematic**; no user control until Boo says **RUN**.
- The climax requires Milo to **choose to move back toward Boo**, not an automatic cutscene.
- PC-first controls and 640×360 logical art reference, with actual GameMaker camera/frame sizing verified at runtime.

## Code boundaries
- **Do not edit `main` or `v6-runner`.** `gamemaker-v5` is isolated from the old running Phaser game.
- The repo contains legacy Phaser files under `src/`, `vendor/`, `tests/`, etc.; these are not the new runtime. Keep them untouched while building the native project.
- Search for an existing native GameMaker project before scaffolding `gamemaker/Ghostline/`. GameMaker native projects use `.yyp`, `.yy`, and GML sources; adapt to any actual newer project given to you.
- Don't alter old GitHub workflow files to trigger Claude/PixelLab: the existing workflow is for Phaser, Playwright and `v6-runner` only.
- Never assume an execution environment includes GameMaker, Igor, credentials, PixelLab MCP, rendering, or permissions. Verify. Distinguish source created vs project compiled vs scene playtested.

## PixelLab
- Official hosted MCP: `https://api.pixellab.ai/mcp`, documentation `https://api.pixellab.ai/mcp/docs`. Check `claude mcp list` or equivalent in your own environment.
- Use reference-guided generation only **after** gameplay Gate 0. Avoid spending credits without authorization. No secrets in repo.
- Reference images: `assets/reference/milo-approved-concept.png`, `milo-turnaround-reference.png`, `milo-faces-reference.png`, `milo-game-size-reference.png`, `ward4-approved-2026-11-09.png`, `Ghostline_Ward4_Corridor_Concept_01.png`.
- Do not replace accepted sprites/concepts with unrelated output; check 1× in-engine readability.

## Working practice
- ONE bounded task per implementation run. First task: `docs/production/CLAUDE_FIRST_TASK.md`. Prove the lamp/shadow/Boo choice in a native graybox room.
- Write concise `docs/production/REVIEW_PACKET.md`: DONE / CHECKED / NOT CHECKED / BLOCKED / DESIGN QUESTION / NEXT, actual images or recording if possible.
- ChatGPT review is **not an automatically connected tool** in this repo. The owner relays a review packet to ChatGPT or separately provisions explicit integration. Never say ChatGPT approved something without receiving a real decision.
- Do not skip blind human playtesting gate before producing Chapter 2.
