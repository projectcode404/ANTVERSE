# CURRENT_CONTEXT — ANTVERSE

> Read this at the start of every session (after `CLAUDE.md`). Keep it short and current.

**Last updated:** 2 December 2026
**Current phase:** PHASE 1 — Reference Research
**Overall status:** Project just initialized. No application code yet. Documentation scaffold created.

## Where the project stands
- ANTVERSE repo contains **docs only** — no client, backend, DB, or infra yet.
- Reference clone is at `~/antwars-emulator` (sibling of `~/ANTVERSE`). **Never modify it.**
- First verification pass of the reference is done (see `ANT-RA-002`). Deep battle/weapon audit
  is the next big task and is NOT yet done.

## Key facts established this session
1. **Two reference sources:** Python emulator (server/data/protocol, *stubs combat*) vs decompiled
   AS3 client (`decompiled/scripts/com/boyaa/antwars/` — authoritative for gameplay).
2. **Combat (verified on video)** = turn-based artillery, **2v2 team**, **power 0–100 gauge**,
   **wind indicator**, HP in thousands, turn timer, per-round **card+dice luck draw** ("poker"),
   fight loadout of **≤8 weapons**, "Giliran Anda" turn prompt, damage numbers.
3. **Level cap is ≥50** (video shows LV 50 players) — the emulator's 45 is wrong for prod.
4. **Marriage** is a real client feature (wedding + divorce) — upgraded from "UNKNOWN".
5. **PvE copy stages** data-driven; cost 15 energy; reward coin + EXP.
6. **New leads from video:** pet/companion ("Pet exp"), guild-honor currency ("Kehormatan
   serikat"), chat channels (Umum/Dunia/Sistem/Serikat/Chat), post-battle card-flip rewards.
7. Owner's PvP video analyzed via yt-dlp+ffmpeg → frames in `~/antverse-research-cache/` (ref-only).
8. **Weapon enhancement (verified):** forge tabs Memperkuat/Transfer/Melebur/Melepas, 6-node gem
   socket ring, stone+currency cost, weapon **+N refine** (seen to **+12**, RNG implied).
9. **Expedition "Ekspedisi" (verified, was UNKNOWN):** 3 named types (Selir / Lebah / Ngarai
   Siluman) with difficulty tiers (e.g. "ahli"=expert); stage map+stars, boss, "Rampasan perang"
   card-flip reward. **Ngarai Siluman = 4-player CO-OP PvE** (4 ally HP bars, 44k-HP boss).
10. **Co-op PvE ⇒ battle engine/realtime must support parties + matchmaking + co-op authority.**
11. **Firing modes** (web): tembak 1x/2x/3x (spread). Enemies drop **EXP + honor points**.
    Reference captures run the **Facebook version** (`apps.facebook.com/idant_wars/`).

## Battle audit result (RA-006, session 005)
- **Damage formula is SERVER-SIDE, not in the client** — `dropHp` applies server dmg; `onBombPoint`
  from server. ANTVERSE designs its own clean-room formula. See `docs/02-game-design/BATTLE_SYSTEM.md`.
- **Stat model confirmed:** Attack/Defense/Nimble/Lucky/Damage/Armor (+quality); item stats rolled in
  ranges; **+10 per enhancement level**; set + gem/annex bonuses. Skill effects = proc% + buff/debuff/DoT.

## What is NOT yet known (do not design these yet)
- Exact damage/mitigation/crit math (design ours), poker-draw exact bonus, win/draw/timeout, reconnect.
- Weapon attributes & skills (in `StaticFightGoods.as`, `SkillDataList.as` — not yet read).
- PvP matchmaking/room authority. Character-stats→combat mapping.
- Ranking, events, expedition (no evidence found yet).

## Constraints to remember
- Server-authoritative everything. Browser-first, Android-later-ready backend.
- Clean-room: original code + art + audio + lore. Cite `file:line` for every reference claim.
- No commit/push to remote without owner approval. No gameplay coding until design is grounded.

## Immediate next step
**RA-006 (a–d) COMPLETE** → `BATTLE_SYSTEM.md` v0.3 + `BATTLE_DAMAGE_MODEL.md` v0.1 (ANTVERSE's own
formula; physics g=1.2; N-projectile shots; server-authoritative). Next: **RA-004 WEAPON_SYSTEM.md**
(per-weapon base/blast/skills feeding the damage model), **PVP_SYSTEM.md** (ranked arena 3053–3059),
then Phase-2 balance tuning. Then finalize GDD/PRD.
