# ANTVERSE

A modern, **original (clean-room)** revival of the classic Facebook/Indonesian browser game
**Perjuangan Semut / Ant Wars** — a turn-based artillery game (Gunbound-style) rebuilt with original
code, art, audio, lore, and branding.

> **North Star:** very-high *gameplay* fidelity (old players recognize the philosophy, flow, and
> feel) with modern quality and a 100% original identity. Browser-first, server-authoritative.

## Status

**Phase 1 — Reference Research** (in progress). No production application code yet. The repo
currently holds research/design docs and a throwaway client-side combat prototype. See
[`docs/07-development/CURRENT_CONTEXT.md`](docs/07-development/CURRENT_CONTEXT.md) for the live state
and [`docs/07-development/NEXT_TASKS.md`](docs/07-development/NEXT_TASKS.md) for what's next.

### What's confirmed so far (evidence-cited in the docs)
- **Combat:** turn-based artillery — aim by **angle + power (0–100)**, affected by **wind**;
  ballistic physics with **gravity g = 1.2**; firing modes 1x/2x/3x (N projectiles); a rage/"bomb"
  special; a post-match card/"poker" reward **gated by landing a hit**. Damage is **server-authoritative**.
- **Modes:** 1v1 / **2v2** PvP, PvE copy stages, **Expeditions** (Selir / Lebah / Ngarai Siluman)
  incl. **4-player co-op**, and a **ranked arena**.
- **Progression/gear:** 6-attribute stat model (Attack, Defense, Nimble, Lucky, Damage, Armor +
  quality), item stats rolled in ranges, weapon enhancement (refine +N, seen to +12), gem/socket,
  set bonuses. Level cap ≥ 50.
- **Meta:** quests, friends/chat (global + guild channels), shop/economy, marriage (wedding +
  divorce), guild honor.

## Target technology

| Layer | Choice |
|---|---|
| Browser client | Phaser 3 + TypeScript + Vite |
| Realtime backend | Nakama (TypeScript server runtime, server-authoritative) |
| Persistent DB | PostgreSQL |
| Admin panel | Next.js + TypeScript |
| Infra | Docker + Docker Compose |

## Repository layout

```
CLAUDE.md                      Primary dev instructions (read first)
docs/01-product/               PRD, product roadmap            (to be written)
docs/02-game-design/           GDD + system designs (BATTLE_SYSTEM, BATTLE_DAMAGE_MODEL, …)
docs/03-reference-research/    Reference audit, feature inventory, parity matrix, IP register
docs/04-architecture/          System/client/backend/realtime architecture  (to be written)
docs/05-database/              Schema + ERD                    (to be written)
docs/06-art/                   Art direction + style guide     (to be written)
docs/07-development/           CURRENT_CONTEXT, NEXT_TASKS, SESSION_HANDOVER, MVP_ROADMAP
prototype/combat-sandbox/      Throwaway client-side combat preview (not the real client)
```

## Try the combat sandbox

A standalone, client-side **practice preview** (original primitive art) demonstrating the ballistic +
damage model: chibi ants, angle/power aiming, wind, trajectory, HP, damage.

```bash
# just open the file in a browser:
prototype/combat-sandbox/index.html
# or serve it:
cd prototype/combat-sandbox && python3 -m http.server 8099   # then open http://localhost:8099/
```

Controls: `←/→` angle, `↑/↓` power, `Space` fire (or use the on-screen sliders).

> It is a **prototype**, not production: client-side only (not server-authoritative), primitive art,
> balancing not final.

## Clean-room / IP policy

ANTVERSE does **not** copy or reuse any original source/decompiled code, sprites, textures, audio,
logos, branding, UI, map art, or dialogue. The reference material is studied for *behavior only* and
kept outside this repo; third-party research media (e.g. gameplay videos) are never committed. See
[`docs/03-reference-research/IP_ASSET_REGISTER.md`](docs/03-reference-research/IP_ASSET_REGISTER.md).
This is a project-caution measure, **not legal advice** — a competent IP/trademark review is required
before any commercial release.

---

🤖 Research & docs assisted by [Claude Code](https://claude.com/claude-code).
