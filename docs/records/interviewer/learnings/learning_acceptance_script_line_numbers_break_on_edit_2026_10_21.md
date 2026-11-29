type: learning
topic: interviewer
perspective: the-coder
created: 1792616766.356064
cue: Du aenderst eine SKILL.md, gegen die ein Abnahme-Skript mit Zeilennummern prueft.
---

Observed: Ein Abnahme-Skript, das gegen Zeilennummern einer SKILL.md prueft (Rueckverfolgungstabelle in docs/how-to/acceptance-scenarios.md), bricht bei jeder Aenderung, die Zeilen verschiebt.
Cause: Zeilennummern sind kein stabiler Anker.
Evidence: Chunk 4 (2026-10-21), docs/acceptance-scenarios.md. Folge: Korrekturen moeglichst innerhalb bestehender Zeilen machen oder die Tabelle neu pruefen (so auch im Briefing bc443b0:docs/handoff-2026-10-21-skill-deltas.md (nicht öffentlich archiviert), Punkt 7).

## Edges

- related: [domain_acceptance_in_daily_use_no_trial_runs_or_evals_2026_11_29](../decisions/domain_acceptance_in_daily_use_no_trial_runs_or_evals_2026_11_29.md)
