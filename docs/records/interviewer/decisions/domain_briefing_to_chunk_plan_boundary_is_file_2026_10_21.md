type: domain
topic: interviewer
perspective: user
created: 1792616721.446746
cue: Der Interviewer hat ein Briefing fertig und du fragst, ob er /chunk-plan selbst starten soll oder wie die Uebergabe aussieht.
---

Decision: Briefing -> /chunk-plan folgt Troy als Hauptkriterium, ergaenzt um Pocock. Die harte Grenze ist das Briefing als Datei mit nur Schlussfolgerungen. Es nennt als naechsten Schritt "neue Session mit diesem Briefing, dann /chunk-plan" (Pococks suggested skill). Der Interviewer ruft /chunk-plan nie selbst auf.
Why: Implementing ist ein eigenes Register und damit ein eigenes Gespraech (Praxis 2). Weil /chunk-plan den Planner ohnehin frisch spawnt, liefert die Datei die eigentliche Kontexttrennung; die neue Session ist zusaetzliche Hygiene fuer den Orchestrator.
Scope: briefing-interviewer.

## Edges

- related: [domain_readiness_frontier_empty_confirmed_next_register_2026_10_21](domain_readiness_frontier_empty_confirmed_next_register_2026_10_21.md)
