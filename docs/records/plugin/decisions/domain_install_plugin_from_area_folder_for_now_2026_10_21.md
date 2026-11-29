type: domain
topic: plugin
perspective: user
created: 1792616743.810078
cue: Du installierst das briefing-interviewer-Plugin und fragst, ob es aus einem sauberen Clone statt aus dem Bereichsordner kommen muss.
---

Decision: Das Plugin briefing-interviewer wird vorerst direkt aus dem Bereichsordner installiert, nicht aus einem sauberen Clone.
Why: Bewusste Abweichung vom Grundsatz, Plugins aus einem sauberen Clone zu installieren (eine fabrica-Entscheidung zur Plugin-Installation aus einem sauberen Clone, ohne Verweis): Es gibt kein git, und es gibt keine privaten Dateien, die ein Clone fernhalten muesste. Nach einem spaeteren git init wird neu entschieden. Folge: Die Cache-Kopie enthaelt audio/ und transcripts/ (siehe [learning_plugin_cache_copy_is_dead_loads_in_place_2026_10_21](../learnings/learning_plugin_cache_copy_is_dead_loads_in_place_2026_10_21.md)).
Scope: briefing-interviewer, Plugin-Installation.

## Edges

- related: [learning_plugin_cache_copy_is_dead_loads_in_place_2026_10_21](../learnings/learning_plugin_cache_copy_is_dead_loads_in_place_2026_10_21.md)
