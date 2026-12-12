# FEATURE_INVENTORY — ANTVERSE

Observed features of Perjuangan Semut with evidence class and citation. Seeded from ANT-RA-001 and
verified items from ANT-RA-002. **In progress** — unverified rows are explicitly marked.

Classes: IMPLEMENTED · PARTIAL · DATA_ONLY · UNKNOWN · EXTERNAL.
"(emu)" = evidence in Python emulator. "(client)" = evidence in decompiled AS3 client.

| # | Feature | Class | Evidence (local clone) | Notes / gaps |
|---|---|---|---|---|
| 1 | Account / auth / session | IMPLEMENTED (emu) | `emulator.py` tables `auth_users`, `auth_sessions`, `admin_*` (`:757–770`); `test_auth.py` | Email/password login; char-per-account limit unknown |
| 2 | Character data | IMPLEMENTED (emu) | `users` table (`:742`); sex/level/exp/currency/energy/wins/losses | Customization depth unknown |
| 3 | Level & EXP progression | IMPLEMENTED (emu) | `LEVEL_EXPS` (`:408`), `level_from_exp()` cap 45 (`:418`) | Original cap = EXTERNAL |
| 4 | Energy system | PARTIAL (emu) | copy stage cost `COPY_COST=15` (`:350`) | Regen rate/max unknown |
| 5 | Inventory / backpack (goods) | IMPLEMENTED (emu) | `goods` table + fields (`:749`, `:797`); `test_backpack_source.py` | Field semantics partly inferred |
| 6 | Equipment slots + equip/unequip | IMPLEMENTED (emu) | slot↔typeID map (`:120,223,2471`); `test_equipment*.py` | Set bonus/rarity unknown |
| 7 | Avatar rendering from equipment | PARTIAL (emu) | `avatar_render.py`; `test_avatar_render.py` | Our render is original art |
| 8 | Weapon fight box (≤8, type 11/12/14) | PARTIAL | `is_weapon()` (`:389`), fight box (`:394`), `GameProps.*_fight_weapons` (`:1651+`) | Stats/skills in client, not yet read |
| 9 | Weapon stats & skills | UNKNOWN→research | client `StaticFightGoods.as`, `SkillDataList.as`, `FightGoodsData.as` | Not yet opened (P0) |
| 10 | Battle: turn/round + wind | PARTIAL (client) | `Battlefield.as` wind (`:95,243,883`) | Damage formula is SERVER-SIDE (not in repo) — design ours |
| 10a | Damage application (server→client) | IMPLEMENTED (client) | `Battlefield.dropHp` `:1068`; `onBombPoint` `:179` | Client only applies server dmg; formula absent |
| 10b | Stat model: Attack/Defense/Nimble/Lucky/Damage/Armor | CONFIRMED | `ShopData.addAttributes` atid 101–107; `GoodsList.as:197` | +10/enh-level; item ranges; set bonus |
| 10c | Skill/effect system (proc + buff/debuff/DoT) | IMPLEMENTED (client) | `SkillData`(odds,value), `SubSkillData`(computemode,porn,lasttime) | Effect codes TBD |
| 11 | Battle: poker/card reward (hit-gated) | IMPLEMENTED (client) | hit enemy→`canOverturnPoker` (`:296`); `rewardPoker` gated (`:505`); `luckyDraw(n)` VIP n≥6 | Prize values server/XML |
| 11a | Rage/anger "bomb" special | IMPLEMENTED (client) | `syncAnger`→`bombValue` (`:257`); `useAnger` (`:843`) | Charge/effect values server |
| 11b | Turn timer + pass/forfeit | IMPLEMENTED (client) | `timeOverHandle`→`sendOvertime` (`:780`); `giveUp` (`:808`) | Timer length server/config |
| 11c | In-battle skills via SkillBox | IMPLEMENTED (client) | `useSkillById`/`usePropBySkillBox` (`:814`); some limited-use | Effect resolution server |
| 12 | Battle UI (HP/energy/anger/timer) | IMPLEMENTED (client) | `battlefield/element/*` (HpBar, EnergyBar, AngerMovieClip, Timer*) | — |
| 13 | Robot battle (PvE-style) | PARTIAL (client) | `RobotBattlefield.as`; emu stub `battle/sim` (`:2161`) | Robot AI minimal in emu |
| 14 | 2v2 team battle | IMPLEMENTED (observed) | gameplay video `youtu.be/5GNg_1oqHlk` (2v2, result rosters); `Robot2vs2Battlefield.as` | Confirmed on video |
| 14b | Battle HUD: power 0–100, wind, HP(1000s), turn timer | IMPLEMENTED (observed) | video `t=56/84/136s` | See GAMEPLAY_OBSERVATIONS |
| 14c | Per-round card+dice luck draw ("poker") | IMPLEMENTED (observed) | video `t=36–50/82–88/146s`; code `overturnPoker` | Bonus effect TBD |
| 14d | Post-battle stats + card-flip reward | IMPLEMENTED (observed) | video `t=300–316s` (accuracy %, dmg, EXP, contribution, guild honor) | — |
| 14e | Pet / companion system | UNKNOWN→lead | "Pet exp" column on result screen (video `t=303s`) | NEW; investigate |
| 15 | Auto-fight | DATA_ONLY (client) | `helper/autoFight/AutoFightManager.as` | Behavior TBD |
| 16 | PvP room/hall flow | PARTIAL (client) | `BtHallScreen`, `BtSeekRoomDlg`, `BtRoom`, `BattleServer.as` | Matchmaking TBD (P0) |
| 17 | Monsters + projectile types | IMPLEMENTED (client) | `view/monster/*Bullet.as` (8 bullet types); `CopyMonster(Role).as` | Stats source TBD |
| 18 | PvE copy stages + rewards | IMPLEMENTED (emu) | `COPY_INFO` (`:346`), `copy_prize()` (`:1698`), `getCopyGrade` (`:1632`) | Waves/boss/drops TBD |
| 19 | Quests + tutorial | IMPLEMENTED (emu) | `claim_quest_reward()` (`:582`); `test_quests.py`, `test_quest_wire.py` | Event taxonomy to map |
| 20 | Friendship (add/accept/remove/search) | IMPLEMENTED (emu) | `friendships`, `friend_requests` tables; `test_friendships.py` | — |
| 21 | Chat + persisted history | IMPLEMENTED (emu) | `chat` table (`:783`); `test_chat_identity.py` | Channels confirmed: Umum/Dunia/Sistem/Serikat/Chat (video) |
| 21b | Chat channels (general/world/system/guild) | IMPLEMENTED (observed) | battle HUD tabs (video `t=84/136s`) | — |
| 27b | Guild honor currency ("Kehormatan serikat") | DATA_ONLY→lead | result screen `+2` (video `t=303s`) | Earn/spend TBD |
| 22 | Economy: currency + ledger | IMPLEMENTED (emu) | `resources`, `ledger` tables (`:776,780`); `grant_*` reward path (`:1176`) | Premium flow TBD |
| 23 | Shop | DATA_ONLY/PARTIAL | admin `resources`; client `view/screen/shop/*` (13 files) | Catalog/categories TBD |
| 24 | Marriage / wedding + divorce | IMPLEMENTED (client) | `view/screen/wedding/*` (13 files incl. Divorce*) | Server persistence/benefits TBD |
| 25 | Enhancement — weapon refine (+N) | IMPLEMENTED (observed) | forge "Memperkuat" tab, success popup, +12 (video `vsK42o6pJ_A`) | RNG rate/failure/cost TBD |
| 25b | Forge tabs: Transfer / Melebur / Melepas | IMPLEMENTED (observed) | forge UI tabs (video `t=120s`) | Each mechanic TBD |
| 25c | Gem / socket system (6-node ring) | PARTIAL (observed) | forge center ring (video `t=120s`) | Likely gem embed; verify |
| 26 | Synthesis / Melebur (meld) | PARTIAL | `goods.synthesis` field; forge "Melebur" tab | Recipes unknown (P1) |
| 27 | Guild | DATA_ONLY/PARTIAL | admin guild resource (ANT-RA-001 §4.10) | Client guild screens TBD (P1) |
| 28 | Admin / content management | IMPLEMENTED (emu) | `admin.html`, admin API in `emulator.py` | Scope: users/goods/quests/monsters/stages/guilds/rewards |
| 29 | Ranking / ranked arena | IMPLEMENTED (client) | `BattleServer` rank opcodes 3053–3059: top50, fight result/history, reward, inspect opponent gear | Was UNKNOWN; ranked PvP ladder |
| 29a | In-battle monetization (buy paid prop) | IMPLEMENTED (client) | `buyPayProp`/`cancelPayProp`/`onRecv_buy(1019)` | Premium item mid-battle |
| 29b | In-battle latency measurement | IMPLEMENTED (client) | `netDelayTest`/`updateDelayTime(32)` | Informs realtime design |
| 29c | Projectile physics (ballistic, g=1.2) | CONFIRMED | `MathHelper.getVelocity` `:99`; `RobotCharacterCtrl:108` | v=√(g/(2(dx·tanθ−dy)))·dx/cosθ |
| 30 | Events | UNKNOWN | — | No evidence yet (research) |
| 31 | Expedition ("Ekspedisi") | IMPLEMENTED (observed) | staged PvE campaign, team of 3, stage map+stars, boss, "Rampasan perang" reward (video `NlHLCUv1s28`) | Reuses battle engine; energy/unlock TBD |
| 31a | Expedition types (Selir / Lebah / Ngarai Siluman) | IMPLEMENTED (observed) | owner note + web; "Selir"=Hutan Kabut (lvl≥11, 8 energy, 3 stages) | 3 named expeditions |
| 31b | Expedition difficulty tiers (e.g. "ahli"/expert) | IMPLEMENTED (observed) | video `OShBUFG-UDE` "ngarai ahli" | — |
| 31c | 4-player CO-OP PvE | IMPLEMENTED (observed) | 4 ally HP bars vs boss 44k HP (video `t=24s`) | Needs party/matchmaking + co-op authority |
| 33 | Weapon firing modes (tembak 1x/2x/3x spread) | PARTIAL (web) | web article | Verify exact rules in client |
| 34 | FB browser version ("idant_wars") | CONFIRMED | video URL `apps.facebook.com/idant_wars/` | IP/branding context |
| 32 | World / island lobby | CONFIRMED | README screenshot `spike-ruf/cdp18_lobby.png`; lobby screens in client | Building interactions TBD |

> Rows 9–11, 16 are the P0 battle/weapon research frontier. Rows 29–31 remain genuine unknowns —
> do not design them until evidence (client screens or external gameplay) is found.
