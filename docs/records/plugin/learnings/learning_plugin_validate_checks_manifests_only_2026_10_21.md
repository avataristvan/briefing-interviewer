type: learning
topic: plugin
perspective: agent
created: 1792616765.614007
cue: Du verlaesst dich auf claude plugin validate fuer ein Plugin mit Skills, oder --strict schlaegt fehl.
---

Observed: `claude plugin validate` (2.1.305) prueft nur die Plugin-Manifeste, nicht den Inhalt der SKILL.md-Dateien; Inhalte brauchen eigene Checks. Pococks grilling enthaelt ein inneres `---` in einem Code-Fence, an dem ein naives Abschneiden der Frontmatter scheitert. Es warnt bei einer CLAUDE.md im Plugin-Root (wird nicht als Kontext geladen); ohne --strict aendert die Warnung den Exit-Code nicht (0), mit --strict wird sie zum Fehler. Fallen Plugin-Root und Bereichsordner zusammen, ist strict also nie gruen. (Die damalige Icon-Warnung ICON_MISSING ist seit Commit d2b36a0 weg, siehe das Folge-Learning.)
Cause: Validierung deckt Manifeste ab; CLAUDE.md im Root ist fuer Plugins kein Kontext.
Evidence: Chunks 0/1/2b-3 der Plugin-Umsetzung 2026-10-21; scripts/check-vendor.sh; [learning_plugin_validate_strict_fails_only_on_root_claude_md_2026_11_28](learning_plugin_validate_strict_fails_only_on_root_claude_md_2026_11_28.md).

## Edges

- related: [learning_plugin_validate_strict_fails_only_on_root_claude_md_2026_11_28](learning_plugin_validate_strict_fails_only_on_root_claude_md_2026_11_28.md)
