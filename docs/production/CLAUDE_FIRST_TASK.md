# CLAUDE CODE — FIRST GAME MAKER TASK (GATE 0)
**Branch: `gamemaker-v5` · Status: READY FOR MANUAL CLAUDE RUN (NOT AN AUTO-TRIGGER)**

> This is an independently reviewable, tightly scoped first task. Start by reading:
> 1. `CLAUDE.md`
> 2. `docs/production/GHOSTLINE_V5_CANON.md`
> 3. `docs/production/GAMEMAKER_PIXELAB_EXECUTION.md`
> Do **not** build the full plot, make new character art, or port the Phaser runner.

## Mission
Make the **core Ghostline idea playable in native GameMaker**: a light can save Milo but create a connected shadow road that allows the hunter toward him; moving Boo's lantern to the right position severs that route. Establish the native project and a **small mechanics laboratory**, no polish, no cinematic yet.

## Preflight (do not skip)
1. Confirm you are on `gamemaker-v5`. Report current HEAD. Leave `main`, `v6-runner`, `.github/workflows`, and the legacy runner files untouched.
2. Search repo for a native GameMaker .yyp project and any new external GameMaker project supplied to you. Use existing native project if one exists; otherwise scaffold a minimal `gamemaker/Ghostline/Ghostline.yyp`. The last GitHub inventory in the handoff found no native GameMaker files.
3. Identify whether **GameMaker IDE/Igor** is actually available in your execution environment and whether the runtime is licenced to build. If not, you may generate project source, **but clearly mark it UNBUILT / UNVERIFIED**. Do not use a Phaser browser test as substitute evidence.
4. Check PixelLab MCP availability but **do not spend credits or generate art for Gate 0**. Grayboxes are intentional. Do not ask for a token in chat, and never commit secrets.

## Scope of work
- Build a **one-room native GameMaker prototype** (camera ~640×360 logical, scale and collisions verified when runtime is available).
- Milo: left/right movement with ground collision and stable, unambiguous feet position. A simple placeholder rectangle is fine.
- Boo: small round placeholder who can be **parked at authored spot C** by a focus-marked Act key (E); its light pool remains at C. If Boo follows again, update the pool. No escort health/state.
- Lamps A and B can be toggled with the same clearly focused Act action. Show safe cores as obvious bright areas.
- One authored trolley/obstacle casts a clearly visible dark route to a larger shadow region when lamp A is on. Lamp B and Boo at C can change route connectivity; show **both the refuge and the hazard consequence**.
- A simple silhouette/threat dummy enters through the route **only when it is connected**; telegraph before travel. The dummy never traverses the safe light core. There is no random chase or procedural physics light engine.
- Add a togglable **debug overlay** to show active route nodes/edges vs inactive ones and currently safe pools.
- Make a short, meaningful success state: player repositions Boo, sees the connected route break, and reaches exit. Reset after being caught; no permanent puzzle loss.

## Test scenarios
At minimum demonstrate and report each:
1. Lamp A OFF / ON changes the authored shadow connection, and visual feedback matches graph state.
2. In the core of a bright safe pool, hunter dummy **does not enter / catch** Milo.
3. Moving Boo to C **breaks** the dangerous connection and permits safe crossing; moving him away restores the connection when appropriate.
4. Act selects the visibly focused thing when Boo, lamp or exit are close; no ambiguous simultaneous interactions.
5. A catch resets position quickly without erasing any necessary already-solved state. If not implemented in Gate 0, declare deferred instead of claiming it passes.
6. GameMaker project opens and compiles **if build tools are available**; record actual steps and errors.

## Deliverables
- Native GameMaker project source with the smallest coherent GML object/script set and one room.
- `docs/production/REVIEW_PACKET.md`: branch + commit, filenames, screenshot(s) / a short gameplay recording **from actual GameMaker runtime** if it was run, exact test results, what remains unverified, questions, and ONE next suggested task.
- Keep assets temporary and low effort. No PixelLab generation, no full intro, no new Milo designs, no 6-chapter scaffolding.
- One cohesive commit on `gamemaker-v5` or a feature branch off it, **only after** validating it does not alter main/v6-runner; if committing through a separate runner, let that runner handle its own commit.
- Stop after Gate 0. Creative review is required before Gate 1.

## Clear stop conditions
- **No installed/licensed GameMaker tooling:** do not fake working runtime; prepare valid project files where feasible, report build blocker, ask for a real project/runtime environment.
- **No PixelLab MCP:** not a blocker for graybox Gate 0; continue without it.
- **Unable to reconcile light/shadow graph with drawn cues:** stop expanding architecture; present a small failing example in review packet.
- **Ambiguous existing migration project:** do not overwrite it. Inspect and adapt or explain exact blocker.

## Acceptance for owner / ChatGPT
Can a first-time player see that a lamp creates shelter **and** a connected danger route? Can they deliberately park Boo to disconnect it? Does the behavior look consistent, not magical? If yes, Gate 0 has proven the seed of the game. If no, iterate **this room** before drafting chapters or generating art.
