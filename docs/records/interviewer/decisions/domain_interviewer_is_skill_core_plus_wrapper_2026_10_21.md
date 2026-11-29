type: domain
topic: interviewer
perspective: user
created: 1792616720.916577
cue: Du fragst, in welcher Form der Interviewer existiert (Agent oder Skill), wie er ausgeloest wird und ob er ai-mem braucht.
---

Decision: Der Interviewer ist ein Skill: ein Kern-Skill `interviewing`, den das Modell aufrufen kann, plus ein duenner Wrapper `brief-me`, den der User per Slash aufruft (Pococks Muster). Andere Skills rufen den Kern auf. Seine Praxis-Regeln stehen inline in der SKILL.md mit Record-Ids; docs/records wird zur Laufzeit nicht gelesen. Der Librarian-Aufruf beim Start ist optional und laeuft nur, wenn der Agent-Typ verfuegbar ist.
Why: Der Skill soll ohne ai-mem funktionieren und eine einzige, in sich geschlossene Datei bleiben (${CLAUDE_PLUGIN_ROOT} ist unzuverlaessig). Loest die urspruenglich offenen Entwurfsfragen zur Form (Agent oder Skill, Lesen der Praxis-Records) und zum Ausloeser; die Fragen zu Umsetzungsreife und Verhaeltnis zu /chunk-plan beantworten die Records zu Umsetzungsreife und zur Briefing-Grenze.
Scope: briefing-interviewer.

## Edges

- related: [domain_interviewer_core_is_pocock_grilling_with_delta_2026_10_21](domain_interviewer_core_is_pocock_grilling_with_delta_2026_10_21.md)
