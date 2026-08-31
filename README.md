# 2Rooms

Two versions of the same core game — one online multiplayer, one in-person phone card game — built from shared research, rules, and assets.

## Versions

| Version | Platform | Description |
|---------|----------|-------------|
| [`online/`](online/) | Web / multiplayer | Real-time online game (Among Us–style social deduction) |
| [`card/`](card/) | Mobile | Phone-based card game played in person |

Both versions inherit from the same foundation in [`shared/`](shared/) and design docs in [`docs/research/`](docs/research/).

## Repository layout

```
2rooms/
├── docs/research/     # Initial research, game design notes, playtesting logs
├── shared/
│   ├── rules/         # Core rules shared by both versions
│   └── assets/        # Art, audio, copy used by both versions
├── online/
│   ├── rules/         # Online-only rule extensions (lobbies, roles, timers, etc.)
│   └── assets/        # Online-only assets (UI, maps, avatars, etc.)
└── card/
    ├── rules/         # Card-only rule extensions (decks, hands, in-person flow)
    └── assets/        # Card-only assets (card art, phone UI, etc.)
```

## What lives where

**Shared** — Anything both games need identically: core win conditions, role definitions, terminology, base mechanics, and assets that appear in both (e.g. character names, iconography).

**Version-specific** — Anything that only applies to one format: online lobby/matchmaking vs. physical card dealing; real-time voice/chat vs. face-to-face play; platform UI and unique mechanics.

## Getting started

```bash
git clone https://github.com/andrewsoulier/2Rooms.git
cd 2Rooms
```

Start research and rule drafts in `docs/research/`, then extract stable shared rules into `shared/rules/` as they solidify.
