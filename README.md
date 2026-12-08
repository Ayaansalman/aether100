# Aether

Aether is a prompt-driven studio for building and playing small 2D games. A player describes a game, Aether turns the request into a validated design, constructs a seeded world from existing systems, starts it in Phaser and runs browser checks before releasing the playable preview.

**Current generated game families:** side-scrolling platformers, top-down adventures and quests, combat adventures, and top-down survival games. The runner is a separate procedural arcade mode in the Studio. These are bounded game systems, not arbitrary code generation or unlimited genre conversion.

## What Aether can build

### Platformers

- Responsive movement, jumping, jump buffering and coyote time; optional double jump and dash.
- Seeded forest, industrial, twilight and ice worlds with journey, ascent, terraces and cavern layouts.
- One to three levels, with different themes, difficulty, briefings and mechanics.
- Moving platforms, checkpoints, health, local respawns, exits, victory, loss and restart.
- Patrol, chase, shooter, turret and ambusher enemies; stomp combat and optional player projectiles.
- Spikes, timed hazards, falling icicles, switches, pressure plates and linked doors with blocking collision.
- Goals such as reaching exits, collecting items, defeating enemies, activating switches, surviving for a time or escaping before a deadline.

### Top-down adventures and survival

- Connected villages, forests, ruins, dungeons and caves with paths, rooms, landmarks and themed scenery.
- Eight-direction movement, NPCs, planned dialogue, pickups, inventory and sequential quests.
- Gathering and returning multiple item types, exploration objectives, enemies, keys, switches and locked passages.
- Optional simple projectile combat, health, damage feedback, defeat and restart. Peaceful requests can exclude enemies and combat.
- Survival games with configured health, safe periodic enemy spawning, chasers and patrols, shooters, timed projectile volleys, damage, survival scoring and finite or endless objectives.

### Arcade runners

- Endless or finite ground auto-jump and flying flap modes.
- Seeded obstacle patterns, theme variation, scoring, increasing speed, difficulty settings, collision, game over and restart.
- Difficulty affects actual speed, obstacle patterns, spacing and reaction time.

### Boss encounters

- A single-boss platformer arena can use a health display, distinct charge/projectile attacks, telegraphs, hit feedback, phases where configured and a boss-defeat objective.
- A sword request may be represented by the supported projectile attack and is disclosed as an approximation. This is not a general-purpose boss or melee-combat authoring system.

## Generation workflow

```text
Prompt
  → intent and requirement extraction
  → supported genre design
  → dependency and reachability validation
  → bounded design repair when possible
  → seeded GameIR and licensed asset selection
  → Phaser runtime construction
  → real Chromium gameplay checks
  → QA and semantic reports
  → playable preview, or specific failure diagnostics
```

The Studio shows persisted backend events inside the preview area. A generated game is released only after QA passes. If a check or required mechanic fails, the preview reports the issue and provides diagnostics or a bounded recheck path. Rechecks retain prior evidence and do not make another model request.

Live generation uses the configured Gemini compatible provider and its bounded fallback chain. Offline fixtures are deterministic and make no model request. They are labeled in the Studio. The current provider configuration uses Gemini 3.5 Flash Lite as primary, Gemini 3.5 Flash as first fallback, and Gemini 3.8 Flash as the last fallback; the last model timed out in the recorded probe, so its availability is not guaranteed.

Game construction uses reusable contracts and existing licensed artwork; the model does not emit arbitrary executable game code. A passing functional QA report checks selected mechanics in a browser. Some checks use controlled positioning to test collisions or interactions and do not certify an unassisted complete playthrough, aesthetic quality, enjoyment, or perfect interpretation of every prompt.

## Studio interface

The active product is `aether-frontend`: the landing page, prompt workspace, playable canvas, example catalog, keyboard/touch controls and Engineering Inspector. The Inspector exposes job events and saved intent, design, requirements, assets, QA and repair artifacts. `aether-web` is a separate Next.js starter and is not needed to run the current Studio. Legacy v1 APIs and social/auth code remain in the repository, but the current Studio does not provide the planned community publication experience.

## Project layout

| Path | Purpose |
| --- | --- |
| `aether-frontend/` | React, TypeScript, Vite, Phaser scenes, fixtures, artwork and Studio UI |
| `aether-backend/` | FastAPI APIs, model provider, intent/design services, schemas, job persistence and browser QA |
| `aether-web/` | Separate Next.js starter, not required by the active Studio |
| `docs/ENGINE_CAPABILITIES.md` | Detailed mechanic contracts, examples, controls and limitations |
| `docs/ITERATION10_RESULTS.md` | Generation reliability, dependency repair, survival layouts and boss work |
| `docs/PRESENTATION_READY_RESULTS.md` | QA-gated preview, progress reporting, fallbacks and fixture pipeline evidence |
| `docs/QA_RECHECK_FIX.md` | Explicit QA recheck synchronization and Last Stand regression |
| `docs/DEVELOPMENT_PROGRESS.md` | Milestone history and development status |
| `scripts/` | Local reproducibility, fixture, browser and evaluation scripts |

The backend persists v2 generation jobs, events and artifacts in SQLite. Generated game specifications and their QA evidence are saved locally; player run state is not a cloud save service.

## Run locally

Requirements: Python 3.11 or newer, Node.js 20.19+ or 22.12+, and Playwright Chromium for backend browser QA.

From PowerShell at the repository root:

```powershell
# Python environment and backend dependencies
python -m venv aether-backend/venv
aether-backend\venv\Scripts\python.exe -m pip install -r aether-backend/requirements.txt
aether-backend\venv\Scripts\python.exe -m playwright install chromium

# Frontend dependencies
cd aether-frontend
npm ci
cd ..
```

For live model generation, copy `aether-backend/.env.example` to `aether-backend/.env` and set a valid provider key locally. Do not commit or share real credentials. Offline fixture mode works without a provider.

Start the backend and frontend in separate terminals:

```powershell
cd aether-backend
.\venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

```powershell
cd aether-frontend
npm run dev -- --host 127.0.0.1 --port 5173
```

Open <http://127.0.0.1:5173/studio>.

## API overview

- `/api/v2/games` — create and inspect current prompt-driven generation jobs, saved specifications, events, and explicit verification.
- `/api/v1/` — earlier generation API.
- `/api/auth/`, `/api/users/`, `/api/games/` — legacy authentication, account, library and social endpoints retained from the earlier prototype.

The v2 job/QA database and the legacy prototype social/account storage are separate concerns. Login, signup and social-library integration into the active Studio remain future work.

## Checks

The project contains focused Python backend tests, TypeScript/JavaScript behavior tests, lint/build checks, deterministic browser fixtures and scripts for end-to-end job flows. The most recent recorded presentation-ready verification includes 77 focused backend tests, 44 frontend behavior tests, 14 Studio UI checks and five fixture HTTP generations passing browser QA. Results and limits are recorded in the documents above; these counts describe those runs rather than a guarantee for every prompt or environment.

Typical local checks:

```powershell
cd aether-backend
.\venv\Scripts\python.exe -m pytest tests -q
cd ..\aether-frontend
node --experimental-strip-types --test tests/*.test.mjs
npm run lint
npm run build
```

The `aether-backend/venv` and `aether-frontend/node_modules` directories are machine-specific and should be recreated from dependency manifests on another computer.

## Known limits

- No generated 3D games, multiplayer, arbitrary genre conversion or arbitrary executable mechanic creation.
- Adventure objectives are sequential; NPC dialogue is preplanned, NPCs are stationary, enemy pursuit is local, and area portals move forward.
- No player account-linked game library, generated-game cloud saves, community publication, likes, comments or sharing in the current Studio flow.
- No full RPG progression, equipment/crafting/economy, generalized branching narratives, universal boss framework, or true sword melee system.
- Environmental animation, arbitrary visual direction and prompt fidelity are limited by the supported runtime and available licensed assets.
- A ready QA result covers the recorded checks; it does not mean every unsupported request was implemented. Inspect the limitation and semantic reports for each generated job.

See [engine capabilities and example prompts](docs/ENGINE_CAPABILITIES.md) for detailed supported behavior and scenario-specific limitations.
