# NEXT_TASKS — ANTVERSE

Prioritized, actionable tasks. Keep IDs stable (align with ANT-RA-001 research backlog where
possible). Status: TODO / DOING / DONE / BLOCKED.

## Phase 1 — Reference Research (current)

### P0 — critical path (gates GDD/PRD)
- [~] **RA-006 Battle deep audit** — DONE (first pass) → `docs/02-game-design/BATTLE_SYSTEM.md` v0.1.
  Key result: **damage formula is server-side, NOT in the client** (`dropHp` applies server dmg;
  `onBombPoint` from server). Extracted: server-authority proof, BattleServer protocol, turn/wind/
  anger/luck-draw flow, **6-attr stat model** (atid 101–107, item ranges, +10/enh-level, set bonus),
  skill/effect system (`SkillData.odds/value`, `SubSkillData.computemode/porn/lasttime`), `expendForce`.
  RA-006b DONE: read `BattleServer.as`/`SendCmd.as`/`RobotCharacterCtrl.as`/`MathHelper.as`.
  Results folded into `BATTLE_SYSTEM.md` v0.2: **projectile physics = ballistic, g=1.2**,
  `v=√(g/(2(dx·tanθ−dy)))·dx/cosθ`; **firing mode 1x/2x/3x = N projectiles** in `sendCannonball`
  (op 1005); full **opcode table** (move 1002, fire 1005, turn 1008, landing 1010, luck draw
  1015/3005, 2v2 1204/1207/1208); **ranking/arena confirmed** (3053–3059); in-battle monetization
  + latency measurement.
  RA-006c DONE → `BATTLE_SYSTEM.md` v0.3: rage "bomb" meter (`syncAnger`/`useAnger`); per-turn timer
  (`sendOvertime`) + pass (`giveUp`); in-battle skills via SkillBox (some limited-use); **poker reward
  gated by hitting an enemy** (`canOverturnPoker`→`rewardPoker`); team seating 0,1 vs 2,3; skill
  effects load from server XML (client `trigger()` stubbed → server-authoritative).
  RA-006d DONE → `docs/02-game-design/BATTLE_DAMAGE_MODEL.md` v0.1: ANTVERSE's own clean-room
  damage/mitigation/crit/evasion formula (config-driven, worked example ≈2473 matching video,
  acceptance criteria + test vectors). RA-006 (a–d) complete.
- [ ] **RA-004 WEAPON_SYSTEM.md** — weapon catalogue/attributes/skills + `WEAPON_BASE`/blast radius per
  weapon feeding the damage model; firing modes.
- [ ] **PVP_SYSTEM.md** — ranked arena (opcodes 3053–3059): matchmaking, seasons, rewards, inspect gear.
- [ ] **Balance tuning (Phase 2):** weapon bases, MODE_SPLIT, level/HP scaling, monster baselines.
- [ ] **RA-004 Weapon deep audit** — Read `data/StaticFightGoods.as`, `data/SkillDataList.as`,
  `data/model/FightGoodsData.as`, `GameProps.*_fight_weapons` (`emulator.py:1651+`). Extract weapon
  types, attributes, skills, cooldowns, fight-box rules, how stats feed damage. → draft
  `docs/02-game-design/WEAPON_SYSTEM.md`.
- [ ] **RA-002 Character/progression audit** — `users` schema, attribute growth, how level/
  equipment map to combat stats. → `docs/02-game-design/CHARACTER_DESIGN.md`.
- [ ] **RA-003 Inventory/equipment audit** — confirm every `goods` field's meaning from usage
  (not name); slot normalization; bind/expire/strengthen/synthesis semantics. →
  `docs/02-game-design/EQUIPMENT_SYSTEM.md`.
- [ ] **RA-005 PvE/copy audit** — waves/boss/difficulty/drop-rate/star-rating from client CopyGame
  flow; map `xml.data` catalog. → `docs/02-game-design/PVE_SYSTEM.md`.
- [ ] **RA-014 IP/license review** — check reference repo license + extracted-asset origin;
  record in `IP_ASSET_REGISTER.md`.

### P1
- [ ] **RA-007 Quest/reward audit** — event taxonomy (`CHARACTER_LEVEL_UP`, `ITEM_EQUIPPED`,
  `BATTLE_COMPLETED`, `FRIEND_ADDED`, `STAGE_COMPLETED`), validation path (`emulator.py:582`).
- [ ] **RA-008 Economy/shop audit** — currencies, ledger, shop categories, premium flow
  (`resources`/`ledger` tables; client `view/screen/shop/*`). → `ECONOMY_SYSTEM.md`.
- [ ] **RA-009 Social/chat audit** — channels, global chat, profile, block/report gaps.
- [ ] **RA-010 Guild audit** — find client guild screens; gameplay vs admin-data-only.
- [ ] **RA-011 Marriage audit** — server persistence, couple benefits, ranking (`wedding/*`).
- [ ] **RA-012 Enhancement/synthesis audit** — refine confirmed on video (weapon +N to +12, forge
  tabs Memperkuat/Transfer/Melebur/Melepas, 6-node gem socket). From code/client: success-rate
  formula, failure behavior, material/currency cost per level, cap, and each forge tab's mechanic.
- [ ] **Confirm decompiled trees identical** (`decompiled/scripts` vs `swf-decompile/src`).

### P2 / research
- [x] **RA-013 Expedition** — CONFIRMED via video (`NlHLCUv1s28`): staged PvE campaign, team of 3,
  stage map+stars, boss, "Rampasan perang" reward. Remaining: energy/unlock/cooldown rules from client.
- [ ] **Ranking & Events** — search client/emulator; else EXTERNAL (needs gameplay video).

## Phase 2 — Game Design (after P0 audits)
- [ ] Finalize `GDD.md` and `PRD.md` (blocked on RA-004/RA-006).
- [ ] Write `ART_DIRECTION.md` + `CHARACTER_STYLE_GUIDE.md` (can start in parallel — original art).

## Not now (explicitly deferred)
- Any client/backend/DB/infra implementation (Phase 4+). Do not start until design is grounded.

## Owner questions pending
- Do you have original Perjuangan Semut gameplay video/screenshots to confirm combat feel, the
  poker mechanic, and the original level cap? (biggest unblocker for fidelity)
