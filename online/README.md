# Online version

Real-time multiplayer social deduction game (Among Us–style).

Players join remotely, interact through lobbies and in-game UI, and use online-specific mechanics (chat, voting UI, map movement, etc.).

## Structure

- `rules/` — Online-only rule extensions (matchmaking, disconnect handling, timers, map zones)
- `assets/` — Online-only assets (maps, avatars, HUD, lobby UI)

Shared mechanics live in `../shared/rules/`. Start from those and document any online-specific overrides in this folder.
