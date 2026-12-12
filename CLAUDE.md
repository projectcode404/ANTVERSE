# CLAUDE.md — ANTVERSE Development Instructions

> Primary instruction file for every Claude Code session on ANTVERSE.
> Read this first, then `docs/07-development/CURRENT_CONTEXT.md`, before doing any work.

---

## 1. What ANTVERSE is

ANTVERSE is a modern, **original** (clean-room) revival of the classic Facebook/Indonesian
browser game **Perjuangan Semut / Ant Wars**. The goal is **very-high gameplay fidelity** to the
original experience, rebuilt with original code, art, audio, lore, and branding.

- **Gameplay fidelity:** VERY HIGH (recognizable to old players).
- **Visual:** ORIGINAL 2D chibi ants — cute, colorful, expressive. Not realistic, not 3D.
- **Platform:** BROWSER FIRST (MVP). Backend must allow a later Android client without a rewrite.
- **Technology:** Modern, scalable, maintainable.
- **Implementation:** CLEAN-ROOM. Understand behavior → redesign → implement originally.

## 2. North Star (do not lose this when making technical decisions)

Old players must recognize the *philosophy, flow, and feel*. New players get modern quality.
Do not simplify a feature just because it is complex — map it, find its dependencies, then
design a staged implementation.

## 3. Target technology

| Layer | Choice |
|---|---|
| Browser client | Phaser 3 + TypeScript + Vite (HTML5 Canvas/WebGL) |
| Realtime backend | Nakama (TypeScript server runtime, server-authoritative) |
| Persistent DB | PostgreSQL |
| Cache / transient | Redis (only if needed) |
| Admin panel | Next.js + TypeScript |
| Infra | Docker + Docker Compose, Linux VPS, reverse proxy + HTTPS |

Choose tech for fit (gameplay, maintainability, performance, deployment) — not popularity.

## 4. Server-authoritative rule (non-negotiable)

The client sends **intent/actions only**. The server validates and decides all of:
damage, battle outcome, rewards, currency, EXP, inventory transactions, purchases, PvP results,
equipment state, quest progress.

## 5. Reference research & the emulator

- Reference repo (already cloned, **sibling dir**): `~/antwars-emulator` (`/home/codeivan/antwars-emulator`).
- Research notes live in `docs/03-reference-research/`.
- **The Python `emulator/` only stubs gameplay** (e.g. battle outcome is faked via a `win:0|1`
  flag). The **real gameplay logic is in the decompiled AS3 client** under
  `~/antwars-emulator/decompiled/scripts/com/boyaa/antwars/`. Treat that tree as the primary
  behavioral reference; treat the Python emulator as the server/data/protocol reference.
- Classify every finding: **IMPLEMENTED / PARTIAL / DATA_ONLY / UNKNOWN / EXTERNAL**.
- A database field is **not** proof a feature is complete. Cite `file:line` or observation for
  every claim. If a mechanism is unknown, record it as a research gap — never invent it.

## 6. IP / clean-room policy (hard rules)

The reference repo contains decompiled client source and extracted assets. ANTVERSE must NOT
copy or reuse any of: original source/decompiled code, sprites, textures, characters, audio,
logos, branding, UI artwork, map artwork, dialogue/story. Recreate everything with ANTVERSE's
own identity. Public repo access ≠ commercial license. Record provenance/license for any
third-party asset in `docs/03-reference-research/IP_ASSET_REGISTER.md`. This policy is caution,
not legal advice — a competent IP/trademark review is required before commercial release.

## 7. Domain modules (keep boundaries clean)

Identity & Account · Character · Progression · Inventory · Equipment · Weapon · Battle Engine ·
PvE · PvP · Quest · World & Lobby · Social · Guild · Economy · Shop · Ranking · Events ·
Admin & Content Management.

Architecture: modular monolith / modular services appropriate for early scale. Do not over-engineer.

## 8. Development phases

1. **Reference research** (current) — audit emulator + decompiled client, feature inventory, parity matrix.
2. **Game design** — GDD, PRD, battle/weapon/character/equipment/PvE/PvP/economy/world design, art direction.
3. **Technical design** — architecture, DB schema, ERD, API contract, realtime protocol, battle arch, security, deployment.
4. **Foundation** — repo, client, Nakama, PostgreSQL, Docker, auth, character creation, lobby.
5. **Core gameplay** — progression, inventory, equipment, weapon, battle engine, PvE, PvP, quest, economy.
6. **Complete systems** — social, guild, ranking, shop, enhancement, synthesis, marriage, expedition, events, admin.
7. **Testing & release** — gameplay/multiplayer/load/security/balance/browser tests, closed & public beta.

Feature order may be re-sequenced by dependency and audit findings.

## 9. How to work (rules)

1. Understand context & architecture **before** writing code.
2. Read project docs before a task.
3. Never assume a game feature/mechanic without evidence.
4. If an architecture decision looks wrong, explain it and offer alternatives.
5. Prefer maintainable, production-oriented solutions. Avoid over-engineering.
6. No placeholders pretending a feature is done.
7. Don't delete or break existing work. No breaking changes without reason + docs.
8. Every feature needs acceptance criteria + tests.
9. Update docs when a decision or implementation changes. Keep docs internally consistent.
10. Separate research / design / implementation / testing.
11. Record every important decision in docs.
12. **Never modify the reference emulator repo.** Never commit/push to remote without the owner's approval.
13. When info is missing, ask the single most important question — don't flood with questions.

## 10. Documentation map (source of truth)

```
docs/01-product/        PRD.md, PRODUCT_ROADMAP.md
docs/02-game-design/    GDD.md, CHARACTER_DESIGN.md, WEAPON_SYSTEM.md, EQUIPMENT_SYSTEM.md,
                        BATTLE_SYSTEM.md, PVE_SYSTEM.md, PVP_SYSTEM.md, ECONOMY_SYSTEM.md
docs/03-reference-research/  REFERENCE_INDEX.md, FEATURE_INVENTORY.md, GAMEPLAY_OBSERVATIONS.md,
                        FEATURE_PARITY_MATRIX.md, IP_ASSET_REGISTER.md, antwars-emulator/
docs/04-architecture/   SYSTEM_ARCHITECTURE.md, CLIENT_ARCHITECTURE.md, BACKEND_ARCHITECTURE.md,
                        REALTIME_ARCHITECTURE.md
docs/05-database/       DATABASE_SCHEMA.md, ERD.md
docs/06-art/            ART_DIRECTION.md, CHARACTER_STYLE_GUIDE.md, ASSET_PIPELINE.md
docs/07-development/    MVP_ROADMAP.md, NEXT_TASKS.md, CURRENT_CONTEXT.md, SESSION_HANDOVER.md
```

**Start-of-session checklist:** read `CLAUDE.md` → `docs/07-development/CURRENT_CONTEXT.md` →
`docs/07-development/NEXT_TASKS.md`. **End-of-session:** update `CURRENT_CONTEXT.md`,
`SESSION_HANDOVER.md`, `NEXT_TASKS.md`.
