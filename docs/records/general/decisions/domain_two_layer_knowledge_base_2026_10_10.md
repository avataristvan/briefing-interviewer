type: domain
topic: general
created: 1791626314.0
---

# Wissensbasis in zwei Ebenen: Quellen vs. Records

**Decision:**
1. **Quellen-Ebene (roh, nachprüfbar):**
   - `sources/<slug>.md`: eine Datei pro Quelle. Frontmatter: type, url, author, date, found_via, status (offen / überflogen / transcribed / summarized). Body trennt strikt „Kernaussagen (was die Quelle sagt)“ mit Zeitstempeln/Zitaten von „Unsere Notizen (was wir folgern)“.
   - `transcripts/<id>/`: Volltexte.
2. **Destillat-Ebene:** `docs/records/` im ai-mem-ADR-Format. Learnings sind Beobachtungen aus Quellen, Decisions/Patterns das, was wir übernehmen, verknüpft per `derived_from`.

**Why:** Die Trennung von „was die Quelle sagt“ und „was wir folgern“ macht Aussagen nachprüfbar und passt zum ehrlichen epistemischen Arbeitsstil des Users. Records im ai-mem-Format erreicht der Librarian projektübergreifend.

**Scope:** Gilt für die Recherche in diesem Projekt. Die SAG-Recherche ist ein eigener Bereich (`<workspace>/ai-architecture/software-architecture-gathering/`) und nutzt dort dasselbe Muster.

**Stand:** Die Records wurden am 2026-10-10 von Hand angelegt; der damals offene Import in eine ai-mem-Collection ist durch die Ordner-Bereiche (`docs/records/` als Bereich) erledigt.

## Edges

- related: [domain_project_origin_2026_10_10](domain_project_origin_2026_10_10.md)
