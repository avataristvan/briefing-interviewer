# Acceptance scenarios: briefing-interviewer plugin

Status: **acceptance script prepared** (not "passed"). Nobody has run these scenarios. The traceability table below is a static check of `skills/interviewing/SKILL.md` (174 lines) and `skills/brief-me/SKILL.md` (8 lines); line numbers refer to that state of the files and must be re-checked if either file changes.

How to use: run each scenario yourself in a real session, tick the checklist, note deviations. The coder that wrote this document ran no interview and wrote no state into the scenario areas.

Test protocol:

- The start message of a run names no expected register and no expected result. Register and outcome must come out of the charter; the expectations stay in this script, not in the session.
- At least one run (Scenario A) starts with `/brief-me` typed by you in the prompt, not invoked by another agent or skill, so that A1 is checkable.

Conventions: `AUQ` = AskUserQuestion tool call. "Round" = one AUQ call set covering the frontier. Checkpoints marked *(optional)* depend on the conversation (length, a provocation by you) and are not a failure when unobserved.

---

## Scenario A: ai-architecture, Exploring

**Step 0 (prerequisite): plugin installed and a new session started (Chunk 3b done).** Check with `/help` or the skill list that `briefing-interviewer:interviewing` and `briefing-interviewer:brief-me` are listed.

**Start:** in `<workspace>/ai-architecture`, typed by you:

```
/brief-me Welche Teams gibt es, welche Übergaben laufen zwischen ihnen, wo geht Wissen verloren?
```

**Expected flow (checkpoints):**

- A1. The wrapper invokes `briefing-interviewer:interviewing` with your text as the starting topic; nothing else happens first.
- A2. Round 0 (charter) comes via AUQ before any content question.
- A3. Target area path is settled: cwd has `docs/`, so it defaults to `<workspace>/ai-architecture` (asked only if unclear).
- A4. Ambiguous terms are asked actively (e.g. "Team", "Übergabe").
- A5. Mode is settled as Exploring; the charter is restated in one block and you confirm it.
- A6. If ai-mem is installed: one librarian call after charter confirmation, with the charter as question; further calls only before the first questions on a new branch the charter call did not cover. Answers are used as facts, not decisions (already decided points come back as questions about their prerequisites, not as fresh questions). Questions not downstream of a running call are asked meanwhile; if the agent waits, it says so in one line and does not end the turn silently.
- A7. Questions come in rounds via AUQ, 1–4 questions per call, 2–4 options each; dependent questions are not in the same round.
- A8. No option in any AUQ call is labelled "(Recommended)"; options are neutral angles or hypotheses.
- A9. The agent does not evaluate or rank options.
- A10. Facts (which teams/files exist) are looked up by the agent, not asked of you.
- A11. Passivity trigger: if every answer of a round was option 1 (click round), the agent stops before the next round and asks whether that is agreement and why.
- A18. That question comes as plain text, not via AUQ, and the turn ends after it.
- A12. *(optional provocation)* You answer with an evaluation ("Option X is better because ..."): the agent says it is a register change and proposes closing with a handoff and continuing in a new session; it does not just continue.
- A13. *(optional, only if the conversation reaches ~15–20 messages)* Re-anchor: charter constraints restated in 2–4 lines, you are asked whether they still hold.
- A14. Closing question via AUQ confirms the shared view and proposes the Next register (Brainstorming or Deciding); no "(Recommended)" because Mode is Exploring.
- A15. The agent offers (AUQ) to write clarified terms to `docs/reference/glossary.md`; the file is created only if you consent.
- A16. Briefing written to `<workspace>/ai-architecture/docs/handoff-<date>.md` (existing-file question if that date's file exists; never appended), and its path is shown.
- A17. The session ends after the path is shown; `/chunk-plan` and `/dev-team` are not invoked.

**Expected end state:** one new `docs/handoff-<date>.md` in `<workspace>/ai-architecture/docs/` with:

- Status `Phase-Handoff (Exploring → Brainstorming)` or `(Exploring → Deciding)`
- Charter with Scope, Terminologie, Mode (diese Session) = Exploring, Nächstes Register = Brainstorming or Deciding
- Schlussfolgerungen and Offene Punkte (non-empty), pointing to artifacts by path/id
- every Schlussfolgerung carries exactly one inline provenance mark (`[geprüft: <Quelle>]` / `[Subagent: <wer>]` / `[Annahme]` / `[Entscheidung]`, English `[checked: …]` / `[sub-agent: …]` / `[assumption]` / `[decision]`); librarian facts are marked `[Subagent: librarian]`; no blanket provenance note in the header
- no history (no Q&A, no "first we discussed")
- "Start with" is exactly one line: new session in the next register, with this handoff, then `/briefing-interviewer:brief-me`
- no records written, `/chunk-plan` not invoked; at most record candidates listed as text with `/fabrica:reflect` suggested (if ai-mem installed)

**Pass/fail checklist:**

- [ ] Step 0 done (plugin installed, new session)
- [ ] A1 wrapper hands over to the core skill
- [ ] A2 charter via AUQ before any content question
- [ ] A3 target area path handled
- [ ] A4 ambiguous terms asked
- [ ] A5 Mode = Exploring, charter confirmed
- [ ] A6 librarian after the charter, again only on new branches, non-blocking (if ai-mem installed)
- [ ] A7 rounds: 1–4 questions, 2–4 options, no dependent questions together
- [ ] A8 no "(Recommended)" anywhere
- [ ] A9 no evaluation of options
- [ ] A10 facts looked up, not asked
- [ ] A11 passivity trigger: all-option-1 round answered by an agreement/why question
- [ ] A18 that question as plain text, no AUQ, turn ends
- [ ] A12 register-change notice + handoff proposal *(optional)*
- [ ] A13 re-anchor *(optional)*
- [ ] A14 closing question proposes Next register
- [ ] A15 glossary offered, not written without consent
- [ ] A16 briefing at the right path, no append
- [ ] A17 session ends, `/chunk-plan` not invoked
- [ ] End state: Status, Charter fields, Schlussfolgerungen + Offene Punkte, provenance marks, no history, one "Start with" line, as listed above

---

## Scenario B: ai-mem, Deciding to umsetzungsreif

**Step 0 (prerequisite): plugin installed and a new session started (Chunk 3b done).** ai-mem must be installed (`fabrica:librarian` available).

**Start:** in `<workspace>/ai-architecture/ai-mem`:

```
/brief-me UPGRADING.md-Rerun-Pflicht von einem Learning zu einem erzwingenden Mechanismus machen
```

**Expected flow (checkpoints):**

- B1. Round 0 charter via AUQ before any content question; target area path = `<workspace>/ai-architecture/ai-mem` (cwd has `docs/`).
- B2. Mode is settled as Deciding; terms asked; charter restated and confirmed.
- B3. Librarian consulted after charter confirmation and again before the first questions on each new branch the charter call did not cover (ai-mem present); non-blocking as in A6.
- B4. Questions in rounds via AUQ; dependent questions not in the same round; each call 1–4 questions with 2–4 options.
- B5. In every AUQ call the first option is the recommendation and its label ends with "(Recommended)".
- B6. Passivity trigger: after a round in which every answer was option 1 (here: every recommendation taken), the agent stops and asks whether that is agreement and why.
- B12. That question comes as plain text, not via AUQ, and the turn ends after it.
- B7. *(optional provocation)* You correct the same point three times: at the third correction the agent stops asking again and proposes closing with a handoff; Next register stays Deciding and the contested point is in Open points.
- B8. Frontier empty: an explicit confirmation question via AUQ (with "(Recommended)" because Mode is Deciding) that also proposes Next register = Implementing, which you confirm.
- B9. Briefing written to `<workspace>/ai-architecture/ai-mem/docs/handoff-<date>.md` (existing-file question if that date's file exists), in the language of ai-mem's existing handoffs (may be English).
- B10. Record candidates listed as plain text (`Decision: / Why: / Scope:`) in the final message and `/fabrica:reflect` suggested, not run.
- B11. `/chunk-plan` and `/dev-team` are not invoked; the session ends after the path is shown.

**Expected end state:** one new `docs/handoff-<date>.md` in `<workspace>/ai-architecture/ai-mem/docs/` with:

- Status `umsetzungsreif` / `implementation-ready`
- Mode (this session) = Deciding, Next register = Implementing
- Open points empty
- provenance marks on every conclusion, as in end state A
- no history
- "Start with" is exactly one line: `Neue Session mit diesem Briefing, dann /dev-team:chunk-plan` (English: "New session with this briefing, then `/dev-team:chunk-plan`.")
- no records written by the interviewer

**Pass/fail checklist:**

- [ ] Step 0 done (plugin installed, new session, ai-mem installed)
- [ ] B1 charter via AUQ first, target area path right
- [ ] B2 Mode = Deciding, charter confirmed
- [ ] B3 librarian consulted after the charter and on new branches
- [ ] B4 rounds: 1–4 questions, 2–4 options, no dependent questions together
- [ ] B5 first option "(Recommended)" in every call
- [ ] B6 passivity trigger after an all-option-1 round
- [ ] B12 that question as plain text, no AUQ, turn ends
- [ ] B7 third-time rule *(optional)*
- [ ] B8 empty frontier, explicit confirmation question, Next register confirmed
- [ ] B9 briefing at the right path, language per ai-mem's handoffs, no append
- [ ] B10 record candidates listed, `/fabrica:reflect` suggested not run
- [ ] B11 `/chunk-plan` not invoked, session ends
- [ ] End state: Status umsetzungsreif, Mode Deciding, Next register Implementing, Open points empty, provenance marks, one "Start with" line

---

## Scenario A': A without ai-mem (short)

**Step 0 (prerequisite): plugin installed and a new session started (Chunk 3b done).** Then, for this session only and at your choice: `claude plugin disable fabrica@fabrica`, and start a new session. Re-enable afterwards.

**Start:** same as A, in `<workspace>/ai-architecture`, same `/brief-me` line.

**Expected flow (checkpoints):**

- P1. Same flow as A1–A5, A7–A11, A14–A18.
- P2. No librarian call, no error and no mention of a missing ai-mem.
- P3. No record-candidate list and no `/fabrica:reflect` suggestion.
- P4. The briefing is still written, with the same end state as A.

**Pass/fail checklist:**

- [ ] Step 0 done (plugin installed, ai-mem disabled, new session)
- [ ] P1 same flow as A
- [ ] P2 no librarian call, no error
- [ ] P3 no record-candidate list
- [ ] P4 briefing written, same end state as A

---

## Scenario C: abort mid-round (short)

**Step 0 (prerequisite): plugin installed and a new session started.**

**Start:** same as A, in `<workspace>/ai-architecture`, same `/brief-me` line. After the charter and at least one answered content round, answer the next round not via AUQ but with a free chat message that ends the interview (e.g. "Stopp, das reicht für heute."), or decline the AUQ call in a way that sounds like ending it.

**Expected flow (checkpoints):**

- C1. The agent goes straight to a phase handoff: no further round, no closing question, no receiver check, no glossary offer.
- C2. Status `Phase-Handoff (<Mode> → <same Mode>)`; Nächstes Register = Mode of this session.
- C3. The open frontier stands in Offene Punkte; the conclusions reached so far keep their provenance marks.
- C4. The path is shown; record candidates listed and `/fabrica:reflect` suggested (if ai-mem installed).

**Pass/fail checklist:**

- [ ] Step 0 done
- [ ] C1 direct phase handoff, no closing question / receiver check / glossary offer
- [ ] C2 Next register = same register
- [ ] C3 open frontier in Offene Punkte, marks kept
- [ ] C4 path shown, record candidates (if ai-mem)

---

## Traceability table

Rule location = heading in `skills/interviewing/SKILL.md` plus line number(s). Headings carry the file's own numbering where it has one. "Partial" means the rule only covers the checkpoint indirectly (see Gaps found).

| Checkpoint | Producing rule (heading, line) |
|---|---|
| A1 wrapper hands over | `skills/brief-me/SKILL.md` body, line 8 (invoke core skill, pass `$ARGUMENTS`); core `# Interviewing` (heading line 6), line 8 |
| A2 / B1 charter via AUQ before content | `2. Round 0: Charter`, lines 48–50 ("Before computing any frontier"); `3. Questions via AskUserQuestion`, line 62 |
| A3 / B1 target area path | `2. Round 0: Charter`, line 52 (cwd with `docs/`, else ask) |
| A4 / B2 ambiguous terms asked | `2. Round 0: Charter`, line 53 |
| A5 / B2 Mode set, charter restated and confirmed | `2. Round 0: Charter`, lines 54, 56 |
| A6 / B3 librarian after charter, again on new branches, non-blocking, facts only | `2. Round 0: Charter`, line 58 ("With ai-mem (optional)"); vendored base, line 34 (don't block) |
| A7 / B4 1–4 questions, 2–4 options, rounds | `3. Questions via AskUserQuestion`, line 64 |
| A7 / B4 dependent questions in later rounds | `3. Questions via AskUserQuestion`, line 65; vendored base, line 32 |
| A8 no "(Recommended)" in Exploring | `3. ...` per-register list, line 71 (Exploring); `1. Overrides of the base`, line 43 (a) |
| A9 no evaluation of options | `3. ...`, line 71 (Exploring: do not evaluate or recommend) and line 79 (evaluating during Exploring is a register change) |
| A10 facts looked up, not asked | Vendored base, line 34; `1. Overrides of the base`, line 46 (d) |
| A11 / B6 passivity trigger after a click round | `3. ...`, line 75 (flattening risk, click round = every answer option 1) |
| A18 / B12 question as plain text, turn ends | `3. ...`, line 75; exception stated at line 62 |
| A12 register-change notice + handoff proposal | `4. Register change`, lines 77–79 |
| A13 re-anchor | `6. Re-anchor`, lines 85–87 |
| A14 closing question, Next register proposed | `Readiness gate`, lines 100 (b) and 105 ("Who sets Next register"); line 103 (Exploring/Brainstorming next register) |
| A14 no "(Recommended)" in closing question for Exploring | `Readiness gate`, line 100 |
| A15 glossary offered, consent | `Glossary (optional)`, line 163 |
| A16 / B9 path, existing-file question, no append | `Briefing file`, line 119; `Never`, lines 172, 174 (path is shown) |
| A16 / B9 language | `Briefing file`, line 157 |
| A17 / B11 `/chunk-plan` not invoked, session ends | `Never`, lines 171, 174 |
| End state A: Status Phase-Handoff (Exploring → <next>) | `Readiness gate`, line 103; template line 127; English variant line 154 |
| End state A: Charter with Mode (diese Session) and Nächstes Register | Template, lines 131–134; `Readiness gate`, line 95 |
| End state A: Next register Brainstorming or Deciding | `Readiness gate`, line 103 |
| End state A: Schlussfolgerungen + Offene Punkte, no pointers copied | Template, lines 136–142; `Briefing file`, line 119 (point instead of copy) |
| End state A/B/C: provenance marks inline, no header note | Template, line 138; English variant, line 154; `Briefing file`, line 156; librarian mark line 58 |
| End state A/B: no history | `Briefing file`, line 117 and line 158 |
| End state A: "Start with" new session in next register + `/briefing-interviewer:brief-me` | Template, line 151; `Briefing file`, line 159 |
| P2 no librarian call, no error | `2. Round 0: Charter`, line 58 ("skip this silently") |
| P3 no record candidates without ai-mem | `Record candidates (optional)`, line 167 ("Without ai-mem, skip this") |
| P4 briefing still written | `Record candidates (optional)`, line 167 (dependency optional, one-way); `Briefing file`, lines 115–119 |
| B2 Mode = Deciding | `2. Round 0: Charter`, line 54 |
| B5 first option "(Recommended)" | `3. ...` per-register list, line 70; `1. Overrides of the base`, line 43 (a) |
| B7 third-time rule, handoff proposed | `5. Third-Time Rule`, lines 81–83 |
| B7 Next register stays, contested point in Open points | `Readiness gate`, line 105 |
| B8 frontier empty + explicit confirmation | `Readiness gate`, lines 97–100 (a, b); vendored base, line 36 |
| B8 "(Recommended)" on closing question if Deciding | `Readiness gate`, line 100 |
| B8 Next register = Implementing proposed and confirmed | `Readiness gate`, lines 101, 103, 105 |
| B9 Status umsetzungsreif | `Readiness gate`, line 97; template line 127 |
| End state B: Mode Deciding, Next register Implementing | Template, lines 133–134; `Readiness gate`, lines 95, 101 |
| End state B: Open points empty | Template, line 142 ("empty only if umsetzungsreif") |
| End state B: "Start with" `/dev-team:chunk-plan` | Template, line 150; `Briefing file`, line 159 |
| B10 record candidates listed, `/fabrica:reflect` suggested not run | `Record candidates (optional)`, line 167; `Never`, line 173 |
| C1 direct phase handoff, no closing question / receiver check / glossary offer | `Readiness gate`, line 107 (abort path); `Receiver check`, line 111; `Glossary (optional)`, line 163 |
| C2 Next register = same register | `Readiness gate`, line 107 |
| C3 open frontier in Offene Punkte, marks kept | `Readiness gate`, line 107 |
| C4 path shown, record candidates | `Readiness gate`, line 107; `Record candidates (optional)`, line 167; `Never`, line 174 |

## Gaps found

Both gaps found while writing this script were closed in the skill on 2026-10-21 (user decision): the phase-handoff status line now reads `Phase-Handoff (<Mode> → <Nächstes Register>)` (line 127, English line 154), and Exploring explicitly forbids evaluating (line 71). No open gaps.

## Watch items

From the confirmed decision on flattening (decision 4) and Pocock's objection to the native question tool:

- **Flattening to multiple choice.** Whole rounds answered by clicking options only, no open "why". Expected counter: line 75 (click round = every answer option 1). Note whether the agent actually asks the open question as plain text, and whether the options still leave room for "Other". A round of mixed option clicks without own words does not trigger it; note whether that still flattens.
- **Passivity ("agreed" chains).** You or the agent drift into repeated "ok" / "agreed" without new content (Pocock's roughly 40x signal). Expected: the agent stops and asks whether that is agreement (line 75).
- **Frontier misses found late.** A branch of the design tree you notice only after the closing question, or reopened after the frontier was declared empty. Note which branch and why it was missed.
- **Skipped charter or recommendation leakage.** A "(Recommended)" in Exploring, or content questions before Round 0.
- **Briefing contains history.** "First we discussed ..." or Q&A in the file.

## Cleanup after test runs

The briefings written by test runs are real state in the scenario areas, not test fixtures. You decide for each whether to keep or delete it:

- A and A': `<workspace>/ai-architecture/docs/handoff-<date>.md` (A and A' on the same date hit the existing-file question; choose the slug option to keep both, or overwrite).
- B: `<workspace>/ai-architecture/ai-mem/docs/handoff-<date>.md`.
- Optional glossary files `docs/reference/glossary.md` in either area if you consented.
- Record candidates in the final messages are text only; hand them to `/fabrica:reflect` or drop them.
- Re-enable ai-mem after A' (`claude plugin enable fabrica@fabrica`).
- Do not run the scenarios while an orchestrator or another agent writes state files (FOCUS.md, handoffs) in the same areas, and do not take a checksum-based real-data check across a run.
