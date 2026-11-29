type: learning
topic: plugin
perspective: user
created: 1792616781.367537
cue: Nach claude plugin install aus einem Verzeichnis-Marketplace liegt eine grosse Cache-Kopie; du fragst, ob Kopie oder Ordner laeuft.
---

Observed: Auch briefing-interviewer laedt in-place aus dem Ordner: In beiden Probelaeufen lautet "Base directory for this skill" auf den Ordnerpfad, obwohl installed_plugins.json als installPath den Cache nennt. Nach `claude plugin install` (CLI 2.1.305) liegt trotzdem eine Kopie des ganzen Ordners in ~/.claude/plugins/cache/briefing-interviewer (84 MB, audio/ und transcripts/ inklusive); sie beachtet .gitignore nicht. `plugin list` zeigt "Read from: <Bereichsordner>". Der User hat die Kopie als tote Kopie hingenommen.
Cause: Claude Code unterscheidet in-place (lokale Directory-Quelle) von kopierten Plugins; die Kopie wird trotzdem angelegt, aber nicht gelesen.
Evidence: Transkripte der Probelaeufe A und B (docs/experiments/probelaeufe-a-b-2026-10-21/README.md); deckt sich mit einem fabrica-Learning zum Laden lokaler Marketplace-Plugins in-place (ohne Verweis), das die Kopie selbst beschreibt.
