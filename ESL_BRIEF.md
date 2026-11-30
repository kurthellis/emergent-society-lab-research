# Emergent Society Lab: a self-contained scientific overview

This document can be read alone. It describes an experimental artificial society, what has been observed in it, what the
model cannot do, and where research may go. Companion files give more detail ([START_HERE.md](START_HERE.md)), but nothing
below depends on them.

## 1. What the project is

Emergent Society Lab (ESL) is a deterministic simulation of a small society of psychologically individual villagers. Its
purpose is scientific: to ask which social patterns (relationships, reputations, routines, institutions, inequality, shared
knowledge) arise from individual psychology acting under physical constraints, and which do not. It is not a game and has
not been validated against human data. Findings describe the model, not people.

Two model lines appear in this text and must be kept apart:
- **Emergo** is the current line: villagers on a map with an intraday schedule, bounded episodic memory, directed trust,
  speech, workplaces and institutions. Almost every result below is Emergo.
- **The predecessor** is the earlier "village" model (daily engine, simpler cognition). Two predecessor archives were used
  only for the individual histories in Section 5.3, and those cases are labelled.

## 2. How to read the evidence

| Tag | Meaning |
|---|---|
| ENG | engineering verified: behaviour matches its specification and replays reproduce |
| OBS | observed in a run or archive; descriptive; no causal claim |
| EXP | supported by matched, seeded comparisons inside the model; usually 3 to 5 seeds |
| HYP | hypothesis or speculation, with a stated way to test it |
| HUM | validated against human data: none exists |

The random seed is the unit of replication. Deterministic repeats are not independent samples. Selected cases illustrate;
they do not give frequencies. Several findings are from agent-run analyses that were inspected but not independently
rerun; the research record marks which. Identifiers such as EL-137 (an entry in the project's Emergence Ledger),
MTX-002 (an experiment) and setting labels such as `lineage/1` are retained so claims can be traced by maintainers.

## 3. The model (Emergo)

**Architecture.** Every change in the world or in a villager's mind is an event in an ordered journal. A run is fully
determined by its configuration and seed, and replaying the journal reproduces it. Metrics are computed after the run from
the journal, so analysis cannot alter behaviour. New mechanisms are optional and omitted from configuration when unset. By
design, language models do not control world state.

**Individuals.** Each villager has stable personality traits (a six-factor structure), a home and a history. At each
decision the villager lists concrete options (visit a site, work, greet, give, lend, invite, tell, accept, decline) and
scores them with modules: material need, social, episodic memory, habit, emotion, norm and goal. A softmax converts scores
into probabilities, so choices are probable rather than determined. Villagers are designed without access to hidden world
truth: they act on what they perceived, remembered, inferred or were told, and can be wrong. Decision traces record each
module's contribution, so any choice can be audited. In the configurations analysed, values, goals and reciprocity had
little or no reader in daily choices, and a first coverage battery wrongly judged three traits inert before its coverage was
widened. A reported "no effect" therefore needs its probe coverage stated.

**Memory.** Experiences become episodes with valence, salience, partner and place. The store is bounded (about 48 episodes,
about 6 per partner, about 8 protected). A "formative" score (intensity, emotional magnitude and unexpectedness) can protect an episode;
protection can lapse after about 90 days or when emotional charge fades. When the store is full the lowest-activation
unprotected episode is evicted. In the reference runs analysed, recall did not refresh episodes, so eviction was close to
oldest-first among unprotected ones. Influence decays with half-lives of about 30 days (negative) and 60 days (positive).
Alongside episodes the model keeps other persistent state: counts of how often places are open, liked or productive,
habit strengths, directed trust and affection, favour balances and grievance. These do not vanish when an episode is evicted.

**Social relations.** Trust and affection are directed and can be strongly asymmetric. Affection is bounded and tends to
saturate near its ceiling over long contact. Baseline trust is built mostly from negative evidence: absences reduce it,
kept appointments add little. Optional mechanisms add reliability evidence and let trust enter invitations, replies and
lending. Grievance arises mostly from absences and fades slowly.

**Speech and knowledge.** Co-present villagers can inform, warn, correct, disclose, ask, offer opportunities, confide,
introduce, explain, apologize, invite and restitute. In the audited revisions, what was transmitted was mostly negative
conduct, danger and practice accounts; general storytelling was absent, and corrections and explanations did not reach third
parties. An optional lineage setting distinguishes witnesses from relays so that repeating one observation does not count as
corroboration and weights stated access ("saw" over "heard"). Practices can be passed on as templates (place, hour).

**Geography and time.** Sites (farms, mill, store, gathering places, homes, woods) are joined by travel time and have
opening hours and station capacity. Time spent travelling or waiting is a real cost. Co-presence is not preference, so
opportunity must be separated from choice before relationships are read. Failed admission to a full workplace is a major
channel through which scarcity reaches people.

**Economy and institutions.** Food is produced, eaten nightly, spoils and is stored, given or lent. There is no money, wage or
market. Loans carry no appraisal of the borrower, and defaults void the return. Organizations (store, mill, practices) can
be founded and dissolved; they carry social recognition rather than property rights.

**Mortality.** Optional death and danger settings exist. A death leaves open undertakings and organizations without a
caretaker and creates absences in others' lives. A known death excuses an undertaking only while the memory survives.
There is no ageing, birth, inheritance or mourning model.

## 4. Major findings

All are model-internal; "tight" and "severe" are supply settings. Numbers are means over the stated seeds.

### 4.1 Scarcity changes experience before it causes hunger (EXP)
Forty-five villagers for 150 days, matched seeds. Tight versus abundant supply (3 seeds): mean food 33.8 to 12.3, food Gini
0.32 to 0.47, failed workplace admissions 0.17 to 0.45, work 3.0 to 1.9 hours per day, output about
13,900 to 7,975, contacts per day roughly unchanged (10.6 to 11.0), mean trust unchanged (0.27), and zero hunger in both. Four
regimes (4 seeds):

| Regime | Mean food | Gini | Failed admission | Hunger days per villager | Gifts |
|---|---|---|---|---|---|
| abundant | 35.2 | 0.33 | 0.17 | 0 | 5,286 |
| moderate | 25.1 | 0.38 | 0.31 | 0 | 5,336 |
| tight | 12.1 | 0.49 | 0.46 | 0 | 5,131 |
| severe | 0.8 | 0.64 | 0.82 | 31.8 | 838 |

In the severe regime loan requests rose from a handful to about 5,000 per seed while only 2 to 3% were lent and 55 to 67% of lent
amounts defaulted. Reading: competition for access changes where people go and what they do well before anyone misses a meal.
Giving was gated by a surplus rule and need was mostly unread by the giver, which may limit buffering. Whether the transition
lies between tight and severe at a particular threshold is not measured.

### 4.2 Reliability evidence raises trust, not necessarily cooperation (EXP)
Adding trust evidence for observed kept undertakings raised mean trust from 0.44 to 0.68 (8 villagers, 60 days, 5 seeds)
and from 0.27 to 0.64 (45 villagers, 150 days, 3 seeds). Contacts, gifts and food outcomes barely moved; work output was
lower in all three large seeds when both reliance and conduct evidence were on. Individual food holdings reshuffled beneath
stable aggregates. Higher trust is therefore not the same as more cooperation.

### 4.3 Affection saturates and coefficient choices only delay it (EXP)
In 120-day tests (5 seeds, 56 directed ties per seed), the original weighting left about 80% of ties at or above 0.9 and about 15%
negative. Reducing feedback delayed but did not prevent saturation. Removing trait effects removed negative ties but still
saturated. No coefficient was adopted.

### 4.4 Geography structures information communities (OBS, 3 seeds per cell)
Compact versus dispersed villages at 8, 16 and 32 villagers. Telling networks formed one community in compact villages and
2 to 4 in dispersed ones, aligned with home clusters (6 to 11% of telling crossed clusters). A bridging villager was
distinct from the highest-volume speaker. Reach per incident grew from 4.9 to 8.6 people as population rose from 8 to 32,
but the share of the village reached fell from 62% to 27%. Compact villages gained food and lost trust; dispersed villages
lost about 28% of end-of-run food stock and gained trust. These are cell means from three seeds, not a universal seed-level pattern.

### 4.5 First-hand experience outweighs heard information (OBS)
In matched option-memory contributions, heard memories weighed roughly 2 to 4% of first-hand ones. Successive warnings had
smaller formed valence (about 0.12, then 0.07, then 0.03), which may reflect habituation; that is a hypothesis.

### 4.6 Closing a workplace reroutes lives (OBS, exploratory, 4 seeds)
Affected villagers travelled longer (1.95 to 3.69 hours), visited socially less (10.7 to 6.8 hours) and worked more (1.59 to 2.74
hours); food rose and no one was hungry. All 46 affected lives retried the site within 0 to 5 days of reopening. Location
recovered faster than relationship measures. Six affected lives largely avoided the reopened site, a possible self-sealing
avoidance loop, confounded by site, treatment and individual.

### 4.7 Institutions and exits (OBS)
Across 207 retained journals, 604 organizations were founded and 159 dissolved. Store dissolution occurred in 76 runs and
nothing restored a dissolved pool. 610 of 1,614 exits happened with zero grievance. Social recognition of organizations exists; material rights were
not found to be created by founding.

### 4.8 Forgetting and lasting influence (OBS; mechanism unresolved)
See Section 5.1. Across analysed runs eviction was close to oldest-first, and negative episodes were retrieved more often
and for longer than positive or mild ones. After eviction of high-use negative memories, site-choice probability rose in 29
of 32 selected cases, suggesting forgetting can release avoidance. The cases are selected, overlapping and not independent.

## 5. Individual histories

### 5.1 Finn (Emergo, 8 villagers, 60 days; a twin run differs only in episodic weight, so no event is isolated)
- **Day 3, a refusal.** Finn was turned away from a full farm (lost 10 minutes). The memory (valence -0.4, "no place for me")
  was never evicted, was retrieved 301 times and contributed to 602 farm options; its salience eased from 0.66 to 0.29 over
  60 days. This is a durable negative place association, not resentment of a person.
- **Day 3, a gift.** Another villager's gift produced a vivid protected memory. At the next gathering decision, memory
  contributed 0.51 to utility against habit's 0.21, and removing the memory term arithmetically halves the choice
  probability (0.70 to 0.35). The memory lost protection and was evicted on day 8. Finn's gathering routine continued: 502
  of 554 choices versus 240 of 489 in the twin. Earlier visits had already occurred, so the gift did not create the habit.
  Whether the forgotten gift still shaped him is **not** established: that would need a controlled intervention.
- **Days 51 to 60.** Reserves fell from 4 to 1.5 meals and Finn stopped working, then resumed at 3 to 6 hours per day and ended
  at 4. Seven late farm choices still had lower utility than the best alternative, so noise matters. The old refusal was
  still being retrieved.
- **A missed appointment** on day 27 was retrieved 138 times, never decided a choice, lost protection and was evicted on day 44.

### 5.2 Cleo, Gale, Bram, Dov (Emergo, various runs; illustrations only)
Cleo had a materially ordinary life (no missed meals) yet trust fell in steps and affection stayed near its ceiling; at day 120
her retained memories covered only days 113 to 120. In a separate lethal setting a villager named Cleo died on day 61
leaving five undertakings and three organizations; a caretaker succeeded one organization and another dissolved. The record does
not show that the death caused later changes. In one 113-meeting pair, directed affection ended +0.996 in one direction and
-0.788 in the other, and 17 of 19 invitations were declined: potential for mismatch, not proof of what either believed.
Gale, a low-social-drive villager, fits an approach-and-avoid pattern consistent with the model's loneliness mechanism, but
home, kin and profile are confounded.

### 5.3 Ada, Dov and Hana (predecessor village model, not Emergo)
In an earlier model generation, two archives (8 villagers, 60 days) were replayed. Ada and Hana cooperated twice; Hana then
contributed nothing three times while Ada did. Ada concluded "undependable", set a punishing goal, declined Hana and never
proposed to her again; the episodic term faded as expected but the judgement stayed fixed because avoidance meant no new evidence
could arrive. Hana was never told. Dov saw cooperation around a single failure and judged her "dependable"; a later failure
changed no recorded opinion. Hana's ten self-reports all went to one listener. A first-hand value of 0.69 reached a listener as
0.61. One seed, two individuals: this illustrates a self-sealing reputation trap, and does not show a trait effect or
current Emergo behaviour.

## 6. Scientific limitations

1. No human validation. Everything is model-internal, with small seed counts.
2. Measurement coverage: several older controls are accepted but unread in Emergo; reporting layers have had defects (a food
   reconciliation defect in the analysis layer, claim counters that may miss spatial speech); corrections are recorded rather
   than hidden. "No effect" results are bounded by probe coverage.
3. Causality is mostly untested: histories diverge before focal events, selected cases are not frequencies, and arithmetic
   removal of a term is not a counterfactual rerun.
4. Choice noise can dominate small utility differences, and identical histories can diverge widely because of how place
   memories are summed.
5. Knowledge is thin: no general storytelling, no mechanism for dormant knowledge across days, corrections do not travel, and
   transmitted conduct is mostly negative.
6. The social world is small: no money, ageing, birth, kinship formation, inheritance, culture or skills; households lack
   ordinary at-home interaction.
7. Mortality results are confounded by survival; nonlethal comparisons are preferred.
8. Scaling beyond about 45 villagers is tested for engineering feasibility, not behaviour.
9. Predecessor-model findings do not transfer automatically to Emergo.

## 7. Future objectives (proposals, not capabilities)

1. **Persistent event memory.** Test whether anything carries an event's influence after its episode is evicted, first by a
   read-only analysis of archives, then, if supported, by folding the residue of evicted formative episodes into existing
   state (trust, affection, favours) with provenance and without new identity or trauma scalars.
2. **Autobiographical continuity.** A compact self-account derived from existing records.
3. **Durable knowledge.** Let an opportunity learned on one day matter on another; today dated opportunities are read only the
   same day.
4. **Skills and culture.** Extend the practice template with a task and proficiency; measure whether practices outlive founders.
5. **Collective agency.** Distinguish willingness from capacity, and actual from perceived support.
6. **Family.** Active versus historical rosters, kin, replacement and inheritance semantics.
7. **Environment.** Worn paths, adaptive friction, shared household stock.

Guardrails: no hard-coded outcomes, no unbounded memory, no artificial information propagation, no arbitrary coefficient
tuning, and a matched paired experiment as the minimum test, with unwanted consequences stated beforehand.

## 8. Questions a reviewer could help with
- What matched comparison would separate "a forgotten event still shapes behaviour" from ordinary habit drift?
- Which results above are most likely measurement artefacts?
- Why did trust fall in compact and rise in dispersed villages while food moved the other way?
- What would show whether negative-only conduct transmission produces reputation traps?
- Which emergent phenomenon would be most informative to look for next, and what would count as an artefact?

## 9. Short glossary
Seed (fixes randomness; the replication unit). Journal (ordered event record). Episode (stored experience). Formative score
(protects vivid episodes). Eviction (removal of an unprotected episode when the store is full). Directed trust and affection
(one villager's view of another). Opportunity versus preference (what is available versus how it is valued). Gini (inequality,
0 to 1). Opt-in (implemented but off by default). Fossil experience (hypothesis that influence persists after the memory is
gone). Self-sealing avoidance (avoiding something prevents the experience that could change the judgement).
