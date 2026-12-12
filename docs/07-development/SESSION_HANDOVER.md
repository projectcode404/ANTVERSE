# SESSION_HANDOVER — ANTVERSE

Append-only log of what each session did, decided, and handed over. Newest first.

---

## Session 008 — 2 December 2026 — RA-006d: ANTVERSE damage model design

**Goal:** Design ANTVERSE's own clean-room damage/mitigation/crit formula.

**Created `docs/02-game-design/BATTLE_DAMAGE_MODEL.md` v0.1** — original design (nothing copied; the
original formula is server-side & absent). Grounded in the confirmed 6-stat model + g=1.2 physics +
N-projectile firing. Defines:
- Stat roles: Attack (scale), Damage (flat), Defense (% diminishing), Armor (flat), Lucky (crit),
  Nimble (evasion + turn priority).
- Per-hit pipeline: `base × blastHitQuality(d,R) × crit × rage × skill` → `flat Armor → %Defense`
  → variance → floor ≥1; Σ projectiles per target; "can't drop below 1 HP under protection".
- Rage special, skill procs (odds/value/computemode), DoT/buff via `lasttime`/`porn`.
- Default config block, **worked example calibrated to the video's ~2473 dmg**, acceptance criteria,
  and test vectors (T1–T6).

**RA-006 (a–d) COMPLETE.** `BATTLE_SYSTEM.md` §5 now points to the damage model doc.

**Next:** `RA-004 WEAPON_SYSTEM.md` (per-weapon base/blast/skills feeding the model), `PVP_SYSTEM.md`
(ranked arena 3053–3059), then Phase-2 balance tuning (weapon bases, MODE_SPLIT, HP/level scaling,
monster baselines). Still open (server-side): exact skill effect values, turn-timer length, reconnect.

**Updated:** `BATTLE_SYSTEM.md`, `NEXT_TASKS.md`.

---

## Session 007 — 2 December 2026 — RA-006c: rage, skills, poker, turns

**Goal:** Effect-code catalogue, anger/rage, luck-draw bonuses, turn timer/reconnect.

**Confirmed (BATTLE_SYSTEM.md → v0.3, §2b):**
- **Rage/anger "bomb" meter** server-synced (`syncAnger`→`bombValue`), spent via `useAnger()` for a
  special (+ a `usePlane()` prop).
- **Per-turn timer** → `sendOvertime()`; player can **pass/forfeit** (`giveUp`). Turn: move(1002) →
  fire(1005) → land(`sendLand`) → `sendComplete`. Team seating **0,1 vs 2,3**, random spawn.
- **In-battle skills via SkillBox** (`useSkillById`); some limited-use per match.
- **Poker/card reward is GATED by hitting an enemy**: a hit sets `canOverturnPoker`; `rewardPoker()`
  enables the flip only then (else `"unPoker"`). Click → `luckyDraw(n)` (VIP when n≥6) → server prize;
  timeout auto-flips. Result screen shows team rosters + EXP (incl. bonus-exp @ list idx 8).
- **Skill effects are server/XML-driven**: `SkillDataList.trigger()` is a stub returning −1 → the
  client only stores definitions; the server resolves effects (codes 107–124 flagged active only).

**Gaps remaining:** skill effect numeric values (server XML, not in repo), turn-timer length,
reconnect policy (`onPlayerLeave` only shows self kicked to HALL — no rejoin evidenced), Nimble/Lucky
combat roles. **Next = RA-006d: design ANTVERSE's own damage/mitigation/crit formula** (uses the
confirmed stat model + g=1.2 physics) with acceptance criteria. Ranked arena → `PVP_SYSTEM.md`.

**Updated:** `BATTLE_SYSTEM.md`, `FEATURE_INVENTORY.md`, `NEXT_TASKS.md`, memory.

---

## Session 006 — 2 December 2026 — RA-006b: BattleServer + trajectory

**Goal:** Read `BattleServer.as` + `RobotCharacterCtrl.as` for trajectory & turn order.

**Big results (CONFIRMED):**
- **Projectile physics is in the client** (`MathHelper.getVelocity`): ballistic,
  **gravity g = 1.2**, `v = √(g/(2(dx·tanθ − dy))) · dx/cosθ`. Robot aims at base **45°** ± terrain
  tilt, with random velocity error `[-2,+3]`. (Hit/damage still server-authoritative.)
- **Firing mode 1x/2x/3x = number of projectiles** sent in `sendCannonball` (op 1005): a
  variable-length array, 7 ints per sub-projectile.
- **Full opcode map** added to `BATTLE_SYSTEM.md` §6: move 1002, fire 1005, turn order 1008,
  landing 1010, luck draw 1015 / VIP 3005 / award-goods 3024, 2v2 1204/1207/1208, chat/emote 3/4,
  bots 38/39, latency 32.
- **Ranking / ranked arena CONFIRMED** (was UNKNOWN): opcodes 3053–3059 — top50, fight
  result/history, rewards, inspect opponent's equipment.
- **In-battle monetization** (`buyPayProp`) and **built-in latency measurement** (`netDelayTest`).

**Status changes:** Ranking UNKNOWN→IMPLEMENTED(client)→parity FULL/Build. Added projectile-physics,
in-battle-monetization, latency rows to inventory.

**Updated:** `BATTLE_SYSTEM.md` (→v0.2), `FEATURE_INVENTORY.md`, `FEATURE_PARITY_MATRIX.md`,
`NEXT_TASKS.md`, memory.

**Next (RA-006c):** effect-code catalogue (`SkillDataList`); anger/luck-draw exact bonuses; turn
timer/reconnect rules; then DESIGN ANTVERSE's damage/mitigation/crit formula + acceptance criteria.
Also: ranked arena deserves its own `PVP_SYSTEM.md`.

---

## Session 005 — 2 December 2026 — RA-006 battle code audit → BATTLE_SYSTEM.md

**Goal:** Audit `Battlefield.as` for the damage formula.

**Headline result:** the **damage formula is server-authoritative and NOT in the decompiled client.**
`Battlefield.dropHp()` just does `hp -= serverDamage` (`:1068`); landing point comes from
`BattleServer.onBombPoint` (`:179`). So ANTVERSE must design its **own clean-room formula** — there
is nothing to copy.

**What the client DID give us (CONFIRMED):**
- **6-attribute stat model** via `ShopData.addAttributes` atid map: 101 Defense, 102 Attack,
  103 Nimble, 104 Lucky, 105 Armor, 106 Damage, 107 Best(quality). Item stats are **rolled ranges**
  `[lower_value, high_value]`. Aggregation in `GoodsList.as:197` adds **+10 per enhancement level**
  (attack/def/nimble/lucky) + **set bonus** (`SuitDataList`) + annexDamage/annexArmor (gem/socket).
- **Skill/effect system**: `SkillData`(odds=proc%, value), `SubSkillData`(condition, target,
  computemode, porn=%, lasttime, lastType; effect codes 107–124) = buffs/debuffs/DoT.
- **Weapon** `FightGoodsData`: `expendForce` (force cost per shot), frame, type; ≤8 fight box.
- **BattleServer protocol** (callbacks `Battlefield.as:176–204`): otherMove, onSetSender, syncAnger,
  onBombPoint, onLuckyDraw/onVipLuckyDraw, onUseProp, onGameOver, onAntDropDead, onChangeWeaponDone;
  requests luckyDraw()/overFlop().

**Created:** `docs/02-game-design/BATTLE_SYSTEM.md` v0.1 (evidence-cited; formula marked as design task).
**Updated:** `FEATURE_INVENTORY.md`, `NEXT_TASKS.md` (RA-006 first pass done; RA-006b opened).

**Next (RA-006b):** read `net/server/BattleServer.as` + `RobotCharacterCtrl.as` (trajectory/turn
order), firing-mode 1x/2x/3x mechanism, effect-code catalogue; then DESIGN ANTVERSE's damage/
mitigation/crit formula with acceptance criteria.

---

## Session 004 — 2 December 2026 — Co-op expedition (Ngarai Siluman) + web research

**Goal:** Analyze `youtu.be/OShBUFG-UDE` (4-player co-op "ngarai ahli") + find expedition articles.

**Verified (HIGH):**
- **Expeditions come in multiple named types** (owner: **Selir, Lebah/Labah, Ngarai Siluman**) and
  **difficulty tiers** (e.g. **"ahli"/expert**). "Selir" = Hutan Kabut hunt (lvl≥11, 8 energy,
  3 stages) per web.
- **Ngarai Siluman = 4-player CO-OP PvE**: top HUD shows **4 ally HP bars** vs monsters incl. a
  **44,000-HP boss**; wind=10; same artillery engine; ends "Menang" → "Rampasan perang" card loot.
- Capture runs the **Facebook version** (`apps.facebook.com/idant_wars/`).

**New combat detail (web):** **firing modes** — tembak 1x / 2x / 3x (spread) selectable per shot.
Defeating enemies grants **EXP + honor points**.

**Architectural implication (IMPORTANT):** co-op PvE ⇒ the battle engine + realtime layer must
support **parties/matchmaking and multi-client co-op authority**, not just 1v1/solo. Factor this
into REALTIME_ARCHITECTURE + battle design.

**Docs updated:** `GAMEPLAY_OBSERVATIONS.md`, `FEATURE_INVENTORY.md`, `FEATURE_PARITY_MATRIX.md`,
`IP_ASSET_REGISTER.md`, `CURRENT_CONTEXT.md`.

**Open:** which of the 3 expeditions is solo-with-AI vs co-op; party size per expedition; firing-
mode exact rules (code); honor-point economy.

---

## Session 003 — 2 December 2026 — Enhancement + Expedition video analysis

**Goal:** Analyze two owner videos: weapon refine (`vsK42o6pJ_A`) and expedition (`NlHLCUv1s28`).

**Verified (HIGH):**
- **Weapon enhancement** = forge with tabs **Memperkuat / Transfer / Melebur / Melepas**, a 6-node
  gem/socket ring, stone+currency cost, weapon **+N refine** (reached **+12**), success popup
  "Berhasil memperkuat" (RNG implied; failure not shown).
- **Expedition ("Ekspedisi")** = staged PvE campaign: pick **team of 3**, stage map with nodes +
  stars, same turn-based artillery engine vs monsters across themed maps, per-stage "Menang" +
  rewards, boss at end, completion → **"Rampasan perang"** timed card-flip reward. **Was UNKNOWN.**

**Status changes:** Expedition UNKNOWN→IMPLEMENTED(observed), parity→FULL/Build. Enhancement
PARTIAL→IMPLEMENTED(observed). New: gem/socket system, forge Transfer/Melebur/Melepas tabs.

**Docs updated:** `GAMEPLAY_OBSERVATIONS.md`, `FEATURE_INVENTORY.md`, `FEATURE_PARITY_MATRIX.md`,
`IP_ASSET_REGISTER.md`, `CURRENT_CONTEXT.md`.

**Next:** RA-006 battle code read (damage formula + poker effect) still outstanding; investigate
forge tab mechanics (Transfer/Melebur/Melepas) + socket system; expedition energy/unlock rules.

---

## Session 002 — 2 December 2026 — PvP gameplay video analysis

**Goal:** Analyze owner-provided PvP video `youtu.be/5GNg_1oqHlk` to verify combat.

**Method (reusable):** installed `ffmpeg` (apt) + `yt-dlp` (standalone binary at `~/.local/bin`).
Downloaded 480p video-only stream to `~/antverse-research-cache/pvp-5GNg_1oqHlk/` (outside repos,
ref-only, logged in IP register). Built labeled contact sheets (`ffmpeg fps=1/2 … tile=5x4`) +
full-res/zoom crops. Inspected frames directly with the Read tool. No captions existed.

**Verified (HIGH confidence):** 2v2 team artillery PvP; power gauge 0–100; wind indicator center-top;
HP in thousands; turn timer + "Giliran Anda" prompt; ≤8-weapon bar; per-round **card+dice luck
draw** (the "poker" mechanic); damage numbers; win banner → stats screen → card-flip reward → town.
Result screen stats: accuracy %, damage/kills, EXP, personal contribution, **guild honor**.

**Corrections/leads:** **level cap ≥50** (not 45) — all players LV 50. New leads: **pet system**
("Pet exp" column), **guild-honor currency**, **chat channels** (Umum/Dunia/Sistem/Serikat/Chat).

**Docs updated:** `GAMEPLAY_OBSERVATIONS.md` (new verified section), `ANT-RA-002` (cap correction),
`FEATURE_INVENTORY.md` (PvP/pet/guild-honor/chat rows), `IP_ASSET_REGISTER.md` (video logged),
`CURRENT_CONTEXT.md`.

**Next:** still do RA-006 (`Battlefield.as`) for the **exact poker-draw effect + damage formula**
(video shows *what* but not the math). Investigate pet system + guild-honor economy.

---

## Session 001 — 2 December 2026 — Project discovery & initialization

**Goal:** Discovery + initialization only. No gameplay code (per owner instruction).

**Done:**
- Surveyed the ANTVERSE repo: it contained only `docs/03-reference-research/antwars-emulator/`
  (README + ANT-RA-001). No code/config/infra.
- Located the reference clone at `~/antwars-emulator` and surveyed it read-only.
- Read `ANT-RA-001_REFERENCE_AUDIT.md` and the folder README.
- Ground-truthed key ANT-RA-001 claims against the local clone (cited `file:line`).
- Created the full `docs/` structure (01-product … 07-development).
- Wrote `CLAUDE.md` (root) and seeded living docs.

**Created/updated docs:**
- `CLAUDE.md`
- `docs/03-reference-research/`: `REFERENCE_INDEX.md`, `FEATURE_INVENTORY.md`,
  `FEATURE_PARITY_MATRIX.md`, `GAMEPLAY_OBSERVATIONS.md`, `IP_ASSET_REGISTER.md`,
  `antwars-emulator/ANT-RA-002_LOCAL_AUDIT.md`
- `docs/07-development/`: `CURRENT_CONTEXT.md`, `SESSION_HANDOVER.md`, `NEXT_TASKS.md`,
  `MVP_ROADMAP.md`

**Key decisions:**
- Treat the **decompiled AS3 client** as the authoritative gameplay reference; the Python
  emulator as server/data/protocol reference (it stubs combat).
- Reclassify **Marriage: UNKNOWN → IMPLEMENTED (client)**; **Battle physics: UNKNOWN → PARTIAL
  (client)**.
- Combat is a turn-based artillery system (wind) with a poker/card mechanic — recorded as the
  critical fidelity path.

**Important findings:** see `ANT-RA-002` §2.

**Handover / next session should:**
1. Deep-audit `Battlefield.as` + weapon/skill data → draft `BATTLE_SYSTEM.md` & `WEAPON_SYSTEM.md`.
2. Confirm the two decompiled trees are identical.
3. Collect original gameplay video (EXTERNAL) to confirm combat feel and level cap.
4. Do NOT start implementation until battle/weapon design is grounded and GDD/PRD updated.

**Risks flagged:** combat fidelity is the biggest unknown; reference repo license not yet reviewed;
emulator values (level cap 45, EXP table) may differ from the original production game.
