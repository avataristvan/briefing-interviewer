type: domain
topic: interviewer
perspective: user
created: 1795960978.203832
cue: Du willst das Abnahme-Skript wiederbeleben, weitere Probelaeufe fahren oder Evals fuer den Interviewer bauen.
---

Decision: Abnahme geschieht im taeglichen Gebrauch statt in Probelaeufen: keine weiteren Probelaeufe, keine Receiver-Check-Checkpoints, keine Eval-Faelle per `claude plugin eval`. docs/how-to/acceptance-scenarios.md bleibt als Referenz.
Why: Ein simulierter User spielt nur Ermuedung, "Other"-Antworten und Abbrueche (die Schwaeche, die die Probelauf-Auswertung zeigte); Regressionstests der Mechanik waren dem User den Aufwand nicht wert.
Scope: briefing-interviewer, skills/interviewing. Evidence: docs/how-to/acceptance-scenarios.md, docs/experiments/probelaeufe-a-b-2026-10-21/README.md.

## Edges

- related: [learning_test_start_message_must_not_state_expected_result_2026_10_21](../learnings/learning_test_start_message_must_not_state_expected_result_2026_10_21.md)
- related: [learning_acceptance_script_line_numbers_break_on_edit_2026_10_21](../learnings/learning_acceptance_script_line_numbers_break_on_edit_2026_10_21.md)
