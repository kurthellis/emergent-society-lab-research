# Episodic memory, beliefs, learning and habits

## Episodic memory (BASE)
- **What is stored.** Encounters, refusals, gifts, ventures, missed or kept appointments, danger encounters and heard
  warnings are stored as episodes with valence (sign and strength), salience, partner and place.
- **Bounded.** Roughly 48 episodes in total, at most about 6 per partner, of which about 8 can be *protected*.
- **Protection.** A "formative" score (intensity x emotional magnitude x unexpectedness) at or above a threshold protects
  an episode, and so does belonging to an undertaking. Protection can expire after about 90 days or once the episode's
  emotional charge falls low.
- **Retrieval.** Decisions retrieve the few most relevant episodes (about the latest three per place or per person).
  Retrieval is a scoring input, not conscious recall.
- **Eviction.** When the store is full, the unprotected episode with the lowest activation is removed. In the reference
  runs analysed no recall refreshed an episode, so eviction is close to oldest-first among unprotected episodes (EL-126,
  EL-134, OBS).
- **Influence decays** with a charge half-life (about 30 days for negative, about 60 for positive).

## Beliefs and evidence
Beliefs about availability, places and yield are bounded counts that do not decay by default; an optional recency window
(`recency/1`) makes them forget (EL-049: revision takes N+2 observations after N successes without it, and the window
removes long-history protection). Told claims enter an **evidence store** with a 180-day half-life and source keys
(longer than the episode lifetime, EL-151).

## Habits
Habit strength accumulates with repetition at a place or action and is read in decisions. Two villagers can share a stored
habit value and still diverge because their other memories differ (EL-101).

## What is known about forgetting
- A formative gift memory protected on day 3 lost protection and was evicted on day 8 while the recipient's gathering
  routine continued (EL-086, EL-100, OBS; confounded).
- An unprotected negative place memory (day 3) survived to day 60 with 301 retrievals; avoiding the place reduced new
  memories that could replace it (EL-099, OBS; hypothesis for the loop, EL-082).
- After eviction of high-use negative memories, site-choice probability rose in 29 of 32 selected cases (EL-137, OBS,
  not independent).
- A mechanical test of the retention rule on synthetic streams found a formative memory evicted by day 5 to 7 when the
  giver was met repeatedly amid many strongly enjoyed new encounters, and retained 60 days otherwise (HYP; not villager
  behaviour). Appointment memories alone can fill all protected slots.

**Limits.** No autobiographical summary; no consolidation of an evicted episode into other state; whether non-episodic
state (trust, affection, habits, availability counts) carries influence after eviction is untested (EL-139).
