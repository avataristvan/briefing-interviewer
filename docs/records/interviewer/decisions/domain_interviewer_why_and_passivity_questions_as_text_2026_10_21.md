type: domain
topic: interviewer
perspective: user
created: 1792616720.414784
cue: Eine Interviewer-Runde wurde nur mit Option 1 beantwortet, und du willst nachfragen, warum.
---

Decision: Eine Klickrunde (jede Antwort der Runde = Option 1) loest genau eine Klartext-Frage aus, "ist das Zustimmung, und warum diese?"; danach endet der Turn. Warum-Frage und Passivitaets-Check fallen zusammen. Eine gemischte Runde ohne eigene Worte loest sie nicht mehr aus. Die Frage laeuft als normaler Text, nicht ueber AskUserQuestion.
Why: AskUserQuestion erzwingt Optionen, und in den Probelaeufen A und B wurde die offene Frage wieder per Klick beantwortet. Das Skill-Delta-Briefing definierte die Klickrunde genau so; der Ausloeser ersetzt die unbestimmte Formulierung im Absatz "Flattening risk". Umgesetzt vom the-coder (Stand: SKILL.md Abschnitt 3, bei Niederschrift noch nicht committet).
Scope: briefing-interviewer. Bewusste Ausnahme von der Regel "alle Fragen per AskUserQuestion". Evidence: bc443b0:docs/handoff-2026-10-21-skill-deltas.md (nicht öffentlich archiviert) (Punkte 3 und 4), docs/auswertung-probelaeufe-2026-10-21.md, skills/interviewing/SKILL.md Abschnitt 3.

## Edges

- related: [domain_interviewer_questions_via_askuserquestion_2026_10_21](domain_interviewer_questions_via_askuserquestion_2026_10_21.md)
