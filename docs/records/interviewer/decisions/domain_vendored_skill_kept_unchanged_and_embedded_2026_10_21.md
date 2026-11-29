type: domain
topic: interviewer
perspective: agent
created: 1792616721.708474
cue: Du willst einen Fremd-Skill in ein Plugin uebernehmen und fragst, wie man ihn vendort und Drift erkennt.
---

Decision: Ein vendorter Fremd-Skill wird als unveraenderte Kopie ausserhalb von skills/ gehalten (vendor/mattpocock-skills/grilling/, mit LICENSE und VENDORED.md samt SHA/sha256) und zusaetzlich wortgleich zwischen Markern in unserem Skill eingebettet. scripts/check-vendor.sh prueft beides.
Why: Zur Laufzeit gibt es eine Datei, der Upstream-Text bleibt erkennbar, und Drift faellt auf.
Scope: briefing-interviewer-Plugin. Stand der Kopie: grilling v1.3.1, Commit 24fe0ef. Die Entscheidung stand zuerst nur in bc443b0:docs/handoff-2026-10-20.md (nicht öffentlich archiviert).

## Edges

- related: [domain_interviewer_core_is_pocock_grilling_with_delta_2026_10_21](domain_interviewer_core_is_pocock_grilling_with_delta_2026_10_21.md)
- related: [learning_mem_cites_and_lint_see_different_handoff_citations_2026_11_29](../../general/learnings/learning_mem_cites_and_lint_see_different_handoff_citations_2026_11_29.md)
