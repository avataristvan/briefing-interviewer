type: learning
topic: interviewer
perspective: agent
created: 1792616745.311443
cue: Du schreibst die Startnachricht fuer einen Probelauf oder Abnahmelauf eines Skills.
---

Observed: Eine Teststartnachricht, die das erwartete Ergebnis nennt, faerbt den Lauf: In B stand "Deciding" bei der Mode-Frage an erster Stelle, nachdem der Orchestrator "Register Deciding" angekuendigt hatte. Zeitgleiche Abbrueche nach etwa 20 h offener Runde zeigen ein Testende, keine Reaktion auf die Frage.
Cause: Erwartung in der Startnachricht und ungenaue Antworten am Ende eines langen Tests.
Evidence: docs/auswertung-probelaeufe-2026-10-21.md. Folge: Startnachrichten ohne Erwartung; mindestens ein Lauf vom User selbst per /brief-me (Testprotokoll in docs/how-to/acceptance-scenarios.md).

## Edges

- related: [learning_self_reports_of_a_run_are_hints_transcript_counts_2026_10_21](learning_self_reports_of_a_run_are_hints_transcript_counts_2026_10_21.md)
- related: [domain_acceptance_in_daily_use_no_trial_runs_or_evals_2026_11_29](../decisions/domain_acceptance_in_daily_use_no_trial_runs_or_evals_2026_11_29.md)
