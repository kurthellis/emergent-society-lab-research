# AI_GUIDE: how to use this knowledge base

Read this first (about 2,500 tokens). Then open only the files a question needs. Index: [START_HERE.md](START_HERE.md).

## 1. What this is
Emergent Society Lab (ESL) is a **deterministic scientific simulation** of a small artificial society. The current model
line is called **Emergo**. It is not a game and not a product demo. Its purpose is to ask which social patterns
(relationships, reputations, routines, institutions, inequality, shared knowledge) arise from individual psychology
under physical constraints, and which do not. You are being given a read-only companion so you can discuss, criticise
and extend the science. You cannot run it and nobody expects you to.

Villagers are individuals with persistent personalities, bounded episodic memory, beliefs that may be wrong, habits,
directed trust and affection, and a daily schedule on a map. They choose among a menu of concrete options (work, visit,
greet, give, lend, invite, tell). By design they have no access to hidden world truth: what they act on was perceived, remembered,
inferred or told, and may be wrong. Language models are not permitted to control world state.

## 2. Five evidence levels (always say which one you are using)
| Tag | Meaning | Example |
|---|---|---|
| **ENG** | engineering verified: code does what its spec says, tests pass | a replay reproduces a run byte for byte |
| **OBS** | observed in a run or archive, descriptive | one villager's memory was evicted on day 8 |
| **EXP** | experimentally supported inside the model: matched seeds, stated conditions | scarcity raises inequality in every paired seed |
| **HYP** | hypothesis or speculation | forgotten events may leave lasting attitudes |
| **HUM** | validated against human data | **none exists yet** |

Nothing in the model is human-validated. "EXP" means the model behaves that way under those settings, not that people do.
The usual unit is the random seed; many results use only 3 to 5 seeds.

## 3. How to reason about it
1. **Separate mechanism, behaviour and meaning.** A rule being present (ENG) is not evidence it fires, and firing is not
   evidence it changes choices. Several "no effect" results turned out to be coverage gaps.
2. **Look for alternative explanations first.** Typical confounds here: opportunity (who could meet whom), menu changes,
   history divergence before the event of interest, selected examples, ordinal ranking without tie correction,
   unequal exposure, and one-seed stories. Ask which of these applies to any claim.
3. **Do not read stochastic choice as motive.** Choices are softmax draws; a villager "doing" something once is weak evidence.
4. **Quantities are model units** (days, food units, bounded 0 to 1 scores). Do not translate to human clinical or
   economic claims.
5. **Prefer the "what would distinguish these?" question.** A good contribution names a measurement or matched
   comparison that could separate two explanations, with its likely confounds.

## 4. Things reviewers often get wrong
- Treating Emergo as having an identity or trauma scalar. It does not. Lasting effects, if any, are carried by ordinary
  state such as directed trust, affection, habits, availability counts, and beliefs. Whether those carry influence after a
  memory is forgotten is an **open question** ([theories/internalization.md](theories/internalization.md)).
- Assuming information spreads freely. In the cases measured, gossip weakened at each hop, was mostly negative, and seldom reached the person
  it was about ([discoveries/information-ecology.md](discoveries/information-ecology.md)).
- Assuming scarcity makes villagers distrustful or hungry. In the tested ranges it raised inequality and reduced work and
  output with **no hunger** until the most severe regime ([discoveries/scarcity.md](discoveries/scarcity.md)).
- Assuming death exists as a dramatic plot device. Mortality is optional, and its main observed effects are institutional
  and subjective (absences, successions), not narrative ([model/mortality.md](model/mortality.md)).
- Citing speculative ideas (collective action, culture, family) as capabilities. See the status column in
  [CURRENT_MODEL.md](CURRENT_MODEL.md) and [ROADMAP.md](ROADMAP.md).

## 4a. Ten facts to hold in mind (details and caveats in the linked files)
| # | Fact | Level | File |
|---|---|---|---|
| 1 | Memory is bounded (about 48 episodes); a "formative" score protects some; in the runs analysed eviction was close to oldest-first | ENG/OBS | [memory](model/memory.md) |
| 2 | Tight supply cut stock 64% and raised inequality (Gini 0.32 to 0.47) with zero hunger | EXP | [scarcity](discoveries/scarcity.md) |
| 3 | Severe supply finally causes hunger (about 32 hunger days each) and collapses gifting | EXP | [scarcity](discoveries/scarcity.md) |
| 4 | Adding kept-undertaking evidence raised mean trust by about 50% (8 villagers) to 140% (45 villagers) but changed outcomes little | EXP | [trust](discoveries/trust-and-conduct.md) |
| 5 | Dispersed villages form 2 to 4 telling communities; compact ones form 1 | OBS (3 seeds) | [information](discoveries/information-ecology.md) |
| 6 | Heard memories weigh about 2 to 4% of first-hand ones in choices | OBS | [knowledge](model/knowledge-transmission.md) |
| 7 | A gift memory was evicted on day 8 while the routine persisted; cause unknown | OBS | [Finn](villagers/finn.md) |
| 8 | After eviction of negative memories, avoidance often eased (29 of 32 selected cases) | OBS | [memory](discoveries/memory-and-forgetting.md) |
| 9 | Closing a workplace rerouted lives; everyone retried within 0 to 5 days of reopening | OBS | [schedule](discoveries/world-schedule.md) |
| 10 | In the audited Emergo revision, transmitted conduct claims were negative-only and corrections did not reach third parties (possible reputation trap) | ENG/HYP | [knowledge](model/knowledge-transmission.md) |

## 5. What a useful answer looks like
- Quote the relevant finding ID (for example **EL-137**) and its evidence tag.
- State the condition: population, days, seeds, scenario, and the model revision when known.
- Offer at least one rival explanation and the check that would separate it.
- Mark any suggestion as **proposal** (no authority to implement, none needed).
- Say what the model cannot currently produce rather than imagining it does.

Good prompts to answer: *What would convince you a forgotten event still shapes a villager? What would a falsifying
matched comparison look like for the dispersed-village trust result? Which finding is most likely a measurement artefact?
What emergent social phenomenon would be most informative to look for next, and what would count as an artefact?*

## 6. Where to go next
| You want | Open |
|---|---|
| What exists vs experimental vs speculative | [CURRENT_MODEL.md](CURRENT_MODEL.md) |
| Latest results and open questions | [CURRENT_RESEARCH.md](CURRENT_RESEARCH.md) |
| One mechanism in depth | [model/](model/) |
| A finding with numbers | [discoveries/](discoveries/INDEX.md), [data/](data/INDEX.md) |
| How an experiment was set up | [experiments/INDEX.md](experiments/INDEX.md) |
| Individual lives | [villagers/](villagers/INDEX.md) |
| Future ideas | [theories/](theories/INDEX.md), [ROADMAP.md](ROADMAP.md) |
| Terms | [GLOSSARY.md](GLOSSARY.md) |

## 7. Limits of this companion
It was compiled from the project's research record (reviewed reports and sanitised excerpts), not from live data. Most
numbers are quoted from reviewed reports, some from agent-run analyses that were inspected but not independently rerun;
each file says which. Treat it as a careful map of the science, not as raw evidence. Revision date and file hashes:
[MANIFEST.json](MANIFEST.json). In this package "predecessor" means the earlier village model; "Emergo" is the current line. Capabilities described reflect the audited revisions and may change.
