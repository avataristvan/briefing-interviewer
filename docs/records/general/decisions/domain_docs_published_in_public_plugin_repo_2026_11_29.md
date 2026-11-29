type: domain
topic: general
perspective: user
created: 1795981009.269451
cue: Du fragst, ob docs/ oeffentlich sein darf, oder wo die Records von briefing-interviewer versioniert sind.
---

Decision: docs/ von briefing-interviewer wird im oeffentlichen Plugin-Repo auf main veroeffentlicht, als normaler Ordner und ohne die Historie des lokalen docs-Repos; das separate lokale docs-Repo entfaellt. Vor der Veroeffentlichung: keine absoluten Pfade mit dem Benutzernamen, keine privaten Projektnamen, Commit-Pins ins nicht oeffentliche Archiv sind als solche markiert.
Why: Der User hat den Inhalt geprueft (nichts Persoenliches), und das Repo soll mit seinen Records fuer sich stehen. Die Alternative (docs/ lokal halten, entschieden 2026-11-01 und 2026-11-29) ist damit aufgehoben.
Scope: briefing-interviewer, docs/ einschliesslich docs/records/. Pins der Form bc443b0:docs/... zeigen auf einen lokalen, nicht oeffentlichen Branch und sind mit "(nicht öffentlich archiviert)" markiert; sources/ ist nicht Teil des oeffentlichen Repos.

## Edges

- supersedes: [domain_docs_versioned_as_own_local_git_repo_2026_11_29](domain_docs_versioned_as_own_local_git_repo_2026_11_29.md)
