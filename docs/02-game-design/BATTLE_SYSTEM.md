# BATTLE_SYSTEM — ANTVERSE (Draft)

**Status:** DRAFT v0.1 — grounded in code audit (RA-006) + gameplay video. The **exact numeric
damage formula is server-authoritative and NOT present in the decompiled client**, so ANTVERSE must
design its own (clean-room). This doc specifies the *structure, inputs, stat model, and protocol*
that are evidenced, and marks the formula itself as a design task.

Evidence sources (local clone `~/antwars-emulator`, cite = `file:line`):
- Client: `decompiled/scripts/com/boyaa/antwars/...`
- Videos: `youtu.be/5GNg_1oqHlk` (PvP 2v2), `NlHLCUv1s28` + `OShBUFG-UDE` (expedition PvE).
- See `docs/03-reference-research/GAMEPLAY_OBSERVATIONS.md`.

---

## 1. Core model (CONFIRMED)

Turn-based **artillery** combat (Gunbound-style): aim by **angle + power (0–100)**, affected by
**wind**; alternating turns until a side's HP reaches 0. Modes seen: **1v1/2v2 PvP** and **PvE incl.
4-player co-op** (same engine).

**The server is authoritative.** The client sends shot *intent*; the server resolves trajectory,
collision, and damage, then pushes results. Proof:
- `Battlefield.dropHp()` applies damage received from the server: `_loc5_.hp -= param1[1]`
  (`view/screen/battlefield/Battlefield.as:1068`). `param1[0]`=target siteID, `param1[1]`=damage.
- Lethal rule: if the target is the protected site and `hp <= dmg`, `hp = 1` (can't drop below 1
  in that case) — `Battlefield.as:1062–1065`.
- Landing point comes from the server: `BattleServer.onBombPoint` (`Battlefield.as:179`).
- The damage **number is never computed client-side** — the client only displays `dropHpView`.

> **ANTVERSE rule:** replicate server authority. Client → `{angle, power, weaponOnlyID, skillId?}`;
> server → trajectory + per-target damage + effects. Never trust client damage.

## 2. Turn / round flow (CONFIRMED + video)

- Per-round **wind** value is pushed by the server and shown center-top of the HUD
  (`Battlefield.wind`, set from `param1.data.wind` at `Battlefield.as:243`; `updateRound(id, wind)`
  at `:883`). Example observed wind value: `10` (expedition), `0` (PvP).
- **Turn timer** (countdown token) limits each turn (`element/Timer*.as`); "Giliran Anda"/"Giliran
  tembak Anda" prompt marks the active player.
- **Power gauge 0–100** (bottom HUD ruler) + aim angle set the shot. (Exact angle widget TBD.)
- **Anger/Rage meter** is synced by server (`BattleServer.syncAnger`, `Battlefield.as:178`) — charges
  a special (UI `element/AngerMovieClip.as`).
- **Per-round luck draw ("poker"/card + dice):** server-driven `onLuckyDraw` / `onVipLuckyDraw`
  (`Battlefield.as:181–182`); client requests via `luckyDraw()` (`:518`) and `overFlop()` (`:544`).
  Grants a per-round bonus (exact effect server-side; VIP variant exists). Seen on video as a
  card-flip + red die popup between rounds.
- **In-battle item use:** `BattleServer.onUseProp` (`Battlefield.as:183`).
- **End:** `onGameOver` (`:185`), `onAntDropDead` (`:186`) → "Menang/Kalah", then stats + card reward.

## 2a. Projectile physics (CONFIRMED — client) ⭐

The client contains the **ballistic trajectory math** (used for projectile animation + robot aim),
even though hit/damage are server-authoritative. From `helper/MathHelper.getVelocity(dx, dy, angle)`
(`helper/MathHelper.as:96`):

```
velocity = sqrt( 1.2 / (2 * (dx*tan(θ) - dy)) ) * ( dx / cos(θ) )
```

This is the standard projectile solver `v = sqrt( g / (2·(dx·tanθ − dy)) ) · dx/cosθ`, so the
**game's gravity constant g = 1.2** (game units). `dx = target.x − firingPoint.x`,
`dy = firingPoint.y − target.y`, `θ` = launch angle.

Aiming model (robot, `element/RobotCharacterCtrl.as:108–119`): **base angle 45°**, adjusted by the
character's terrain tilt (`character.rotation`) and facing `direction`; the robot adds a random error
`randomWithinRange(0,5) − 2` (≈ `[-2,+3]`) to velocity so it isn't perfect. Player aim sets
`character.angle` + `character.velocity` directly from the power gauge (0–100) and angle input.
**Wind** perturbs the horizontal motion during flight (server resolves the actual landing).

> **ANTVERSE:** reproduce this feel with the same ballistic model and a tunable gravity (~1.2) +
> wind acceleration. Projectile physics is standard mechanics (not a proprietary formula); the
> server remains the authority on where it lands and how much damage it deals.

## 2b. Turn structure, rage, skills & the poker reward (CONFIRMED — RA-006c)

**Turn / seating** (`Battlefield.as`):
- Server pushes `onSetSender{wind, siteID}` each turn — **it sets the active seat and the new wind**;
  client loops seats 0–3 (so **up to 4 combatants**). Team seating: **seats 0,1 = team A, seats 2,3
  = team B** (`gameStart():266–269`); spawn points are **randomised** from the map's `bornPoint` list.
- A **per-turn timer** (`UILayer.timer`) limits the turn; on timeout `timeOverHandle()` ends the turn
  via `sendOvertime()` (`:780–788`). The player may **pass/forfeit** the turn: `onPassBtnHandle()` →
  `giveUp()` (`:804`). Turn sequence: aim → fire (`sendCannonball`) → projectile lands →
  `sendLand()`/`sendMoveToServer()` (`downOkSignalHandle:790`) → `sendComplete()`.
- Limited movement per turn (`sendMove`, op 1002) before firing.

**Rage / anger ("bomb") meter:**
- Server-synced: `syncAnger` sets `UILayer.bomb.bombValue` (`:257–261`). When ready, the player
  spends it via `onBombHandle()` → `selfCharacterCtrl.useAnger()` (`:841`) for a **special attack**.
  (Matches the `AngerMovieClip` HUD element.) There is also a `usePlane()` battle prop (`:846`).

**Skills in battle:** used via a **SkillBox** → `useSkillById(skillId)` / `usePropBySkillBox`
(`:814–838`); some skills are **limited-use per match** (e.g. `skillId==2` capped via `skill_2_count`).
Skill **effect definitions load from server XML** (`skill` / `skilleffect`) into `SkillDataList`;
the client's `trigger()` is a stub returning `-1` (`SkillDataList.as:97`) → **effect resolution is
server-side**. Effect records (`SubSkillData`) carry `condition/target/computemode/porn/lasttime`.

**Hitting an enemy → earn a card flip (the "poker"/luck-draw reward):**
- When your shot's `onBombPoint.hitArr` contains a hit on an **opponent** seat, the client sets
  `canOverturnPoker = true` (`:296–299`). I.e. **landing a hit on an enemy earns you the end-match
  card flip** (encourages aggression).
- End of match: `showResultView()` renders the two team rosters + EXP (`retData.data.list[i] =
  [siteID, exp, …, bonusExp@idx8]`), then `rewardPoker()` opens a `PokerView(canOverturnPoker?1:0)`
  — **flip enabled only if you hit an enemy**, else disabled with `"unPoker"` (`:505–519`). Clicking
  a card → `luckyDraw(n)` → server returns the prize via `onLuckyDraw` (VIP variant when `n≥6`).
  On timeout the card auto-flips, then `backToRoom()` → `overFlop()` (`:542`).

> **ANTVERSE fidelity notes:** keep (a) server-set turn order + per-turn wind, (b) team seating
> 0,1 vs 2,3 generalised to N, (c) a server-synced rage meter spent for a special, (d) the
> "hit an enemy to earn the post-match card draw" rule, and (e) limited move + optional pass.

## 3. Character / equipment stat model (CONFIRMED — authoritative)

Six core attributes, with an authoritative **attribute-id (atid) map** from
`data/model/ShopData.as:addAttributes()` (`atid - 101`):

| atid | Attribute | Notes |
|---|---|---|
| 101 | **Defense** | mitigates incoming |
| 102 | **Attack** | primary offense |
| 103 | **Nimble** (agility) | likely turn/accuracy/evasion |
| 104 | **Lucky** (luck) | likely crit / luck-draw influence |
| 105 | **Armor** | flat mitigation (separate from defense) |
| 106 | **Damage** | added damage |
| 107 | **Best** (quality) | special/quality flag |

- Each item attribute is stored as a **range `[lower_value, high_value]`** (`ShopData.as:370–399`) →
  item stats are **rolled within a min–max band** (explains gear variance). ANTVERSE: model item
  instances as a template + rolled values within the template's ranges.
- **Aggregation** (`data/GoodsList.as:197–219`) over equipped items (`place == 1`):
  - `total.attack += item.attack + item.attackLevel * 10`
  - `total.defense += item.defense + item.defenseLevel * 10`
  - `total.nimble += item.nimble + item.nimbleLevel * 10`
  - `total.lucky  += item.lucky  + item.luckyLevel  * 10`
  - `total.damage += item.damage + item.annexDamage`
  - `total.armor  += item.armor  + item.annexArmor`
  - `total.strengthenNum += item.strengthenNum`
  - **+10 per enhancement level** on attack/defense/nimble/lucky (ties to the refine/"Memperkuat"
    system). `annexDamage`/`annexArmor` = bonus/attached values (gems/sockets?).
- **Set/suit bonus:** `SuitDataList.getSuitAttribute()` adds to indices 0–5 on top
  (`GoodsList.as:219`). ANTVERSE: support equipment set bonuses.

## 4. Weapons, firing modes & skills (CONFIRMED structure)

- **Fight box = up to 8 weapons** carried into battle (`emulator.py:394`); switch during battle via
  `GameProps.exchange_fight_weapons` (`emulator.py:1678`) / `BtSkillDlg` + `WeaponChangeManager`.
- **Fight weapon data** `FightGoodsData` fields: `name, info, price, expendForce, frame, type`
  (`data/model/FightGoodsData.as:6`). **`expendForce`** = force/energy cost to fire a weapon
  (ties to the energy meter). Weapon attack/damage come from the equipped-weapon's item stats (§3),
  not from FightGoodsData.
- **Firing modes 1x/2x/3x = number of projectiles in the shot.** `sendCannonball(weapon, angle,
  power, projectileArray, mode)` (opcode 1005, `SendCmd.as:336`) writes a **variable-length array**
  where each entry is **7 ints**. A 3x spread sends 3 entries, 1x sends 1. So multi-shot is modeled
  as N sub-projectiles in one cannonball message (each with its own 7-int data).
- **Skill system** (`data/model/skill/SkillData.as`, `SubSkillData.as`):
  - `SkillData`: `ID (skid)`, `secode`, `name`, `odds (skrate)` = **proc chance %**,
    `value (addvalue)` = effect magnitude.
  - `SubSkillData` (effect by `secode`): `triggerType (condition)`, `target`, `computemode`,
    `porn` (percent), `lasttime` (duration), `lastType`; active effect codes
    107/108/109/110/111/112/123/124. → a **buff/debuff/DoT effect system** with trigger conditions,
    targeting, a **compute mode**, percent, and durations. The `computemode` field confirms the
    numeric resolution is parameterized and (for ANTVERSE) belongs on the server.

## 5. Damage resolution — DESIGN TASK (formula not in client)

What is known: inputs = shooter stats (§3) + weapon/skill (§4) + shot (angle/power) + wind +
luck-draw bonus + anger specials; output = a damage integer per hit the server sends to `dropHp`,
plus triggered skill effects. The **formula/coefficients are server-side and absent from the repo**.

**ANTVERSE's own clean-room formula is designed in →
[`BATTLE_DAMAGE_MODEL.md`](./BATTLE_DAMAGE_MODEL.md) (RA-006d).** Summary: per-shot = N projectiles;
each resolves `base(Attack,Damage,weapon) × blastHitQuality(d,R) × crit(Lucky vs Nimble) ×
rage × skill`, then mitigation `flat Armor → %Defense (diminishing)`, variance, floor ≥ 1, with the
"can't drop below 1 HP under protection" rule. All coefficients live in content-versioned
`battle_balance` config. The doc includes defaults, a worked example calibrated to the observed
result screen (~2473 dmg), acceptance criteria, and test vectors.

## 6. BattleServer protocol surface (CONFIRMED — opcodes)

Binary socket protocol (`net/server/BattleServer.as`, `SendCmd.as`). Opcodes observed:

**Client → server (send):**
| Op | Call | Meaning |
|---|---|---|
| 1002 | `sendMove(path[], x, steps)` | move along a (compressed) path, limited per turn |
| 1005 | `sendCannonball(weapon, angle, power, projArray[7-int…], mode)` | **fire** (multi-shot = N entries) |
| — | `sendLand()`, `sendOvertime()`, `sendComplete()`, `giveUp()` | projectile landed / turn timeout / done / forfeit |
| — | `luckyDraw(n)` (n<6 normal, n≥6 VIP), `overFlop()` | per-round card luck-draw / flip card |
| — | `sendUseProp(id)`, `buyPayProp(id)`, `cancelPayProp(id)` | use item / **buy paid item mid-battle** |
| — | `sendDeductionHP()`, `sendMsg(txt)`, `SendFace(id)` | hp-deduct ack / in-battle chat / emote |
| — | `netDelayTest()`, `updateDelayTime(t)` | **built-in latency measurement** |
| — | `sendRankFightResult`, `getRankTop50`, `getRankFightHistory`, `getRankReward`, `getRankSomeOneEquip` | **ranked arena** |

**Server → client (recv, opcode):**
`otherMove(1007)`, `onSetSender(1008)` **=authoritative turn order**, `syncAnger(1103)`,
`onBombPoint(1010)` **=authoritative landing point**, `onGameOver(1006)`, `onPlayerLeave(7)`,
`onLuckyDraw(1015)` / `onVipLuckyDraw(3005)`, `addLuckydrawGood(3024)` (draw awards items),
`onUseProp(1014)`, `onRecv_buy(1019)`, `onAntDropDead(3006)`, `onLoadMapOverTime(1017)`,
`onChatMsg(3)`, `onFace(4)`, `onRobotCome(38)`/`onStartRobot(39)` (bots),
`on2v2RobotGameStart(1207)`/`on2v2GameTimeOut(1208)`/`onFightData(1204)` (**2v2**),
ranking `onRankTo50(3053)` … `onRankSomeoneEquip(3059)`.

**Reading:** the server owns turn order (1008), trajectory/landing (1010), damage (via dropHp),
anger, game-over, and the luck draw. The client sends intent (move 1002, fire 1005) + acks
(land/overtime). Latency is explicitly measured (netDelayTest). Note in-battle **monetization**
(`buyPayProp`) and a **ranked arena** subsystem (fight result/history/reward + inspect opponent gear).

> ANTVERSE realtime design maps these to Nakama match messages. Co-op (4-player) ⇒ the match must
> support N participants with server-ordered turns and per-client authority. See
> `docs/04-architecture/REALTIME_ARCHITECTURE.md` (to be written).

## 7. Open research gaps (carry to NEXT_TASKS)
1. Exact damage/mitigation/crit math (server-side; design ours; validate feel vs video).
2. Meaning/units of `computemode`, `porn`, `secode` effect codes; full skill catalogue (`SkillDataList`).
3. ~~Firing-mode (1x/2x/3x) mechanism~~ **ANSWERED:** N projectiles in the cannonball array (§4).
4. ~~Projectile trajectory math~~ **ANSWERED:** ballistic, g=1.2, `v=√(g/(2(dx·tanθ−dy)))·dx/cosθ` (§2a).
5. ~~Rage/poker mechanics~~ **ANSWERED (§2b):** rage = server-synced "bomb" meter → `useAnger`
   special; card draw gated by hitting an enemy; exact *bonus values* still server/XML-driven (gap).
6. ~~Turn timeout/pass~~ **ANSWERED (§2b):** per-turn timer → `sendOvertime`; pass → `giveUp`.
   Still open: exact **timer length** (server/config) and **reconnect** — `onPlayerLeave` only shows
   self kicked to HALL (`:320–324`); mid-match rejoin not evidenced (verify).
7. Skill **effect-code semantics** (107–124) + values — load from server XML; content not in repo.
8. Nimble/Lucky exact combat roles (turn order? accuracy? evasion? crit?) — server-side.
9. Co-op (4p) turn ordering + monster AI (`CopyMonsterRole`, `CopyServer` PvE path).
10. Ranked-arena rules (matchmaking, seasons, rewards) — opcodes 3053–3059 → own `PVP_SYSTEM.md`.

## 8. ANTVERSE implications (summary)
- Server-authoritative battle match (Nakama), turn-based, N-participant (1v1 / 2v2 / up-to-4 co-op).
- Stat model: Attack, Defense, Nimble, Lucky, Damage, Armor (+ quality), rolled item ranges,
  +10/enh-level, set bonuses, gem/annex bonuses.
- Weapons: ≤8 fight box, per-shot `expendForce`, firing patterns, proc-based skills with effects.
- All damage/economy outcomes computed and config-driven on the server; client sends intent only.
