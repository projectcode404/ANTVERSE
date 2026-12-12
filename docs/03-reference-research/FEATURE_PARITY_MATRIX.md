# FEATURE_PARITY_MATRIX — ANTVERSE

Per-feature decision: do we build it, at what parity, and when. Evidence class is the *research*
status (see `FEATURE_INVENTORY.md`), not a judgment that the original lacked the feature.

Parity targets: **FULL** (match original feel), **ADAPTED** (same purpose, modernized),
**DEFERRED** (post-MVP), **RESEARCH** (cannot decide until audited).

Phase refers to `CLAUDE.md` §8.

| Feature | Evidence | ANTVERSE action | Parity target | Phase | Priority |
|---|---|---|---|---|---|
| Account / auth | IMPLEMENTED | Build | ADAPTED | 4 | P0 |
| Character + creation | IMPLEMENTED | Build | FULL | 4 | P0 |
| Progression (level/EXP) | IMPLEMENTED | Build | FULL (re-tune) | 5 | P0 |
| Energy | PARTIAL | Build | ADAPTED | 5 | P0 |
| Inventory / backpack | IMPLEMENTED | Build | FULL | 5 | P0 |
| Equipment + slots | IMPLEMENTED | Build | FULL | 5 | P0 |
| Avatar rendering | PARTIAL | Build (original art) | ADAPTED | 4–5 | P0 |
| Weapon system | PARTIAL | **Research then build** | FULL | 5 | P0 (critical) |
| Battle engine (turn/wind/poker) | PARTIAL (client) | **Research then build** | FULL | 5 | P0 (critical) |
| PvE / copy stages | IMPLEMENTED | Build | FULL | 5 | P0 |
| PvP (1v1 / 2v2) | PARTIAL (client) | **Research then build** | FULL | 5 | P0 (critical) |
| Quest / tutorial | IMPLEMENTED | Build | FULL | 5 | P0 |
| Economy (currency/ledger) | IMPLEMENTED | Build | FULL | 5 | P0 |
| World / island lobby | CONFIRMED | Build | ADAPTED | 4 | P0 |
| Shop | DATA_ONLY/PARTIAL | Build | FULL | 6 | P1 |
| Social / friendship / chat | IMPLEMENTED | Build | FULL | 6 | P1 |
| Enhancement (weapon refine +N) | IMPLEMENTED (observed) | Build | FULL | 6 | P1 |
| Gem / socket system | PARTIAL (observed) | Research then build | FULL | 6 | P1 |
| Synthesis / Melebur (meld) | PARTIAL | Research then build | FULL | 6 | P1 |
| Guild | DATA_ONLY/PARTIAL | Research then build | ADAPTED | 6 | P1 |
| Marriage / wedding | IMPLEMENTED (client) | Research then build | FULL | 6 | P1 |
| Admin / content mgmt | IMPLEMENTED | Build | ADAPTED | 6 | P1 |
| Ranking / ranked arena | IMPLEMENTED (client) | Build | FULL | 6 | P1 |
| Events | UNKNOWN | Research | RESEARCH | 6 | P2 |
| Expedition ("Ekspedisi") | IMPLEMENTED (observed) | Build | FULL | 6 | P1 |
| Expedition — 4-player co-op PvE | IMPLEMENTED (observed) | Build (needs party/matchmaking) | FULL | 6 | P1 |
| Weapon firing modes (1x/2x/3x) | PARTIAL (web) | Research then build | FULL | 5 | P0 (combat) |
| Auto-fight | DATA_ONLY | Decide after battle audit | RESEARCH | — | P2 |

## Decision notes
- **Critical path for fidelity = Weapon + Battle + PvP.** These gate the GDD/PRD finalization
  (ANT-RA-001 §12). Do not lock combat design until `Battlefield.as` + weapon/skill data are read.
- Features marked RESEARCH must not be designed or scheduled until evidence exists; record findings
  in `FEATURE_INVENTORY.md` first.
- Marriage moved from "research deeper / UNKNOWN" to "research then build / FULL" because the client
  has a complete wedding+divorce subsystem (ANT-RA-002 §2.5).
