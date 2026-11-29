type: domain
topic: interviewer
perspective: user
created: 1792616721.182832
cue: Du willst den Interviewer verpacken oder pruefen, ob Pococks Plugin installiert werden soll oder ein eigenes Plugin noetig ist.
---

Decision: Der Interviewer wird ein Skill in einem eigenen Plugin `briefing-interviewer` (Muster wie ai-mem: lokaler Verzeichnis-Marketplace); Plugin-Root ist die Wurzel von briefing-interviewer/. grilling wird kopiert, Pococks Plugin wird nicht installiert. ai-mem ist optional: Librarian und Archivar werden genutzt, wenn sie installiert sind.
Why: Pococks Plugin braechte rund zehn Skills mit, die das Modell selbst ausloest (code-review, tdd, research, prototype) und die mit Dev-Team und Review kollidieren wuerden (Grund des Kopierens: agent). Das Plugin soll auch ohne ai-mem laufen.
Scope: briefing-interviewer-Plugin. Passend zum eigenen Plugin des Dev-Teams (eine dev-team-Entscheidung zur eigenen Plugin-Verpackung, ohne Verweis).

## Edges

- related: [domain_interviewer_is_skill_core_plus_wrapper_2026_10_21](domain_interviewer_is_skill_core_plus_wrapper_2026_10_21.md)
- related: [domain_librarian_asked_again_per_new_design_branch_non_blocking_2026_11_29](domain_librarian_asked_again_per_new_design_branch_non_blocking_2026_11_29.md)
