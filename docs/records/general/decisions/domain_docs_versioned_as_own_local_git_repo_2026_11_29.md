type: domain
topic: general
perspective: user
created: 1795960978.635661
valid_until: 1795981009.487417
cue: Du willst Records oder docs committen, oder wunderst dich, warum docs/ im oeffentlichen Eltern-Repo nicht auftaucht.
---

Decision: docs/ von briefing-interviewer ist ein eigenes lokales verschachteltes Git-Repo (docs/.git, ohne Remote), nicht Teil des oeffentlichen Haupt-Repos; das Eltern-Repo schliesst /docs/ aus.
Why: Das Eltern-Repo ist oeffentlich auf GitHub und main enthaelt nur das Plugin (entschieden 2026-11-01); unversionierte Records blockierten Archivar und `mem cites` am Umschreiben. Aeltere, geschlossene Docs bleiben als bc443b0:docs/<Datei> (nicht öffentlich archiviert) zitierbar (lokaler Branch private/archive des Eltern-Repos).
Scope: briefing-interviewer. Evidence: docs/.git (Commit 8d396d1), .git/info/exclude des Eltern-Repos.

## Edges

- superseded_by: [domain_docs_published_in_public_plugin_repo_2026_11_29](domain_docs_published_in_public_plugin_repo_2026_11_29.md)
