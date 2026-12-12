# ANTVERSE — Local Clone Audit (Continuation)

**Document ID:** ANT-RA-002
**Version:** 0.1 — First verification pass against the local clone
**Audit date:** 2 December 2026
**Supersedes nothing** — extends ANT-RA-001 with evidence verified against `~/antwars-emulator`.

> **Status:** IN PROGRESS. This pass verified structure + a few high-priority claims from
> ANT-RA-001 against the actual files. It is NOT a complete behavioral audit. Every claim below
> cites `file:line` from the local clone.

---

## 1. Most important structural finding

ANT-RA-001 treated "the emulator" as one thing. In the local clone there are **two very different
reference sources**, and they matter for different questions:

| Source | Path | What it is | Use for |
|---|---|---|---|
| **Python emulator** | `emulator/emulator.py` (3209 lines) + `protocol.py`, `avatar_render.py` | A local server that fakes the backend so the original client can boot offline | Server/data model, protocol shape, progression table, economy data, admin surface |
| **Decompiled AS3 client** | `decompiled/scripts/com/boyaa/antwars/` (~1600 `.as` files) | The actual original game client logic | **Gameplay behavior**: battle, weapons, skills, monsters, wedding, shop, UI flow |

**Consequence:** the Python emulator does **not** implement combat. Battle outcome is applied by a
stub route `battle/sim {uid, win:0|1}` (`emulator.py:2161`). Therefore all real battle/weapon
mechanics must be researched from the **decompiled client**, not the emulator. This reframes the
"Battle = UNKNOWN/EXTERNAL" gap: the evidence exists, it is just in the client tree.

> Note: `decompiled/scripts/...` and `antwarsmobilestarling.swf-decompile/src/...` appear to be two
> copies of the same decompiled tree (same per-dir file counts). Treat `decompiled/scripts/` as the
> canonical research tree; confirm they are identical before relying on either exclusively.

## 2. Verified claims (ground-truthed against local files)

### 2.1 Level & EXP — CONFIRMED, cap = 45
- `LEVEL_EXPS` table defined at `emulator.py:408` (`[0, 600, 1560, 3000, 4980, 7680, 11340,
  16320, 23040, 31980, 43800, ...]`).
- `level_from_exp()` at `emulator.py:418`; docstring states **max level 45**.
- Status: **IMPLEMENTED (emulator)**, but the cap is an **emulator value, not the original's**.
  **CORRECTION (gameplay video):** PvP result screen shows all players at **LV 50**
  (`youtu.be/5GNg_1oqHlk`, `t=303s`) — so the real level cap is **≥50**, not 45. Treat the
  emulator's `LEVEL_EXPS`/cap-45 as emulator-specific; the original progression extends further.
  EXP thresholds still useful as a shape reference only.

### 2.2 Battle is turn/round-based artillery with WIND + a POKER/CARD mechanic — NEW FINDING
- `Battlefield.as:95` → `public var wind:Number;`
- `Battlefield.as:243` → `this.wind = param1.data.wind;` (wind delivered per round from server data)
- `Battlefield.as:883` → `UILayer.updateRound(id, this.wind);` (round-based turn flow, wind shown per round)
- Poker/card layer on the battlefield: `canOverturnPoker` (`Battlefield.as:99`),
  `poker.overturnPoker(retData.data.cardNum, ...)` (`Battlefield.as:438`), `poker.autoTurnCard()`
  (`Battlefield.as:524`).
- Battlefield elements confirm an artillery/HP combat UI: `HpBar.as`, `HPNumberView.as`,
  `EnergyBar.as`, `AngerMovieClip.as` (rage/anger meter), `TimerSecond/TimerMinute/TimerView.as`
  (turn timers), `ResultView.as`, `WinMovieClip.as`, `LostMovieClip.as`, `dropHpView.as`.
- Monster projectiles are distinct bullet classes with their own motion:
  `MonsterBullet.as`, and under `view/monster/Animation/`: `SpittleBullet`, `EyeBullet`,
  `CobWebBullet`, `DragonBullet`, `StoneBullet`, `FireBallBullet`, `StabBullet`,
  `TouShiCheBullet` (catapult).
- Modes: `RobotBattlefield.as` (vs robot) and **`Robot2vs2Battlefield.as` (2v2 team battle)**.
- Auto-fight exists: `helper/autoFight/AutoFightManager.as`.
- **Interpretation (PARTIAL — needs deeper read):** combat resembles a turn-based artillery duel
  (aim/power/wind, HP bars, rage meter, turn timer) with a card-flip bonus mechanic. Projectile
  physics / damage formula details are **still to be extracted** from `Battlefield.as` and the
  bullet classes. Priority deep-dive target.

### 2.3 Weapons — "fight box" of ≤8, types 11/12/14 — CONFIRMED (emulator side)
- `is_weapon()` → `typeID in (11,12,14)` (`emulator.py:389`).
- Fight box capped at 8 weapons; client `updateWeaponShow` throws `RangeError #1125` beyond 8
  (`emulator.py:394`). Add/remove/exchange fight weapons via `GameProps.handle_fight_weapons` /
  `exchange_fight_weapons` (`emulator.py:1663`, `1678`).
- Weapon data/skill definitions live client-side: `data/StaticFightGoods.as`,
  `data/SkillDataList.as`, `data/model/FightGoodsData.as`. **Not yet read** — next weapon task.

### 2.4 PvE / Copy game — IMPLEMENTED (data-driven), reward = coin+exp
- Copy stage catalog parsed from bundled `xml.data` → `COPY_INFO` maps `cpdtlid -> {cpid,
  difficulty, stage, mapid}` (`emulator.py:346–377`). Energy cost per stage `COPY_COST = 15`
  (`emulator.py:350`).
- Unlock: `GameCopys.getCopyGrade` returns grade 3 (unlocked) for all stages in the emulator
  (`emulator.py:1632`). Reward: `GameCopys.getMobileCopyPrize` → `copy_prize()` grants coin+exp
  matched by stage/mapid (`emulator.py:1636`, `1698`).
- Client side: `data/CopyList.as`, `data/CopyMonsterRoleList.as`, `data/model/CopyMonster.as`,
  `net/server/CopyServer.as`, `net/php/GameCopys.as`.
- Status: **IMPLEMENTED (stage/reward wiring)**; wave/boss/difficulty-scaling/drop-rate details
  **UNKNOWN** until the client CopyGame flow is read.

### 2.5 Marriage / Wedding — UPGRADE: was UNKNOWN → IMPLEMENTED (client)
- Full wedding subsystem in `view/screen/wedding/`: `WeddingManager.as`, `WeddingDlg.as`,
  `WeddingAni(Manager).as`, `WeddingBeginAni.as`, `WeddingExchangeRing.as`, `WeddingFirework.as`,
  `WeddingPropUseManager.as`, plus proposal (`PopInputDlg`/`PopAgreeDlg`) and
  **divorce** (`DivorceInputDlg`/`DivorceAgreeDlg`).
- Status: **IMPLEMENTED (client)**. Marriage is a real feature: proposal → accept → ring exchange
  → ceremony (animation + fireworks) → divorce flow. Server persistence/couple-benefits still to
  be mapped. ANT-RA-001 §4.13 ("UNKNOWN") should be revised.

### 2.6 Backend API surface is small and RPC-style
- Client service classes: `net/php/{GameCopys, GameMember, GameTable, PostBase}.as` and
  `net/server/{BattleServer, CopyServer}.as`.
- Emulator dispatches methods by name, e.g. `GameMember.getNewWeapon` (`emulator.py:1525`),
  `GameCopys.*`, `GameProps.*`. Protocol detail in `protocol.py` (120 lines) — not yet fully read.

### 2.7 Database schema (SQLite, emulator) — CONFIRMED tables
Tables created in `emulator.py:742–787`: `users`, `goods`, `auth_users`, `auth_sessions`,
`admin_users`, `admin_sessions`, `friendships`, `friend_requests`, `resources`, `ledger`,
`chat`, `metadata`. This is the **emulator's** persistence, to be redesigned (not copied) into
PostgreSQL for ANTVERSE. `goods` carries both inventory and equipment via `typeID`/`slot`.

### 2.8 Equipment slot typeID map — CONFIRMED (emulator)
Slot ↔ typeID mapping at `emulator.py:120`, `223`, `2471–2482`: e.g. `7=glove, 8=wing,
11/12/14=weapon`, plus coat/shoes/glasses/ring/necklace/hat/chatframe/dbexpcard/weddingring.
One active item per slot is normalized server-side. Matches ANT-RA-001 §4.4.

## 3. Revisions to ANT-RA-001 parity statuses

| Feature | ANT-RA-001 | ANT-RA-002 (verified) | Note |
|---|---|---|---|
| Level cap 45 | PARTIAL | IMPLEMENTED (emulator) / EXTERNAL for original | `emulator.py:408,418` |
| Battle physics | UNKNOWN | PARTIAL (client) | Turn/wind/poker confirmed; formula TBD |
| PvP | PARTIAL/UNKNOWN | PARTIAL (client) | 2v2 + robot battlefields exist in client |
| Weapon | PARTIAL | PARTIAL | fight box ≤8, types 11/12/14 confirmed |
| Marriage | UNKNOWN | **IMPLEMENTED (client)** | full wedding + divorce subsystem |
| PvE/Copy | IMPLEMENTED/PARTIAL | IMPLEMENTED (wiring) | data-driven, coin+exp reward |

## 4. Open research gaps (carried forward, re-prioritized)

1. **Battle core** — read `Battlefield.as` end-to-end: turn order, aim/power input, wind effect,
   gravity, collision, damage formula, rage/anger, the poker/card mechanic's effect, win/draw/
   timeout conditions, reconnect. (P0, critical)
2. **Weapon stats/skills** — `StaticFightGoods.as`, `SkillDataList.as`, `FightGoodsData.as`:
   weapon attributes, skills, cooldowns, how equipment/stats feed damage. (P0)
3. **PvP room flow** — `BtHallScreen`, `BtSeekRoomDlg`, `BtRoom`, `BattleServer.as`: matchmaking,
   room create/join/invite, 1v1 vs 2v2, server authority. (P0)
4. **Character stats → combat** — how level/equipment translate to HP/attack/etc. (P0)
5. **CopyGame flow** — waves, boss, difficulty, drop rate, star rating. (P1)
6. **Enhancement/synthesis** — `strengthen`/`synthesis` goods fields: formulas, success/fail,
   materials, cost, cap. (P1)
7. **Economy/shop** — currencies, premium flow, shop categories. (P1)
8. **Guild** — client guild screens vs admin data-only. (P1)
9. **Marriage server/benefits** — persistence, couple bonuses, ranking. (P1)
10. **Confirm the two decompiled trees are identical.** (P2)

## 5. Method / integrity notes
- No files in `~/antwars-emulator` were modified during this audit (read-only inspection).
- All claims cite local `file:line`. Where a mechanism was not opened, it is marked TBD/UNKNOWN
  rather than guessed.
- The emulator's convenience behaviors (all stages unlocked, battle outcome stubbed, starter
  weapon pre-equipped) are emulator affordances, **not** original-game rules.
