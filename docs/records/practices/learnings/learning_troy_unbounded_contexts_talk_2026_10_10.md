type: learning
topic: practices
created: 1791626314.0
---

# Chelsea Troy: Probleme mit LLM-Gesprächen sind fehlende Kontextgrenzen (DDD Europe 2026)

Quelle: [The Curse of Unbounded Contexts](https://www.youtube.com/watch?v=J6OZhCTVgHI) · Zusammenfassung: sources/troy-curse-of-unbounded-contexts-dddeu-2026.md (nicht öffentlich)

Beobachtung (was die Quelle sagt, nicht unsere Folgerung):
- Gemeinsame Wurzel aller vier Fehlermuster ist ein nicht begrenzter Gesprächskontext. DDD hat dafür das Vokabular: Bounded Context. Ambiguität ist unvermeidlich, das Problem ist, sie nicht anzuerkennen.
- Der blinkende Cursor ist eine Einladung, keine Grenze. Das Tool erinnert nicht an Scope oder Kohärenz.
- Fehlermuster:
  1. Sprach-Mismatch am Start: beide Seiten sind sich sicher, meinen aber Verschiedenes.
  2. Kontext verwässert sein eigenes Signal: frühe Constraints sind nicht vergessen, sie verlieren relatives Gewicht.
  3. Ein Kontext, mehrere Register: Antworten werden halb Erklärung, halb Vorschlag.
  4. Kurswechsel greift nicht, weil Altes weiter mit Neuem konkurriert.
- Vier Register: Exploring, Brainstorming, Deciding, Implementing. Generieren und Bewerten sind getrennte Denkmodi. Wurzel: ihr Talk „Debugging Techniques for Uncertain Times“ (2020), Investigation vs. Productivity Mode.
- Leichte Heuristiken (Pareto statt voller Prompt/Verify-Disziplin, die in der Praxis keiner durchhält):
  - alle 15–20 Nachrichten Constraints re-ankern
  - bei der ersten Überraschung fragen „Was hast du unter X verstanden?“ statt zu korrigieren
  - mehr als ~2× „nein, nicht so“ → frisch starten
- 2×2-Matrix Erfolgsbedingung (klar/unscharf) × Domänenklarheit (eng/unscharf): LLMs glänzen bei klar+eng. Bei unscharfer Domäne ist Kontextdisziplin kritisch, weil man die Domäne gemeinsam mit dem Tool entdeckt.
- Selbstverständnis: „not tips and tricks, but practices“ – dieselben wie in der Zusammenarbeit mit Menschen.

Daraus abgeleitet: [pattern_conversation_charter_2026_10_10](../decisions/pattern_conversation_charter_2026_10_10.md), [pattern_one_conversation_one_domain_2026_10_10](../decisions/pattern_one_conversation_one_domain_2026_10_10.md), [pattern_carry_only_conclusions_handoff_2026_10_10](../decisions/pattern_carry_only_conclusions_handoff_2026_10_10.md), [pattern_anti_corruption_layer_moment_2026_10_10](../decisions/pattern_anti_corruption_layer_moment_2026_10_10.md).
