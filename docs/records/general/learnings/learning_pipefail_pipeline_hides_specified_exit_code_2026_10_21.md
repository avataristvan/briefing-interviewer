type: learning
topic: general
perspective: the-coder
created: 1792616765.851556
cue: Du schreibst ein Shell-Skript mit set -euo pipefail und festgelegten Exit-Codes fuer fehlende Eingaben.
---

Observed: Unter `set -euo pipefail` endet eine `$(cmd | cut)`-Pipeline bei fehlender Eingabedatei mit dem Status des Werkzeugs, nicht mit dem spezifizierten Exit-Code. Die Selbsttests haben das nicht abgedeckt; erst der Reviewer hat es gefunden.
Cause: Der Fehlerstatus der Pipeline in der Command Substitution schlaegt vor dem eigenen Exit-Code durch.
Evidence: scripts/check-vendor.sh, Review von Chunk 0/1 (2026-10-21). Regel: explizite `[ -f ]`-Guards vor der Pipeline.
