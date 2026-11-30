# Emergent Society Lab: public scientific companion 

**Status:** release candidate. Revision date and file hashes: [MANIFEST.json](MANIFEST.json). Single-document overview: [ESL_BRIEF.md](ESL_BRIEF.md).

## What this is
A self-contained, read-only description of an experimental artificial society and what has been learned from it, written
so external AI systems (and people) can discuss the science, challenge it and propose questions. It contains no simulator
source code, no executable material, and no private infrastructure or personal information.

## The project in one paragraph
Villagers with persistent personalities live on a map with a daily schedule. They remember events (a bounded store),
form beliefs, build habits, and update directed trust and affection. They decide by weighing concrete options, without access to hidden world truth. Researchers run matched, seeded simulations and replay the event record to ask what individual
psychology and physical constraints produce at the level of relationships, reputations, institutions and inequality.
All claims are model-internal and labelled by evidence level; nothing is validated against human data.

## Package map
| Part | Purpose |
|---|---|
| [ESL_BRIEF.md](ESL_BRIEF.md) | self-contained overview (about 5,000 tokens) |
| [AI_GUIDE.md](AI_GUIDE.md) | orientation for external reviewers (about 2,500 tokens) |
| [CURRENT_MODEL.md](CURRENT_MODEL.md) | capabilities and their maturity |
| [CURRENT_RESEARCH.md](CURRENT_RESEARCH.md) | latest findings and open questions |
| [ROADMAP.md](ROADMAP.md) | proposed directions: persistent event memory, knowledge, skills, culture, collective agency, family |
| [GLOSSARY.md](GLOSSARY.md) | terms and tags |
| `model/` `discoveries/` `experiments/` `villagers/` `theories/` `data/` | modular detail, each with an INDEX |

## Conventions
- Evidence tags **ENG / OBS / EXP / HYP / HUM** (see AI_GUIDE).
- Finding IDs such as **EL-137** are stable provenance identifiers from the research record. Experiment IDs such as
  **MTX-002** and short revision identifiers are kept so claims can be traced by the maintainers.
- Villager names are fictional.
