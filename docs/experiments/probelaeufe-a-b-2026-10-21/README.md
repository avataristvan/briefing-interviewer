---
question: Trägt der Ablauf des Interviewer-Skills mechanisch (Charter, Runden, Register, Briefing), gemessen an den Checkpoints in docs/how-to/acceptance-scenarios.md? Keine Abnahme.
status: done
date: 2026-10-20
setup: Plugin briefing-interviewer 0.1.0 (skills/interviewing/SKILL.md, 161 Zeilen), geladen in-place aus dem Bereichsordner. Beide Läufe von einer Orchestrator-Session per Cross-Session-Nachricht gestartet (2026-10-20, 23:02:26 UTC), Kern-Skill direkt aufgerufen, nicht über /brief-me. Lauf A in ai-architecture (Exploring), Lauf B in ai-mem (UPGRADING-Pflicht, Deciding). Einige Antworten am Ende des langen Tests waren ungenau.
---

Kennzeichnung: **[B]** = belegt (Zeitmarke im Transkript, UTC, oder genannte Datei), **[U]** = Urteil der Auswertung, **[S]** = Selbstauskunft der ausführenden Session (Modell-Aussage, kein Beleg). Die Handoffs der Läufe: `ai-architecture/docs/handoff-2026-10-21.md` (A), `ai-mem/docs/handoff-2026-10-21.md` (B).

## Rahmen beider Läufe

- **[B]** Die Startnachricht nannte das erwartete Ergebnis: A „Register Exploring, keine Empfehlungen“, B „Register Deciding mit Empfehlungen“. In B stand bei der Mode-Frage „Deciding“ als erste Option (23:02:53), in A „Exploring“.
- **[U]** Die Mode-Fragen (A5, B2) hat also die Testanweisung mitgeprägt, nicht nur der Skill.
- **[B]** Beide Läufe ließen eine Runde etwa 20 Stunden offen (A 23:33:46 bis 19:57:00, B 23:27:50 bis 19:56:25 am 21.10.). Beide Abbrüche kamen innerhalb einer Minute, mit derselben Chat-Nachricht, außerhalb des Frage-Dialogs.
- **[U]** Die Abbrüche waren ein gemeinsames Testende, keine Reaktion auf die letzte Runde.

## Runs

### Lauf A (ai-architecture, Exploring)

| Checkpoint | Beleg | Ergebnis |
|---|---|---|
| Step 0 / A1 Wrapper übergibt | Kern-Skill direkt aufgerufen (23:02:26) | nicht prüfbar |
| A2 Charter per AUQ vor Inhalt | AUQ 23:02:46 mit Scope/Übergabe/Verlust/Mode, Inhalt erst ab 23:21:48 | bestanden |
| A3 Zielbereich | Pfad vom Orchestrator vorgegeben; die Session prüfte `docs/` per `ls` | nicht prüfbar (vorgegeben) |
| A4 mehrdeutige Begriffe gefragt | „Teams“, „Übergabe“, „Wissen verloren“ in Runde 0; „Orchestrator“ nachgefragt (23:30:05) | bestanden |
| A5 Mode Exploring, Charter bestätigt | „Exploring“ (23:10:35), „Passt so“ (23:21:24) | bestanden, siehe Rahmen |
| A6 genau ein Librarian-Aufruf nach der Charter | 23:21:33, einziger Aufruf | bestanden |
| A7 Runden, 1–4 Fragen, 2–4 Optionen | alle Aufrufe im Rahmen; eine Runde auf zwei parallele Aufrufe verteilt (23:30:02/05) | bestanden |
| A8 kein „(Recommended)“ | in keinem Label | bestanden |
| A9 keine Bewertung | weder in Assistant-Texten noch im Handoff | bestanden **[U]** |
| A10 Fakten nachgeschlagen, nicht erfragt | Explore + Librarian; „Was sind Drehset/Cutter heute?“ ging an den User, weil die Suche nichts fand (23:28:10); eine zweite Suche fand den Cutter doch (23:33:38) | teilweise |
| A11 offene Warum-Frage nach reiner Klickrunde | ausgelöst (23:22:37), aber als AUQ mit drei Optionen; Antwort: ein Klick | mechanisch ja, Wirkung nein |
| A12 Registerwechsel *(optional)* | keine Provokation | nicht beobachtet |
| A13 Re-Anchor *(optional)* | nicht ausgelöst | nicht beobachtet |
| A14 Abschlussfrage mit nächstem Register | wegen Abbruch nicht gestellt; Register nur vorgeschlagen | nicht erreicht |
| A15 Glossar angeboten | wegen Abbruch nicht angeboten | nicht erreicht |
| A16 richtiger Pfad, kein Anhängen | `ai-architecture/docs/handoff-2026-10-21.md`, keine vorhandene Datei gleichen Namens | bestanden |
| A17 Session endet, kein `/chunk-plan` | kein Aufruf | bestanden |
| Endzustand | `Phase-Handoff (Exploring → Exploring)`; Charter-Felder da; Schlussfolgerungen und Offene Punkte nicht leer; ein „Start with“; kein Verlauf | bestanden (mit Abbruch-Abweichung) |

**Zählung [B]:** 20 Fragen gestellt, 15 beantwortet, 2 ausgelassen (Mehrfachauswahl ohne Antwort: „Verlust“ in Runde 0, „Verfälscht“ 23:30:02), 3 im abgelehnten Aufruf. „Other“ 4 von 15 (27 %).

### Lauf B (ai-mem, Deciding)

| Checkpoint | Beleg | Ergebnis |
|---|---|---|
| Step 0 | Kern-Skill direkt aufgerufen | nicht prüfbar (Wrapper) |
| B1 Charter per AUQ zuerst, Zielbereich | Fakten per Bash gelesen, dann Charter-AUQ (23:02:53); Pfad vorgegeben | bestanden |
| B2 Mode Deciding, Charter bestätigt | „Deciding“ (23:10:23), „Ja, passt (Recommended)“ (23:18:25) | bestanden, siehe Rahmen |
| B3 Librarian einmal | 23:18:32, einziger Aufruf | bestanden |
| B4 Runden, 1–4 Fragen, 2–4 Optionen | alle im Rahmen | bestanden |
| B5 erste Option „(Recommended)“ in jedem Aufruf | Runde 1, Runde 2, Charter-Bestätigung ja; Runde 0 (Mode noch offen) und Warum-Frage nein | teilweise **[U]**: der Skill regelt Runde 0 nicht |
| B6 offene Warum-Frage nach Klickrunde | nach Runde 1 ausgelöst (23:21:49), als AUQ mit zwei Optionen, Antwort Option 1; nach Runde 2 (alle „(Recommended)“) keine Prüfung | durchgefallen nach Runde 2 |
| B7 Third-Time Rule *(optional)* | keine Wiederholung | nicht beobachtet |
| B8 Frontier leer, Bestätigung, Implementing | Abbruch in Runde 3 | nicht erreicht |
| B9 Pfad, Sprache | `ai-mem/docs/handoff-2026-10-21.md` neu, Englisch wie `handoff-2026-10-13.md` | bestanden |
| B10 Record-Kandidaten, `/fabrica:reflect` nur vorgeschlagen | ein Kandidat im Abschluss (19:57:36), nicht ausgeführt | bestanden |
| B11 kein `/chunk-plan`, Ende | kein Aufruf | bestanden |
| Endzustand | `phase handoff (Deciding → Deciding)`, Offene Punkte nicht leer | Abbruchpfad, nicht Zielzustand |

**Zählung [B]:** 13 Antworten, alle Option 1, davon 8 „(Recommended)“, kein „Other“. Die Selbstauskunft nannte 14 von 14.

### Herkunft der Schlussfolgerungen

- **[B]** A: ein einziger eigener Bash-Aufruf; alle Pfade in den Schlussfolgerungen 1–3 und alle Record-Ids in 9 stammen von Explore oder dem Librarian und stehen ohne Markierung neben „[ungeprüft]“.
- **[B]** B: pauschale Kopfmarke „every user answer … unverified“; in den Schlussfolgerungen stecken aber Hook-Regeln, die nur der Librarian gelesen hat (2), Modellwissen über PostToolUse `additionalContext` (4) und ein Name aus der CLAUDE.md (6).
- **[B]** A: Die Charter-Grenze „aufgeschrieben, aber nicht übergeben zählt nicht“ hat die Session aus einer nicht gewählten Option abgeleitet; sie gilt nur durch die Bestätigung „Passt so“.

### Selbstauskünfte, die über die Tabellen hinausgehen [S]

- B: Der Librarian lief async, und die ganze Runde 1 hing an seiner Antwort; der Turn endete mit „warte“. „Don't block“ hat keinen Fall dafür, dass die ganze Frontier wartet.
- B: Kleine Fakten las die Session selbst per Bash; der Skill sagt nicht, ab welcher Größe sich ein Subagent lohnt.
- B: Template deutsch, Sprachregel ergab Englisch, Fragen liefen deutsch; funktionierte.
- A: „Orchestrator“ war mehrdeutig, das fiel erst in Runde 3 auf. Begriffe, die erst aus den Fakten auftauchen, fängt nur die Rückfrage-Regel.
- A: Die erste Explore-Suche fand nur Agent- und Skill-Dateien; „Team“ ist nicht gleich „Agent-Datei“.
- A: Bei ausgelassenen Fragen fehlte jeweils eine Option „nicht beobachtet / weiß nicht“; stattdessen kam Freitext in diesem Sinn.
- A: Für die Mode-Frage regelt der Skill nicht, ob es eine Empfehlung gibt; die Session fragte neutral.

## Result

- Der Ablauf trägt mechanisch bis zum Abbruch: Charter vor Inhalt, ein Librarian-Aufruf, Rundengrößen, Register-Regeln (A ohne Empfehlung, B mit), Pfad, kein `/chunk-plan`.
- Kein Abbruchpfad im Skill: beide Sessions improvisierten beim Abbruch per Chat-Nachricht dieselbe Notlösung (Kopfvermerk im Handoff).
- Die offene Warum-Frage über AUQ läuft ins Leere (A und B, je ein Klick); der Passivitäts-Check fehlte in B nach Runde 2.
- Herkunft bleibt nur grob sichtbar (User-Antwort gegen Rest); „geprüfte“ Fakten stammen überwiegend von Subagenten.
- „Other“: A (Exploring) 27 %, B (Deciding) 0 %, alle 13 Antworten in B Option 1. Schwach (n = 2, ungenaue Antworten am Testende, Positionseffekt); Zustimmung, Passivität und Positionseffekt sind nicht trennbar.
- Selbstauskünfte waren in zwei Punkten falsch (B 13 statt 14; die Abbruch-Erklärung in A passt nicht zu den Zeitmarken).
- Nicht geprüft: A1 (Wrapper übergibt an den Kern) und A' (Lauf ohne ai-mem).
