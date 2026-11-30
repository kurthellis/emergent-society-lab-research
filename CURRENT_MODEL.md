# Current model: what exists, what is experimental, what is speculative

Status tags: **BASE** present in the reference configuration; **OPT-IN** implemented, off by default, not validated;
**PROBE** measurement instrument only; **PROPOSAL** idea only, not implemented. All are model-internal (no HUM
validation). Details: [model/INDEX.md](model/INDEX.md). Sources are reviewed research reports; see manifest.

## Reference world
A small valley of villagers (typically 8, with 16, 32 and 45 used for scale studies) on a map of sites (farms, mill,
store, gathering places, homes, woods) with a daily intraday schedule, travel time and opening hours. Runs are seeded and
deterministic; an event journal can be replayed and analysed afterwards. Scenario families: compact vs dispersed
geography, abundant vs scarce supply, optional mortality and danger.

## Capability table
Statuses describe the audited reference configurations and may not hold for other revisions or settings.

| Area | Capability | Status |
|---|---|---|
| Architecture | deterministic event-sourced engine; replay reproduces journals; analysis done after the run | BASE (ENG) |
| Individuality | persistent personality traits (six-factor structure), individual history | BASE |
| Perception | villagers act only on what they perceived, remembered, inferred or were told | BASE |
| Decision | softmax choice over concrete options scored by modules (material, social, episodic, habit, emotion, norm, goal) | BASE |
| Episodic memory | bounded store (about 48 episodes, 6 per partner, about 8 protected), protection by a "formative" score, eviction by activation, no refresh on recall | BASE |
| Beliefs & habits | availability, place and yield expectations as bounded counts; habit strengths; practices as templates | BASE |
| Trust & affection | directed trust (evidence-based), directed affection, grievance (mostly from absences) | BASE |
| Speech | inform, warn, correct, disclose, ask, offer_opportunity, confide, introduce, explain, apologize, invite, restitute | BASE |
| Evidence & lineage | evidence store with half-life and source keys; `lineage/1` separates witnesses from relays and weights stated access | OPT-IN |
| Conduct reliance | `conduct/1`, `trust/1` reliance: kept undertakings add trust; trust enters invitation, acceptance and lending | OPT-IN |
| Recency of expectation | `recency/1` window on availability beliefs | OPT-IN |
| Need-scaled giving | `need_price/1`: giving and lending cost more as own need rises | OPT-IN |
| Repair & help | heard-absence travel excuse, help-in-need appraisal, repair opportunities (HUMAN-001 candidate) | OPT-IN, engineering-verified only |
| Economy | work, farms, mill, flour, store deposits and pooled stock, gifts, loans, spoilage, organizations | BASE + OPT-IN variants |
| World schedule | opening hours, closure experiments, route knowledge | BASE + OPT-IN |
| Mortality | optional death, danger memory, succession of roles, absence memories | OPT-IN |
| Instruments | exact choice-probability probes, matched-history tapes, decision traces, life histories, archive SQL queries | PROBE |
| Persistent event memory beyond eviction | consolidation into other carriers; autobiographical continuity | PROPOSAL |
| Durable knowledge, skills, culture | multi-day opportunity knowledge, teachable skills, shared norms | PROPOSAL |
| Collective agency, family | thresholds for group action; kin formation, birth, upbringing | PROPOSAL |
| Worn paths, adaptive friction, shared households | environment memory; search costs; household stock | PROPOSAL |

## Known model limits (reported)
- Many older controls are accepted but unread in Emergo (EL-054); values, goals, reciprocity and appraisal mostly have no
  decision reader (EL-050, EL-125). Do not infer "no effect" without checking coverage.
- In the reference runs analysed recall did not refresh memory, so eviction was close to oldest-first among unprotected episodes (EL-126, EL-134).
- Gossip transmits negative conduct and danger, not general stories; corrections do not reach third parties (EL-152).
- Households lack ordinary at-home interaction (EL-025); no children, aging or inheritance (EL-113, EL-121).
- No real-world calibration. Choice noise ("temperature") can dominate small material differences (EL-115, EL-128).
