type: domain
topic: general
created: 1791626314.0
---

# Projektursprung und Ziel

**Decision:** Eigenes Projekt `briefing-interviewer`, abgespalten aus einer Session im Ordner `software-architecture-gathering` (2026-10-10).

**Why:**
- Die Software Architecture Gathering 2026 war dem User zu teuer. Stattdessen wollen wir die Abstracts selbst recherchieren: YouTube, Bücher, Artikel, Quellen der Speaker.
- Daraus entstand die Frage nach einer gemeinsamen Knowledge Base, siehe [domain_two_layer_knowledge_base_2026_10_10](domain_two_layer_knowledge_base_2026_10_10.md).
- Unabhängig davon: Chelsea Troys DDD-Europe-2026-Talk stellt Prinzipien vor, die der User als Arbeitsweise etablieren will.
- Ziel: ein **Interviewer-Agent**, der diesen Prinzipien folgt und den User führt, bis Briefings umsetzungsreif sind.
- Vermutung des Users: Viele Recherchen (auch die SAG-Abstracts) münden in ähnliche Ideen.

**Scope:** Agent-Design und die Wissensbasis dafür. Der SAG-Rohdatenbestand bleibt in `<workspace>/ai-architecture/software-architecture-gathering/` und wird hier nur referenziert.

## Edges

- related: [learning_origin_session_mixed_domains_2026_10_10](../learnings/learning_origin_session_mixed_domains_2026_10_10.md)
- related: [pattern_carry_only_conclusions_handoff_2026_10_10](../../practices/decisions/pattern_carry_only_conclusions_handoff_2026_10_10.md)
- related: [domain_briefing_is_troys_practice_3_handoff_2026_10_10](domain_briefing_is_troys_practice_3_handoff_2026_10_10.md)
