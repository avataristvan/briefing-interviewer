type: learning
topic: general
perspective: agent
created: 1795960979.026854
cue: Nach mem cites --moved-to meldet mem lint weiter eine Handoff-Zitierung in einem Record.
---

Observed: `mem cites` findet Klartext-Erwaehnungen nicht, die `mem lint` als handoff-zitiert meldet (zwei Records nennen bc443b0:docs/handoff-2026-10-20.md (nicht öffentlich archiviert) in einem Scope-/Evidence-Satz, lint verlangt trotzdem eine Zitierung). Lint und cites sehen nicht dieselben Vorkommen.
Cause: Der Klartext-Pfad-Regex von `mem cites` nahm den Schlusspunkt des Satzes in den Pfad auf und verfehlte so Zitierungen, die lint sah. Gefunden von der fabrica-Session, behoben im Fabrica-Commit bfc616c.
Evidence: [domain_interviewer_core_is_pocock_grilling_with_delta_2026_10_21](../../interviewer/decisions/domain_interviewer_core_is_pocock_grilling_with_delta_2026_10_21.md), [domain_vendored_skill_kept_unchanged_and_embedded_2026_10_21](../../interviewer/decisions/domain_vendored_skill_kept_unchanged_and_embedded_2026_10_21.md).

## Edges

- related: [domain_interviewer_core_is_pocock_grilling_with_delta_2026_10_21](../../interviewer/decisions/domain_interviewer_core_is_pocock_grilling_with_delta_2026_10_21.md)
- related: [domain_vendored_skill_kept_unchanged_and_embedded_2026_10_21](../../interviewer/decisions/domain_vendored_skill_kept_unchanged_and_embedded_2026_10_21.md)
