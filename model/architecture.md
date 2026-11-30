# Architecture and scientific purpose

**Purpose.** Test which collective patterns follow from individual psychology plus physical constraints, and report
honestly what the model cannot produce. Credible human-like behaviour is preferred over dramatic outcomes.

**Deterministic simulation.** A run is fully determined by a scenario configuration and a seed. Every change in the world
and in a villager's mind is an event in an ordered **journal** with causal references. Replaying the journal reproduces
the run exactly (engineering-verified by matching journal hashes; ENG).

**Event sourcing and analysis after the run.** Metrics, traces and "life histories" are computed from the journal
afterwards, not during the run. This lets researchers re-ask questions of archived runs without re-simulating, and it
means measurement code cannot silently change behaviour. A run is read with instruments: decision traces (which module
contributed what to a choice), life histories, matched-run comparison, and exact choice-probability probes.

**Layers.**
1. A frozen statistical-physics reference model (random wealth exchange) used only to validate the engine.
2. A lab engine for experiments, with scenarios and opt-in mechanisms (omitted from configuration when unset, so older
   results stay reproducible).
3. Psychological agents (the Emergo line) acting on a map with a daily schedule (see [geography-time.md](geography-time.md)).

**Hard rules.** Language models are not permitted to control world state. Villagers are designed without access to hidden truth. New mechanisms are opt-in.
Behavioural and performance changes are kept separate and neutral changes must leave pinned journals byte-identical.

**Scale reference.** 8 villagers x 60 days is a cheap screen; 45 villagers x 150 days is a characterisation run
(about 10^6 events); a 45 x 730-day run has been completed engineering-wise (about 5.6 million events). Larger
populations are untested.

**Limits.** Determinism is not realism. Identical repeats are not independent samples; seeds are.
