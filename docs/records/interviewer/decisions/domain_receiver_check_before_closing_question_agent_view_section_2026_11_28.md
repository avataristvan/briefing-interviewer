type: domain
topic: interviewer
perspective: user
created: 1795891860.322888
cue: Du aenderst das Briefing-Template oder das Interview-Ende, oder fragst, warum das Briefing einen Abschnitt "Sicht des Agenten" hat.
---

Decision: Vor der Abschlussfrage (b) fragt der Interviewer als Empfaenger-Check: "Wenn ich morgen in einer frischen Session nur mit diesem Briefing startete: wo muesste ich raten?" "Gut genug so" ist eine gueltige Antwort. Luecken, die eine Entscheidung brauchen, gehen als Fragen an den User zurueck an die Frontier; der Rest kommt als markierte Eintraege (`[Sicht des Agenten]`) unter Offene Punkte des Briefings und entfaellt, wenn die Antwort "gut genug" lautet. (Urspruenglich war dafuer ein eigener Abschnitt "Sicht des Agenten" vorgesehen; ersetzt durch [domain_briefing_fits_handoff_form_agent_view_is_open_point_2026_11_29](domain_briefing_fits_handoff_form_agent_view_is_open_point_2026_11_29.md).) Weil der Interviewer das Briefing mitgeschrieben hat und Kontext kennt, den es nicht traegt, ist seine Antwort befangen; bei einem grossen Vorhaben bietet er per AskUserQuestion einen frischen Subagent an, der nur die geschriebene Briefing-Datei liest; dessen Antworten tragen `[Sicht des Agenten: Subagent]`.
Why: Die Frage nach dem Bedarf des Empfaengers findet Luecken, die eine Kriterien-Pruefung uebersieht; vor dem Schreiben gestellt, kann die Antwort noch ins Briefing. Entschieden vom User am 2026-11-28, uebergeben aus der fabrica-Session.
Scope: briefing-interviewer, skills/interviewing/SKILL.md (### Receiver check, Template).

## Edges

- related: [domain_briefing_fits_handoff_form_agent_view_is_open_point_2026_11_29](domain_briefing_fits_handoff_form_agent_view_is_open_point_2026_11_29.md)
