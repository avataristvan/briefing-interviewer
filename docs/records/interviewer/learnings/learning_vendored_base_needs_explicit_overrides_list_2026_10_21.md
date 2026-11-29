type: learning
topic: interviewer
perspective: the-coder
created: 1792616766.0947
cue: Du bettest einen Fremd-Skill wortgleich in deinen Skill ein und legst ein Delta darueber, das bei Konflikt gewinnt.
---

Observed: Bettet ein Skill eine vendorte Basis wortgleich ein und legt ein Delta darueber, das bei Konflikt gewinnt, braucht er direkt hinter der Basis eine explizite Liste der Overrides. Nur so lassen sich der woertliche Text (hier "give your recommended answer") und seine Overrides zusammenlesen.
Cause: Der unveraenderte Basistext widerspricht dem Delta an einzelnen Stellen, ohne dass der Leser es sieht.
Evidence: Chunk 2a, skills/interviewing/SKILL.md; Grundlage [domain_vendored_skill_kept_unchanged_and_embedded_2026_10_21](../decisions/domain_vendored_skill_kept_unchanged_and_embedded_2026_10_21.md).

## Edges

- related: [domain_vendored_skill_kept_unchanged_and_embedded_2026_10_21](../decisions/domain_vendored_skill_kept_unchanged_and_embedded_2026_10_21.md)
