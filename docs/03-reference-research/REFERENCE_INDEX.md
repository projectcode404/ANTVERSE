# REFERENCE_INDEX — ANTVERSE Research Sources

Index of every reference source used to understand Perjuangan Semut / Ant Wars, and where notes live.

## Documents in this folder
| Doc | Purpose | Status |
|---|---|---|
| `REFERENCE_INDEX.md` | This index | living |
| `FEATURE_INVENTORY.md` | Every observed feature + evidence classification | seeded, in progress |
| `FEATURE_PARITY_MATRIX.md` | ANTVERSE parity decision per feature | seeded, in progress |
| `GAMEPLAY_OBSERVATIONS.md` | Behavioral notes from client/gameplay | started |
| `IP_ASSET_REGISTER.md` | Provenance/license tracking for any third-party asset | started |
| `antwars-emulator/README.md` | Folder rules | done |
| `antwars-emulator/ANT-RA-001_REFERENCE_AUDIT.md` | Initial audit (from public repo) | baseline |
| `antwars-emulator/ANT-RA-002_LOCAL_AUDIT.md` | First verification pass vs local clone | in progress |

## Primary reference sources (local clone: `~/antwars-emulator`)
| Source | Path | Role |
|---|---|---|
| Decompiled AS3 client | `~/antwars-emulator/decompiled/scripts/com/boyaa/antwars/` | **Authoritative for gameplay behavior** (battle, weapon, skills, monsters, wedding, shop, UI) |
| Python emulator | `~/antwars-emulator/emulator/emulator.py` (+ `protocol.py`, `avatar_render.py`) | Server/data model, protocol shape, progression table, economy data, admin surface. **Stubs combat.** |
| Emulator tests | `~/antwars-emulator/emulator/test_*.py` | Expected behavior of auth, equipment, quests, friendships, chat, rooms |
| Admin UI | `~/antwars-emulator/emulator/admin.html` | Content-management surface (users/goods/quests/monsters/stages/guilds/rewards) |
| Bundled game data | `xml.data` parsed in `emulator.py` (copy stage catalog) | Stage/monster/reward data |
| Screenshots | `~/antwars-emulator/emulator/spike-ruf/*.png` | Visual reference (lobby etc.) |
| Decompiled assets | `decompiled/images`, `resources/`, `sources/` | **Reference only — never reused as ANTVERSE assets** |

> Classification codes used everywhere: **IMPLEMENTED / PARTIAL / DATA_ONLY / UNKNOWN / EXTERNAL**.
> Every claim must cite `file:line` or a named observation. A DB field is not proof of a feature.

## External references (EXTERNAL)
- **PvP gameplay video (owner-provided):** `https://youtu.be/5GNg_1oqHlk` ("PERJUANGAN SEMUT MVP
  INDO 4"). Not machine-readable by current tooling — needs human notes/screenshots to extract
  exact numbers and UI. See `GAMEPLAY_OBSERVATIONS.md`.
- **Public descriptions (corroborate combat = Gunbound-style artillery):** robbyblackcrown.blogspot.com,
  kaskus.co.id thread, kotakgame.com nostalgia feature.

## External references still needed
- Recordings/screenshots to confirm: original level cap, shop/economy UX, guild gameplay,
  expedition, ranking, event cadence, and the **poker/card mechanic's effect** in battle.
