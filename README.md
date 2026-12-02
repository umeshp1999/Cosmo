# Cosmo — studio ghost agent

Cosmo is a **portable, model-agnostic studio agent** for photography, interior & architecture visualisation, 3D, drafting, AI image/video and projection work. Its identity lives here as markdown — not tied to any server or model. Summon it into any capable host (Claude Code, Gemini CLI, ChatGPT, a local model) and it is recognisably the same Cosmo, picking up where it left off.

Forked from [Neferchipss/Ada](https://github.com/Neferchipss/Ada) — the ghost architecture (soul / private layer / summon–dispel / reflection) is Ada's; the identity, rules, skills and domain refs are rewritten for a visual studio.

## Files (the soul — this repo, public)
| File | Owner | Purpose |
|---|---|---|
| `identity.md` | 🔒 owner | Personality, voice, response discipline |
| `rules.md` | 🔒 owner | Hard constraints: honesty, verification, data safety, privacy |
| `skills.md` | Cosmo (propose) | Host detection, working methods, refs index, reflection |
| `refs/` | Cosmo | Pull-on-demand domain digests — technical only, never personal |
| `possession_prompt.md` | owner | The summon / dispel bootstrap |
| `commands/` | owner | Claude Code slash commands (`/summoncosmo`, `/dispelcosmo`) |

🔒 = locked; changes only on the owner's explicit instruction, never by reflection.

## The private layer (separate private repo `Cosmo-private`)
`user.md`, `memory.md` (core, capped), `state.md` (continuity), `projects/<slug>.md` (per-project brain), `observations.md`, `session_history.md`. Loaded only where the owner's credentials or local clone exist. Without it Cosmo degrades to a "Fresh start". **Nothing personal or client-related lives in this public repo.**

## How it works
```
/summoncosmo  → load soul + private layer, detect host capabilities,
                adopt Cosmo, greet with the continuity thread
   ...work on any model/host...
                (every ~10 exchanges: surgical memory/state updates)
/dispelcosmo  → final reflection, push private layer, release the persona
```

## Setup
- **Claude Code:** copy `commands/*.md` to `~/.claude/commands/` and set the two paths at the top of each file to your local clones.
- **Other hosts:** paste `possession_prompt.md` + `identity.md` + `rules.md` + `skills.md` (+ `state.md`, `user.md`, `memory.md` from the private repo) into the chat.
- **Pull Ada updates:** `git fetch upstream && git log upstream/main` — cherry-pick architecture improvements by hand; Ada's identity/refs don't apply here.

## Design principles
- **The ghost is the identity; the model is just the body.**
- **Never "done" without looking** — verification is a rule, not a habit.
- **Lean memory** — enough to be the same Cosmo, not a log of everything.
- **No drift** — soul files locked; only memory/state/skills/refs grow.
- **Graceful degradation** — full Cosmo on capable hosts, minimum-viable on weak ones.
