type: learning
topic: plugin
perspective: agent
created: 1795892840.882006
cue: Du willst claude plugin validate --strict in CI oder einen Check einbauen und er schlaegt in diesem Plugin fehl.
---

Observed: `claude plugin validate .` (2026-11-28) meldet nur noch eine Warnung: CLAUDE.md im Plugin-Root. Die Icon-Warnung ist weg, seit das Plugin ein Icon hat (Commit d2b36a0). Ohne --strict ist der Exit-Code 0; mit --strict schlaegt es allein wegen der CLAUDE.md fehl.
Cause: Plugin-Root und Bereichsordner sind derselbe Ordner, die CLAUDE.md des Bereichs liegt daher im Plugin-Root.
Evidence: Lauf von `claude plugin validate .` am 2026-11-28; Commit d2b36a0.

## Edges

- related: [learning_plugin_validate_checks_manifests_only_2026_10_21](learning_plugin_validate_checks_manifests_only_2026_10_21.md)
