# GHOSTLINE — V5 STORY & GAMEPLAY BASELINE
**15 November 2026 | Branch: `gamemaker-v5` | Engine: GameMaker (GML) | Art workflow: PixelLab**

> **Authority:** This is the implementation-facing canonical digest of the approved *Ghostline V5 — The Night That Wouldn't End* rewrite, derived from the V4 source and subsequent creative revision. The complete 406-line V5 rewrite accompanies the handoff bundle. This digest has priority over legacy Phaser runner docs, the 8-world outline, legacy ages, and earlier combat/shop systems. It does **not** authorize redesigning Milo, Boo, or approved reference artwork.

## Creative promise
**North star:** *Your light saves you. Your shadow betrays you. Someone stays.*

**Pitch:** At 3:33, 13-year-old Milo wakes outside his body in Bed 7 of St. Mercy's closing Ward 4. A silver Ghostline connects him to home but is hooked beneath the town. His guide is Boo, a small, round ghost in a janitor's cap with keys and a lantern. They must descend through Vigil to release the anchor and relight the keeper flame. Lamps protect Milo but may cast connected shadow roads that THE STRETCH uses to reach him. The story is ultimately about a frightened boy learning to go back for someone instead of leaving first.

**Format:** 2D, side-on, cinematic exploration, authored light-and-shadow puzzles, stealth, a few short chases, environmental horror and humane, economical dialogue. **Not:** endless runner, combat arena, metroidvania power collecting, jump-scare showcase, currency shop, or mobile-first game. PC/gamepad first; phone only after the PC controls and experience work.

**Scope:** Six chapters / roughly three hours is a *long-term aspiration*, not an approved production commitment. Ship no Chapter 2 work until Ward 4 passes independent playtests. No price promise.

## Story truth, not exposition
- Milo is 13, in hospital for overnight observation after falling from a roof following a difficult phone argument with his mother. He is not being punished for fear; his flaw is emotionally leaving before conversations and people can reach him. She is coming for him.
- The Ghostline reaches Bed 7 but an anchor at the bottom of the old keeper system prevents Milo following it home. Trying to go back makes the corridor repeat and the thread go taut. The working route is **down to go home**. There is no global hidden countdown.
- Vigil is the town caught inside an unended night: Ward 4 → service floors/morgue → park → cemetery and keepers' halls → fairground → well. Keeper lamps were placed to guard against the dark; St. Mercy was built over the well.
- Tobias Boone (“Boo”) was a caring night janitor and inheritor of the keeper habit. He died during the outage trying to maintain the last light. THE STRETCH is the dark animating a **borrowed distorted shadow of Boo**, not a secret evil Boo. It echoes cap, clicking keys, and a warped tune; it ignores Boo. This is writer-only logic: **never give a villain reveal speech**.
- Boo once fixed Milo's ward window latch and left a candy by Bed 7 *that very night*. Do not invent a forgotten childhood hospital stay to force recognition. The audience forms their connection during the actual journey.
- True clocks are frozen at 3:33. A clock that audibly ticks belongs to a lie. Plant the rule in the opening, reinforce at Crowsrest, pay it off at the Fair.

## Hard gameplay rules
1. **Safe light:** A clear keeper/lamp pool makes Milo fully safe from Cold and THE STRETCH in its **core**. No surprise exception. Cold builds only in visibly marked deep-dark zones or a clearly telegraphed hunt (initial tuning around 10–12 s; recover in ~2 s in light, playtest before locking).
2. **Connected shadow roads:** Authored cast-shadow shapes are traversable by the hunter only if connected to a larger dark region or its active route. A lamp may create safety and simultaneously connect a threatening road. Shadow routes are visible, readable and telegraphed before use. No arbitrary monster materialization. Do not derive dangerousness by sampling render brightness.
3. **Boo:** Companion, not escort target. Boo follows in calm traversal. A deliberate focus-based Act interaction parks Boo's lantern or keeps it raised while moving slowly together. Boo cannot die; puzzle position, not health, is the tradeoff. Boo hums when safe and stops as threat nears. He should be gently funny only when it serves the scene.
4. **Ghostline:** A faint silver line leads toward Bed 7; tap Thread to pulse in the direction of the next keeper lamp, not solve the puzzle; hold to dim glow and move slowly for a short time. At keeper checkpoints, Look Back briefly shows Ivy, monitor, and later Milo's mother. Capture causes a fast snapback preserving solved puzzles, collected evidence and lamps.
5. **Staged hunter:** THE STRETCH is rare and legible: distant keys, pressure on a connected shadow, watch/approach/retreat beats. Penlight can briefly freeze its visible face; no damage/combat, no health bar, no random hunting while a first-time puzzle is being read.
6. **Interaction:** Move / Jump / Act / Light / Thread only. Act focus is visibly selected; tapping on a highlighted fixture/door is unambiguous, holding near Boo raises the lantern; keyboard/gamepad parity. Do not invent buttons, dodge, double-jump, teleport or skill trees.
7. **Fair retry:** No instant-death surprise, unexplained hitboxes, failure that erases minutes of puzzle progress, or forced long walkback. Safe rooms stay safe except the clearly framed, discoverably false Bed 7 trap.

## The opening (cinematic BEFORE control)
Target **3–4 minutes**, paced as film, not slideshow or exposition:
- 0:00–0:40: rain, Ward 4 final-shift notice, clock 3:32.
- 0:40–1:20: alive Milo awake in Bed 7, unanswered phone message to his mother, face-down phone, wristband, window latch.
- 1:20–2:00: Ivy says **“Your mom's on her way.”** Milo: **“…Okay.”** Looks at window.
- 2:00–2:40: living janitor's silhouette/cap, familiar keys and hum, loose latch, candy.
- 2:40–3:10: clock 3:33, ordered blackout, keys stop.
- 3:10–3:40: Milo sees his own body, hand through rail, silver thread taut, round Boo appears. **“There you are, Milo.” / “You read my wristband.” / “Sure.”**
- 3:40–4:00: stairwell shadow unfolds, hum stops, Boo says **“RUN.”** **First playable input on that word.**
- 40–55 s directed corridor escape, then a keeper lamp; failed return to Bed 7 clarifies **go down to return**.

## Six-chapter story architecture
1. **WARD 4 — The Last Night Shift** (target 22–28 min including cinematic). From first safe lamp through Ivy's dropped Penlight, the **Linen Room** and Bed 3 curtain hunt to the **Night Matron**. Linen puzzle: lamp A illuminates a refuge but creates a connected shadow behind a trolley; B lights the central gap; Boo parked by C can sever the route. Teach the consequences in safety before hunter pressure. Matron's fixed lamp-extinguishing routine can be observed once from safety; keep three beds' dangerous gaps covered; she sits and whispers **“All accounted for.”** On the stairs Boo pauses at step three.
2. **THE COLD ROOM — Unclaimed** (22–30 min). Morgue, Ansel on slab 9, UNKNOWN toe-tag, a torn ledger and missing *full recorded identity*; do not confuse it with Ansel merely saying his first name. Cold reflections and deliberate observation. Coroner accepts the correctly reconstructed file. **No chase.** Ansel: **“You leave before they can say anything. I did, too.”** Milo stays for the silence.
3. **LAMPLIGHT PARK — Go Back** (25–32 min). Abandoned park; Lila in red raincoat, 1962 disappearance, rhythmic lamp-order puzzle, one scripted Other Side shift by the faceless Lamplighter. Rope moves a hanging lamp **contextually**, not a permanent double jump. Milo reaches the exit but deliberately **returns for Lila**, using Boo's position and a still thread; rescue is central story, not a missable collectable. Park Keeper sees her and stops; optional environmental escape only if pacing needs it.
4. **CROWSREST & BONE HALLS — The Name on the Wall** (28–35 min). Agnes by Grave 400; crows and noise wake shadow threat; one authored ~45–60 s pursuit. A false hospital door's **ticking clock** tests the truth. Wall of Names ends in freshly carved **TOBIAS BOONE** and unfinished initials for Milo. Milo flees Boo, afraid of betrayal; the quiet is devastating. Three-legged dog Nub helps him find his way back. Milo returns; Boo says **“Okay. Okay. We go down.”**
5. **THE MIDNIGHT FAIR — The Bed That Waits** (~25–30 min). Beat-synchronized lamps and unsettling amusement-park music, Pell's offer of a painless false home. Copy of Bed 7 has a clock that **ticks**; learned rule lets Milo reject it; any player who misses the clue is rescued, not soft-locked. Short staged ride-collapse finale, not a health-bar boss. Milo chooses waking rather than escaping reality.
6. **THE BOTTOM — Keep the Light** (~25–35 min). Beneath the old well; St. Mercy inverted above. A memory of living Tobias, keeper pattern and Elias's Lamplighter; use **overlapping light pools** to sever shadow-route connectivity. **Do not claim a single overhead bulb abolishes all shadows.** Relight keeper flame, release thread anchor, climb home under pressure. Boo at nurse station: **“GO. I GOT THE LIGHTS.”** Milo runs two steps toward Bed 7, stops, and **player chooses to walk back toward Boo** without timer/punishment. Milo holds lantern with him; light closes the last route; shadow slides back to Boo's feet. Boo leaves cap and clocks out. Morning: Milo reaches toward his arriving mother rather than the window. At 3:30 the next night Ivy replenishes the keeper lamp.

## Mystery clue-payoff chain
- 3:33 clock ↔ false ticking doors/beds.
- Boo's keys/hum/cap/no shadow ↔ THE STRETCH's wrong echoes ↔ shadow rejoins Boo.
- Boo's humble care ↔ Milo's choice to stay.
- Connected shadow roads learned in Linen Room ↔ final overlapping light.
- Thread home but taut ↔ visits to Bed 7 ↔ release at the well.
- Milo avoids Ivy's line and his mother ↔ returns for Lila ↔ flees and returns to Boo ↔ final return.

## Ward 4 vertical slice — ONLY production scope after Gate 0
**18–25-minute polished slice target.** Sequence: 3–4 min cinematic → 40–55 s corridor RUN → first lamp → impossible-return moment → Ivy penlight → Linen Room A (observe) → Linen Room B (park Boo/interrupt route) → Bed 3 hunt → Matron → third-step stairs clue.

**Acceptance with 5 blind playtesters:** at least 4/5 finish without hints; at least 4/5 articulate *go down to go home*; at least 4/5 explain the lamp/shadow tradeoff; at least 4/5 identify a dangerous cast route before its second activation; no normal failure loses >60 s progress; interaction target selection must be understandable. Ask what they think Boo wants and what they hope happens to Milo. If answers are purely mechanical, revise emotional staging.

## Production gates
**0.** Prove lamp/Boo/shadow-route decision in a tiny authored mechanics room, placeholders first.
**1.** Storyboard/animatic the non-playable opening using approved material.
**2.** Graybox the Linen Room and Matron with genuine readable geometry.
**3.** Complete Ward 4 visual/audio slice; record actual runtime.
**4.** Five blind player reviews and repairs.
**5.** Later chapters reuse the established interaction grammar, adding a new environmental twist rather than a new button.

## Visual and narrative locks
- Existing **approved Milo** remains the character. He is 13 by narrative decision; age implementation can be reviewed separately, but **do not silently redesign his art**. Existing approved round Boo and Ward 4 art are visual anchors. Draw *new props* through PixelLab only after explicit scope/approval.
- Repo reference images: `assets/reference/milo-approved-concept.png`, `milo-turnaround-reference.png`, `milo-faces-reference.png`, `milo-game-size-reference.png`, `ward4-approved-2026-11-09.png`, `Ghostline_Ward4_Corridor_Concept_01.png`.
- Maintain side-on gameplay art compatible with chosen projection; a cinematic perspective corridor painting **is not** a ready-made side-scrolling tilemap.
- Prior `docs/story-full.md` is from the older 8-world, 16-year-old runner and is **not** current canon for this branch. Do not silently transplant its characters, currency, mechanics or ages.
- **This is a working design baseline**: creative changes must appear in an explicit review packet, not be automatically treated as final approvals.
