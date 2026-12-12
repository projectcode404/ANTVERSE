# MVP_ROADMAP — ANTVERSE

High-level sequencing. Detailed, checkable tasks live in `NEXT_TASKS.md`. Phases follow
`CLAUDE.md` §8; order is dependency-driven and may shift with audit findings.

## MVP definition (browser-first)
A new player can: open the site → register/login → create an ant character → enter the island
lobby → equip gear → fight a PvE copy stage **and** a PvP battle with real, server-authoritative
combat → progress (EXP/level, coin) → do early quests. Combat must *feel* like Perjuangan Semut
(turn-based artillery with wind). Social/guild/marriage/shop depth comes after MVP.

## Sequencing

### Phase 1 — Reference Research  ← current
Audit emulator + decompiled client; feature inventory + parity matrix (seeded); **finish
battle/weapon/character/equipment/PvE deep audits**. Exit: P0 audits done, gaps either closed or
explicitly marked EXTERNAL.

### Phase 2 — Game Design
GDD + PRD finalized; design docs for battle, weapon, character, equipment, PvE, PvP, economy,
world; art direction + character style guide. Exit: combat + economy fully specified with
acceptance criteria. **Blocked on Phase 1 P0 audits.**

### Phase 3 — Technical Design
System/client/backend/realtime architecture; PostgreSQL schema + ERD; API contract; realtime
battle protocol (tick rate/latency/sync/reconnect chosen from audit, not guessed); security +
deployment. Exit: a contract the client and Nakama can be built against.

### Phase 4 — Foundation
Repo + tooling (Phaser 3 + TS + Vite client; Nakama TS modules; PostgreSQL; Docker Compose);
auth; character creation; initial lobby. Exit: a player can log in, make a character, stand in a
lobby — server-authoritative.

### Phase 5 — Core Gameplay
Progression, inventory, equipment, weapon, **battle engine**, PvE, PvP, quest, economy. Exit: the
MVP definition above is met and tested.

### Phase 6 — Complete Systems
Social, guild, ranking, shop, enhancement, synthesis, marriage, (expedition if confirmed), events,
admin panel (Next.js).

### Phase 7 — Testing & Release
Gameplay/multiplayer/load/security/balance/browser-compat testing; closed beta; public beta.

## Critical-path risk
Weapon + Battle + PvP research (Phase 1) gates everything downstream. Prioritize it, and get
original gameplay video to confirm feel before locking combat design.
