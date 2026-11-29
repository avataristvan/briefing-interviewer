type: domain
topic: interviewer
perspective: user
created: 1795974416.897676
cue: Du aenderst das Briefing-Template, oder fragst, warum es keinen eigenen Abschnitt "Sicht des Agenten" gibt.
---

Decision: Die Form eines Handoffs bestimmt die Dokumentations-Map des Fabrica-Rahmens (Ablageort und vier Teile: Charter, Schlussfolgerungen, Offene Punkte, Start mit); das Briefing-Template (skills/interviewing/SKILL.md, "Briefing file") passt hinein. Ueberschriften duerfen in der Sprache des Bereichs stehen ("Schlussfolgerungen", "Offene Punkte"). Die "Sicht des Agenten" aus dem Empfaenger-Check ist kein eigener Abschnitt mehr, sondern steht unter Offene Punkte als Eintraege mit der Marke `[Sicht des Agenten]` / `[Agent's view]`; die Antworten des Subagents tragen `[Sicht des Agenten: Subagent]`.
Why: Ein Handoff-Lint hat das alte Template in einem Projekt des Users (2026-11-29) blockiert. Was eine frische Session raten muesste, ist ohnehin ein offener Punkt. Verworfen: das Template mit eigenem Abschnitt behalten und den Lint lockern; die Form soll an einer Stelle liegen.
Scope: skills/interviewing/SKILL.md, Plugin 0.3.1 (beim Schreiben noch nicht committet). Ersetzt den Abschnittsteil von [domain_receiver_check_before_closing_question_agent_view_section_2026_11_28](domain_receiver_check_before_closing_question_agent_view_section_2026_11_28.md); der Empfaenger-Check selbst gilt weiter.

## Edges

- related: [domain_receiver_check_before_closing_question_agent_view_section_2026_11_28](domain_receiver_check_before_closing_question_agent_view_section_2026_11_28.md)
