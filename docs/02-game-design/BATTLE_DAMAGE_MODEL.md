# BATTLE_DAMAGE_MODEL — ANTVERSE (Original Design)

**Status:** DESIGN v0.1 (RA-006d). This is ANTVERSE's **own** damage model. The original game's
formula is server-side and absent from the reference (see `BATTLE_SYSTEM.md` §5), so nothing is
copied — this is designed from the *confirmed stat model + confirmed projectile physics* and tuned
to match observed feel (HP in thousands, per-match damage ~2.5k at ~86% accuracy).

**Principles**
- **Server-authoritative & deterministic.** The server computes every number; given the same inputs
  + RNG seed it is reproducible (for replays/anti-cheat). Client sends intent only.
- **100% config-driven.** Every constant below lives in content-versioned battle config
  (`battle_balance@version`), never hard-coded. Values here are *defaults to tune*, not final.
- **Grounded in confirmed facts:** 6 stats (Attack/Defense/Nimble/Lucky/Damage/Armor + quality),
  item stats rolled in ranges with +10/enh-level & set bonuses (`BATTLE_SYSTEM.md` §3); ballistic
  physics g≈1.2 (§2a); firing mode = N projectiles (§4); rage "bomb" special (§2b); skill procs via
  `odds`/`value` (§4); post-match card draw gated by landing a hit (§2b).

---

## 1. Stat roles (design decision)

| Stat | atid | Combat role in ANTVERSE |
|---|---|---|
| **Attack** | 102 | Primary offense — scales raw damage. |
| **Damage** | 106 | Flat bonus damage added to raw (weapon/gear + `annexDamage`). |
| **Defense** | 101 | **% mitigation** with diminishing returns. |
| **Armor** | 105 | **Flat** per-hit damage reduction (applied before Defense%). |
| **Lucky** | 104 | **Crit chance** (+ crit magnitude a little); also biases luck-draw tier. |
| **Nimble** | 103 | **Evasion** (glancing hits) + **turn-order priority**; soft-counters crit. |
| *Best/quality* | 107 | Item quality tier → widens the item's rolled stat ranges (not a direct combat term). |

Rationale: Attack/Damage split lets gear give either multiplicative (Attack) or flat (Damage)
offense; Defense/Armor split mirrors the two confirmed mitigation stats (percent vs flat); Lucky and
Nimble form an offense/defense luck pair (crit vs evade), and Nimble doubles as turn priority to give
agility builds identity.

## 2. Per-hit pipeline

A shot produces **N projectiles** (mode 1x/2x/3x). Each projectile resolves independently against
whatever target(s) its blast overlaps, then damages are summed per target.

For one projectile hitting one target:

```
# 1. Base offense (attacker)
base      = WEAPON_BASE[weapon]                      # weapon's own base
          + Attack  * K_ATK                          # default K_ATK = 1.0
          + Damage                                   # flat gear/annex damage
base      = base * MODE_SPLIT[mode]                  # 1x=1.00, 2x=0.62, 3x=0.45 (per projectile)

# 2. Hit quality from blast proximity (physics, not aim-RNG)
#    d = distance from projectile impact point to target center; R = weapon blast radius
hitQ      = clamp( 1 - (d / R) ^ FALLOFF_P , HIT_MIN , 1 )    # direct hit→1, edge→HIT_MIN(e.g.0.25)
#    projectile that lands with d > R deals 0 to that target

# 3. Evasion (defender Nimble) — chance of a glancing hit
pEvade    = clamp( (Nimble_def - Nimble_atk) / (Nimble_def + K_NIM) , 0 , EVADE_CAP )   # e.g. cap .35
if roll < pEvade: hitQ = hitQ * GLANCE_MULT          # glancing (e.g. 0.5), not full dodge

# 4. Crit (attacker Lucky vs defender Nimble)
pCrit     = clamp( BASE_CRIT + Lucky_atk/(Lucky_atk+K_LUCK) - Nimble_def/(Nimble_def+K_LUCK) , 0 , CRIT_CAP )
critMult  = 1 + (CRIT_BONUS + Lucky_atk * CRIT_SCALE)      # e.g. base +0.75
critMult  = (roll < pCrit) ? critMult : 1

# 5. Multipliers (rage / skills / luck-draw buff)
raw       = base * hitQ * critMult * rageMult * skillDmgMult

# 6. Mitigation (defender) — flat Armor then % Defense (diminishing)
afterArmor = max( raw - Armor * K_ARMOR , raw * MIN_PEN )   # MIN_PEN floor, e.g. 0.10
defPct     = Defense / (Defense + K_DEF + LEVEL_DEF * level_def)   # diminishing returns
final      = afterArmor * (1 - defPct)

# 7. Variance + floor
final      = round( final * randIn(1-VAR, 1+VAR) )         # VAR e.g. 0.05
final      = max(final, MIN_DMG)                            # MIN_DMG = 1
```

Per target: `totalDamage = Σ projectile finals`. HP applies via the confirmed rule
(`BATTLE_SYSTEM.md` §1): `hp = max(hp - totalDamage, protected ? 1 : 0)`.

## 3. Rage special, skills, DoT

- **Rage ("bomb"):** when the server-synced meter is full and the player triggers it, that shot uses
  `rageMult = RAGE_MULT` (e.g. 2.0) and/or a special weapon profile; meter resets. Meter gains are
  config: `+RAGE_ON_HIT` when you hit, `+RAGE_ON_TAKE` when hit.
- **Skill proc:** each equipped skill has `odds` (proc %) and `value`. On a qualifying event
  (`SubSkillData.condition`), roll `odds`; on success apply `value` via `computemode`
  (flat add / % of raw) to `target` (self/enemy/area). `skillDmgMult` folds in on-hit damage skills.
- **Status effects (buff/debuff/DoT):** `lasttime` = duration in **turns**; `porn` = percent
  magnitude; types (confirmed active codes 107–124) map to ANTVERSE effects: poison/burn DoT,
  attack↑/↓, defense↓, stun/skip-turn, shield, heal-over-time. Resolved server-side at turn ticks.

## 4. Default config (tune, don't treat as final)

```
K_ATK=1.0  K_ARMOR=1.0  K_DEF=600  LEVEL_DEF=8  MIN_PEN=0.10
HIT_MIN=0.25  FALLOFF_P=1.5  GLANCE_MULT=0.5
BASE_CRIT=0.05  CRIT_CAP=0.60  CRIT_BONUS=0.75  CRIT_SCALE=0.0002  K_LUCK=500  K_NIM=400  EVADE_CAP=0.35
MODE_SPLIT = {1x:1.00, 2x:0.62, 3x:0.45}
RAGE_MULT=2.0  VAR=0.05  MIN_DMG=1  GRAVITY=1.2
WEAPON_BASE / R(blast radius) : per weapon in content
```

### Worked example (sanity vs video)
Attacker: `WEAPON_BASE=300, Attack=400, Damage=120` → base(1x)=`300+400+120=820`.
Target: `Defense=300, Armor=80, level=50`. Direct hit (hitQ=1), no crit, no rage.
- afterArmor = `820 − 80 = 740`
- defPct = `300/(300+600+8·50) = 300/1300 = 0.231`
- final ≈ `740 × 0.769 ≈ 569`
On crit (×1.75): base→`1435` → afterArmor `1355` → `×0.769 ≈ 1042`.
→ With ~86% accuracy over a multi-round 2v2, cumulative ≈ 2.2–2.6k damage — consistent with the
observed result screen (`2473`). HP pools ~6k survive ~8–12 clean hits → multi-round matches. ✓

## 5. Acceptance criteria
1. **Server-authoritative:** client-sent damage is ignored; all values computed server-side.
2. **Deterministic replay:** same inputs + seed → identical damage (unit-tested).
3. **Monotonicity:** ↑Attack/Damage ⇒ ↑dmg; ↑Defense/Armor ⇒ ↓dmg taken; ↑Lucky ⇒ ↑crit rate;
   ↑Nimble(def) ⇒ ↓crit taken & ↑evade. Verified by property tests.
4. **Bounds:** `final ≥ 1`; `defPct < 1` always (no full immunity); `pCrit ≤ CRIT_CAP`;
   `pEvade ≤ EVADE_CAP`; protected target never dies below 1 HP.
5. **Blast model:** direct hit = full; beyond radius R = 0; smooth falloff between.
6. **Multi-shot:** N projectiles each resolve; Σ matches expected; 3x can out-damage 1x only if
   multiple projectiles connect.
7. **Config-driven:** changing `battle_balance` version changes outcomes with no code change.

### Test vectors (to encode as fixtures)
| Case | Setup | Expected |
|---|---|---|
| T1 clean hit | example §4.1 | 569 ± VAR |
| T2 crit | example + crit | 1042 ± VAR |
| T3 edge blast | d = R | 0 (or HIT_MIN·… if d<R) |
| T4 glance | evade roll hit | ≈ half of T1 |
| T5 heavy armor | Armor=700 vs base 820 | floor = `820·MIN_PEN=82` before Def% |
| T6 min floor | tiny raw vs huge Def | `final = 1` |

## 6. Open balance questions (→ Phase 2 tuning)
- Exact `WEAPON_BASE`/`R` per weapon; `MODE_SPLIT` to make 1x/2x/3x situationally equal.
- Level-scaling curve for HP & stats (ties to `CHARACTER_DESIGN.md` / progression).
- Whether Nimble also affects aim assist or purely evasion + turn order.
- Rage meter economy; luck-draw buff magnitude; DoT stacking rules.
- PvE monster stat baselines (`CopyMonsterRole`) vs this model.

> Next: validate these curves against more gameplay footage, then fold agreed values into
> `battle_balance` seed config during Phase 3/5. Keep this doc as the single source for the formula.
