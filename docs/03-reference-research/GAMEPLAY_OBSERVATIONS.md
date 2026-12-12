# GAMEPLAY_OBSERVATIONS — ANTVERSE

Behavioral notes about how Perjuangan Semut *plays*, inferred from the decompiled client and
emulator. Each note cites evidence and marks confidence. This is for understanding feel/flow — not
for copying implementation.

> Status: STARTED. Most combat observations are inferred from class structure, not yet from a
> full read of the logic. Confidence is marked. Replace inferences with verified notes as the
> deep audit proceeds, and gather original gameplay video (EXTERNAL) to confirm feel.

## VERIFIED FROM GAMEPLAY VIDEO (owner-provided) — confidence: HIGH
> Source: `https://youtu.be/5GNg_1oqHlk` "PERJUANGAN SEMUT MVP INDO 4" (vania vansiska, 357s,
> 712x480 Bandicam capture). Downloaded to `~/antverse-research-cache/pvp-5GNg_1oqHlk/`
> (reference-only, logged in IP register). Frames extracted with ffmpeg and inspected directly.
> Timestamps below are `t=` seconds into the video.

**Match flow observed end-to-end:**
room/lobby → **2v2 team artillery battle** in a forest/tree arena with platforms → per-turn
card/dice bonus popups → damage trades → `t=300s` **"MENANG" (win)** banner → result/stats screen
→ **card-flip reward** screen → return to town/equipment screen.

**This is a 2v2 team PvP** (not 1v1). At `t=84s` four nameplates are shown:
- Our team: `Flush♥mvp` HP 5953/5953, `vania♥mvp` HP 5873/6165.
- Enemy team: `Isan♥mVp` 7909 max (shown 0/7909 = KO'd), `Noyex♥mVp` 5228/5978.

**HUD confirmed:**
- **Power gauge = 0–100** horizontal ruler along the bottom (ticks 0,10,…,100) — `t=136s` bottom strip.
- **Wind indicator = large number centered at top** (value `0` at `t=136s`) between the team HP bars.
- **HP is in the thousands**, per-character HP bars top-left (ours) and top-right (enemy).
- **Turn/time token**: a circular counter (e.g. `5`) appears center-top (`t=84s`) — turn timer/countdown.
- **"Giliran Anda" ("your turn")** banner on the player's turn (`t=56s`, and repeatedly).
- **Weapon bar (fight box)** of multiple weapon icons bottom-right, with an `X`/count — matches the
  ≤8 weapon loadout from code.
- **Big round dial** bottom-right = aim/fire control. Small decimals near the shooter (`0.8`, `2.4`,
  `0.6`) seen during aiming — likely angle/power fine value (UNVERIFIED exact meaning).
- **Chat channels** bottom-left tabs: **Umum (general) · Dunia (world/global) · Sistem · Serikat
  (guild) · Chat** — confirms global + guild chat.
- Damage numbers pop on hit (orange), e.g. `t=136s`.

**Card / "poker" mechanic (answers the open question):** between rounds a popup appears with
**playing cards + a red die** (`t=82–88s`, `t=146–148s`, `t=36–50s` a circular card wheel) — a
per-round **luck draw** (card flip + dice) that grants a bonus. This matches the code's
`overturnPoker(cardNum)` / `autoTurnCard`. Exact effect (damage buff, extra turn, etc.) still
UNVERIFIED — needs the `Battlefield.as` logic read.

**Result screen (`t=303s`, "hasil saya / MENANG win") — post-battle stats:**
- `Level: LV 50`  ← **all players are LV 50. The real level cap is ≥50, NOT the emulator's 45.**
- `Lukai/Bunuh lawan` (damage dealt / kills): `2473 / 0`
- `Persentase kejituan` (accuracy): `86.6%`
- `Dapat Exp` (EXP gained), `Exp adisi` (bonus EXP)
- `Sumbangan pribadi` (personal contribution): `+3`
- `Kehormatan serikat` (**guild honor**): `+2`  ← **PvP feeds a guild-honor currency/score**
- Two rosters: **"Hasil kita"** vs **"Hasil lawan"**, each 2 players with Level / Peran exp / Pet exp.
  `Pet exp` column implies a **pet/companion** system (NEW lead — investigate).
- Reward after result = **flip face-down cards** to claim prizes (`t=306–316s`).

## VERIFIED: Weapon enhancement ("Memperkuat senjata") — confidence: HIGH
> Source video: `https://youtu.be/vsK42o6pJ_A` "F2P REFINE +12 GAME JADUL PERJUANGAN SEMUT"
> (215s, 360p). Frames at `~/antverse-research-cache/enh-vsK42o6pJ_A/`.
- A **forge screen with multiple tabs**: **Memperkuat** (strengthen/refine), **Transfer**,
  **Melebur** (meld/smelt), **Melepas** (detach/unsocket). (`t=120s`)
- Center shows the weapon with a **ring of ~6 gem/socket nodes** around it — likely a
  gem-embedding/socket system alongside numeric refine (exact split TBD).
- Refine consumes a **stone material** (bottom-left gem icon) + **currency** (top bar), via a
  big **"Memperkuat"** button. Right panel = inventory + double-click instructions.
- Success popup **"Berhasil memperkuat — [senjata] ditingkatkan ke Lv.X"** (`t=198s`). Weapon
  reaches **+12** (video title; reached via repeated attempts → strongly implies **RNG success
  rate**, failure case not shown on video). "F2P" framing = achievable without paying.
- **Implication:** weapon has an enhancement **level (+N)** that raises its stats, plus a probable
  socket/gem layer. Confirms the `goods.strengthen` field (ANT-RA-001 §4.14) is a real, deep system.

## VERIFIED: Expedition ("Ekspedisi") — confidence: HIGH  ← was UNKNOWN
> Source video: `https://youtu.be/NlHLCUv1s28` (298s, 360p). Frames at
> `~/antverse-research-cache/pve-NlHLCUv1s28/`. The screen literally reads **"Tugas selesai —
> Ekspedisi"** (`t=286s`), confirming the feature name.
- **Expedition lobby / stage-select** (`t=40s`): pick a **team of up to 3 ants** (character slots
  with HP bars on the left) → a **stage map with numbered nodes + star ratings** on the right →
  reward preview list → **"Mulai"** (start) button.
- Combat uses the **same turn-based artillery engine** as PvP, but **vs monsters** ("Giliran Anda
  menembak" prompts throughout). The player fights with a team.
- **Multi-stage campaign**: several consecutive battles across **different themed maps** (underwater/
  coral → night-sky/mountains). Each stage cleared → **"Menang"** banner → stage rewards → next stage.
- A **boss** appears near the end (`t=246s`), then final **"Menang"**.
- Completion reward = **"Rampasan perang"** (war spoils): a **timed card-flip** grid (countdown
  07→00) — same card-reward mechanic as PvP.
- **Implication:** Expedition is a real, FULL feature — a staged PvE campaign (team of 3, map
  progression, stars, boss, card rewards) reusing the core battle engine. Remove its "UNKNOWN" tag.

### Expedition — multiple types, difficulty tiers, and 4-player CO-OP
> Extra source: owner video `https://youtu.be/OShBUFG-UDE` ("ngarai ahli", 423s) +
> owner note + web articles. Frames at `~/antverse-research-cache/exp-ngarai-OShBUFG-UDE/`.
- There are (per owner) **three expeditions**: **Selir**, **Lebah/Labah**, **Ngarai Siluman**.
  (Names may map to in-game areas; "Selir" hunt = **Hutan Kabut / Misty Forest**, hunting the
  **Selir** butterfly-queens — level ≥11, costs **8 energy**, 3 obstacle stages, per web article.)
- Each expedition has **difficulty tiers** — e.g. **"ahli" (expert)** seen in this video (title
  "ngarai ahli").
- **"Ngarai Siluman" (Demon Gorge) is a 4-player CO-OP PvE** run. The top HUD shows **4 ally HP
  bars** (e.g. 2661/3463, 3217/4631, 4167/4396, 3224/4224) fighting monsters, incl. a tanky
  enemy at **44000/44000 HP** (boss). Wind indicator = **10** that round. (`t=24s`)
- Same turn-based artillery engine; "Giliran tembak Anda" turn prompts; ends **"Menang"** →
  team display → **"Rampasan perang"** timed card-flip loot (`t=412–420s`).
- **Platform note:** this capture runs the **Facebook browser version** —
  URL `apps.facebook.com/idant_wars/` (app id "idant_wars"). Useful IP/branding context.
- **Implication for ANTVERSE:** expeditions = a family of PvE modes differing by theme, team size
  (solo-with-AI vs **4-player co-op**), and difficulty tier. Co-op PvE is a first-class feature,
  not just solo. This raises matchmaking/party + co-op authority requirements for the battle engine.

## Combat (artillery / turn-based) — confidence: HIGH
> Corroborated by TWO independent sources: (a) decompiled client code, and (b) external public
> descriptions of the original game (see EXTERNAL refs §bottom). Core model = **Gunbound-style
> turn-based artillery**.
- A battle is **round/turn-based**: players shoot **alternately** until one side's HP reaches 0
  (EXTERNAL). In code, `Battlefield.updateRound(id, wind)` is called per round
  (`Battlefield.as:883`), with turn timers (`TimerSecond/Minute/View.as`).
- Aiming = **angle + power** (EXTERNAL, confirmed). Precise tactical lore: when wind blows away,
  raise angle (~79°); when toward, lower (~77°) at the same power — i.e. **wind shifts projectile
  trajectory, and higher angle = greater wind influence**.
- **Wind** is a per-round battlefield variable pushed from server data (`Battlefield.as:95,243`).
- Weapons are **themed projectiles** (bazooka, missile, watermelon, durian, hornet-nest, …)
  (EXTERNAL) — consistent with the ≤8-weapon fight box (`emulator.py:394`).
- Still TO VERIFY from code: exact aim/power input widget, gravity/collision, damage formula.
- Each combatant has **HP** (`HpBar`, `HPNumberView`, `dropHpView`), an **energy** meter
  (`EnergyBar`), and a **rage/anger** meter (`AngerMovieClip`) — rage likely charges a special.
- A **poker/card flip** mechanic sits on the battlefield (`overturnPoker(cardNum)`,
  `autoTurnCard`) — likely a per-turn bonus/random modifier. Effect: TO VERIFY.
- Weapons fire projectiles; monsters have **typed projectiles** with distinct motion
  (spittle, eye, cobweb, dragon, stone, fireball, stab, catapult) — suggests varied arcs/effects.
- Players bring a **loadout of up to 8 weapons** into battle (fight box, `emulator.py:394`),
  switchable during battle (`exchange_fight_weapons`, `emulator.py:1678`).
- **Firing modes** (web article): a shot can be **tembak 3x** (spread of 3 projectiles), **tembak
  2x** (1 projectile fired twice, no spread), **tembak 1x** (fewer projectiles), or a single plain
  shot — i.e. weapons/skills offer selectable multi-shot patterns. (VERIFY exact rules in code.)
- Defeating enemies grants **EXP + honor points** (web article) — ties into the guild-honor stat
  seen on the PvP result screen.
- Modes seen: **robot battle**, **2v2 team battle** (`Robot2vs2Battlefield.as`), and PvE copy
  stages. 1v1 PvP: TO VERIFY via `BtRoom`/`BattleServer.as`.

## Progression — confidence: HIGH (emulator values)
- Level 1→45, EXP thresholds in `LEVEL_EXPS` (`emulator.py:408`). First few: 0, 600, 1560, 3000,
  4980, 7680, 11340, 16320, 23040, 31980, 43800. Treat as emulator values pending original confirm.

## PvE loop — confidence: MEDIUM
- Pick a copy stage → spend **15 energy** → fight monster(s) on a map → on win, claim **coin + EXP**
  (`copy_prize`, `emulator.py:1698`). Stage unlock gated by "grade" (emulator unlocks all).
- Entering certain stages requires a **weapon equipped in the weapon slot** (`getWeapon().place==1`
  gate, noted at `emulator.py:721`).

## Social & meta — confidence: HIGH (emulator)
- Friends: search → request → accept → (remove). Chat persists with timestamps.
- Marriage: propose → accept → exchange rings → ceremony (animation + fireworks); divorce supported.

## Lobby / world — confidence: LOW (needs screenshot/video)
- "Island lobby" with avatar display and social-game UI (README screenshot
  `emulator/spike-ruf/cdp18_lobby.png`). Building interactions / navigation: TO VERIFY.

## Open questions
1. ~~Is aiming angle+power? Does wind modify the shot?~~ **ANSWERED:** angle+power; power gauge
   0–100; wind indicator center-top; wind shifts trajectory (higher angle = more wind effect).
2. ~~What does the poker/card flip do?~~ **PARTIALLY ANSWERED:** it's a per-round card+dice luck
   draw (confirmed visually). Exact bonus effect still needs `Battlefield.as`.
3. ~~1v1 or 2v2?~~ **ANSWERED: 2v2 team** in this video. (1v1 mode may also exist — verify.)
4. ~~Original level cap?~~ **ANSWERED: ≥50** (all players LV 50). Emulator's 45 is wrong for prod.
5. Turn length / shots per turn / draw / timeout rules. (open — timer token seen, value TBD)
6. PvE: single screen vs waves; boss; star rating. (open)
7. **Pet/companion system** — "Pet exp" column on the result screen implies pets exist. (NEW, open)
8. Guild-honor ("Kehormatan serikat") economy — how it's earned/spent. (NEW, open)
9. Exact meaning of the on-aim decimals (`0.8`, `2.4`). (open)

## EXTERNAL references (behavioral corroboration)
- Owner-provided PvP gameplay video: `https://youtu.be/5GNg_1oqHlk` — title fragment seen:
  "PERJUANGAN SEMUT MVP INDO 4". (Not machine-readable by current tooling; needs human notes or
  screenshots to extract exact numbers/UI.)
- Public descriptions confirm Gunbound-style turn-based artillery with angle/power aiming, wind
  trajectory effect, alternating shots until HP=0, and themed weapons (bazooka/missile/watermelon/
  durian/hornet-nest). Sources:
  - robbyblackcrown.blogspot.com — "Cara Bermain dan Menembak Lawan Perjuangan Semut Secara Akurat"
  - kaskus.co.id thread — "pengalaman bermain game perjuangan semut di facebook"
  - kotakgame.com — nostalgia Facebook games feature
