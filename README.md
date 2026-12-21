# GALLUS

**A single-player fowl sport. Tend the coop, condition a bird, fight a bout, pay for it.**

Gallus is a fighting game in which the fighter is a chicken you raised. You keep a poultry, hatch eggs, feed and condition the birds, and walk them onto a regulated six-arena circuit. Combat is slow, heavy and frame-accurate: impact freezes, camera shake, and feathers coming off the bird that just got hit. Lose badly enough and the bird is taken from you, permanently.

This repository is the **vertical slice** — the loop, the frame data and the Cull, in one self-contained HTML file.

---

## Play it

Open the [Website](https://goldenration77.github.io/gallus)
Or download from releases

## Controls

| Action | Keyboard | Gamepad | Touch |
| --- | --- | --- | --- |
| Walk | `←` `→` / `A` `D` | Left stick | Tap left / right |
| Sidestep (depth axis) | `↑` `↓` / `W` `S` | Left stick up / down | S-Step |
| Peck | `J` | A / X | Peck |
| Wing buffet | `K` | B / Y | Wing |
| Talon rake | `L` | X / B | Talon |
| Spur (guard break) | `U` | RB | Spur |
| Guard | `Space` (hold) | LB | Guard (hold) |
| Clinch | `O` | — | Clinch |
| Surge | `I` | RT | Surge |

The touch layout is a fixed overlay with no virtual stick, because a stick steals the thumb the camera needs.

---

## The loop

| Beat | Where | What you do | Time |
| --- | --- | --- | --- |
| Tend | Coop | Collect eggs, refill feed and water, clear the med bay | 1–3 min |
| Condition | Coop | Pick a bird, top up its meters, spend feed on a stat | 1–2 min |
| Fight | Arena | Best of three 45-second rounds against a class-matched bird | 2–4 min |
| Resolve | Arena | Survival score moves, feed is consumed, feathers lost | 30 s |
| Repair | Coop | Rest the bird, treat it, bank the winnings | 1–2 min |

Food, water and rest are the same three meters in both rooms. A hard fight is paid for in the coop, and a neglected coop is paid for in the ring.

---

## What is in this build

- **Twelve breeds** drawn from real standards, across four weight classes (Bantam, Light, Medium, Heavy) and four archetypes (Striker, Bruiser, Skirmisher, Reach), each with its own Power, Reach, Agility and Constitution.
- **Six arenas** that each add a rule rather than only a tougher opponent — a smaller ring, a heat penalty on water, low light, wind, and a final arena with no wall at all.
- **Combat on a 60 Hz fixed tick** with a 4-tick input buffer, per-move startup, active and recovery frames, hitstun and blockstun.
- **Hitstop** of 45 + 4.5 × damage milliseconds, clamped at 300, applied as a maximum rather than a stack.
- **The Surge** — five unanswered hits earns six seconds of power, then three and a half seconds of helplessness. It is the only comeback mechanic.
- **Two growth gates.** Feed and survival score both gate a bird's stage, and the lower one always wins, so you cannot buy a champion or grind one.
- **The Cull** — a genuine collapse in a ranked bout takes the bird permanently and leaves a Legacy Egg at 70% of its trained stats.
- **Seven coop stations**, nine equipment addons that cost mass and therefore rest, and forty collectable field notes that carry the story.
- **Six screens**: title, coop, roster, circuit, bout, settings — plus About and Credits.

Every figure in the build is a first-pass tuning target from the design document, not a shipped value.

---

## How it is built

One file. There is no engine, no asset pipeline and no build tooling.

- **Rendering** — Canvas 2D. The birds are drawn procedurally from a small palette and a pose state; there are no meshes, sprites or textures. Feathers are simulated as flat plates with anisotropic drag and deliberately light gravity.
- **Simulation** — a single fixed-step loop at 60 Hz, written against the frame-data tables. Rendering interpolates; the simulation never scales with frame rate.
- **Audio** — Web Audio synthesis. Every sound is generated at runtime; no samples are shipped.
- **Interface** — hand-written CSS over `normalize.css`, `Animate.css` and Font Awesome Free, loaded from CDN with system-font fallbacks so the game still runs with the network off.
- **Save** — `localStorage`, offline-first.

The rule that keeps it honest: **spectacle is cosmetic**. No feather, particle or camera shake ever touches a hitbox, so the same fight resolves identically on a 30 fps phone and a 120 fps desktop.

---

## Status

This is a vertical slice of a design document, not a shipping game. It covers the systems needed to prove the feel: combat, condition, growth, the circuit and the Cull. The full game adds the remaining campaign content, the breeding system and the field-note script in full.

Real cockfighting is illegal in India under the Prevention of Cruelty to Animals Act, 1960, and in most markets. Gallus presents its bouts as a **fictional regulated sport** — referees, weight classes, rounds, a rules board, medical checks between bouts and steel spur guards rather than blades. Damage is expressed as feathers, never as blood. There is no gore, and the camera cuts away at the moment of the Cull. Nothing here is instructional.

**16+** · impact, exhaustion and permadeath, no gore.

---

## Licence

Gallus is free software under the **GNU Affero General Public License, version 3 or later** (AGPL-3.0-or-later). See [LICENSE](LICENSE) for the full text; the same licence is reproduced inside the game, on the Credits page.

You may run, study, modify and redistribute it, including commercially, provided you keep the notice, license your changes under the AGPL, and offer the source — including to users of a modified version you serve over a network.

The licence covers the code. The story, the field notes, the breed write-ups and the name *Gallus* remain with the author.

---

## Credits

**Soumyajit Roy** — design and direction: the design document, the four pillars, the loop and the four meters, the growth gates, the Cull, the roster and the arenas.

**Sarvam** — build and implementation: the 60 Hz simulation and its frame data, the renderer and procedural birds, the synthesised audio, the interface and the save.

Built with `normalize.css` (MIT), `Animate.css` (MIT), Font Awesome Free (icons CC BY 4.0, code MIT), and the typefaces Bebas Neue, Oswald, Inter and IBM Plex Mono (SIL Open Font License), all via CDN.

Breed weights follow standard adult cock and hen weights from breed profiles — Oklahoma State University breed pages and The Livestock Conservancy breed chart — rounded to 0.1 kg.
