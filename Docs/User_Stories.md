# User Stories — Document-Controlled, Permission-Matrix Enterprise RAG (Phase 1)

| Field | Value |
|---|---|
| Document | docs/user-stories.md |
| Version | 0.3 (Draft) |
| Date | 2026-12-10 |
| Author | Arda |
| Source | docs/BRD.md v0.4 |

Format: *As a [role], I want [goal], so that [benefit].* Acceptance criteria use Given / When / Then.

---

## Epic 1 — Question Answering

### US-01 — Answer from authorized, current documents
**Traces to:** BR-01
As a **field / maintenance staff** member, I want to ask questions in natural language and get answers from current procedures, so that I can do my job correctly without searching documents manually.

**Acceptance criteria**
- **AC-01.1:** Given a question covered by an Internal procedure, when I ask it, then the answer is based only on the current published revision.
- **AC-01.2:** Given a document whose status is "withdrawn" in the master record, when I ask about its content, then that document is not used in the answer.

### US-02 — See the source of every answer
**Traces to:** BR-02
As a **field / maintenance staff** member, I want every answer to show the document code, clause number and revision, so that I can verify it and cite it in my work.

**Acceptance criteria**
- **AC-02.1:** Given any answer, when it is displayed, then it lists at least one source with document code, clause number and revision.
- **AC-02.2:** Given an answer built from several documents, when it is displayed, then each source is listed separately.

### US-03 — No guessing when there is no source
**Traces to:** BR-03, BRL-06
As a **department manager**, I want the system to give a fixed "no information" message when there is no supporting document, so that my team never acts on invented instructions.

**Acceptance criteria**
- **AC-03.1:** Given a question not covered by any accessible document, when I ask it, then the system replies with the fixed "no information" message and shows no source.
- **AC-03.2:** Given retrieved chunks below the grounding threshold, when the answer is generated, then the system replies with the fixed "no information" message instead of answering.

---

## Epic 2 — Permissions

### US-04 — Department manager sees own confidential documents
**Traces to:** BR-01
As a **department manager**, I want to get answers from my own department's Confidential documents, so that I can make decisions with full information.

**Acceptance criteria**
- **AC-04.1:** Given a Confidential document owned by my department, when I ask about it, then I receive an answer with its source.
- **AC-04.2:** Given a Confidential document owned by another department, when I ask about it, then I receive a neutral refusal.

### US-05 — HR Manager accesses restricted HR documents
**Traces to:** BR-01
As an **HR Manager**, I want to query Restricted HR documents such as the Compensation Management Procedure, so that I can answer HR questions quickly.

**Acceptance criteria**
- **AC-05.1:** Given a question about salary grade bands, when I ask it, then I receive an answer sourced from the Compensation Management Procedure with clause and revision.
- **AC-05.2:** Given any role other than HR Manager, when the same question is asked, then no Restricted HR document is retrieved and a neutral refusal is returned.

### US-06 — Subcontractor sees only granted documents
**Traces to:** BR-01, BR-06
As a **subcontractor foreman**, I want to access maintenance procedures and the instructions granted to me, so that my crew can work safely on site.

**Acceptance criteria**
- **AC-06.1:** Given a maintenance procedure, when I ask about it, then I receive an answer with its source.
- **AC-06.2:** Given an instruction explicitly granted to my role, when I ask about it, then I receive an answer.
- **AC-06.3:** Given an Internal document that is not a maintenance procedure and not granted, when I ask about it, then I receive a neutral refusal.

### US-07 — Neutral refusal for unauthorized questions
**Traces to:** BR-06, BRL-06
As a **document control / system admin**, I want unauthorized users to receive a neutral refusal, so that even the existence of confidential documents is not revealed.

**Acceptance criteria**
- **AC-07.1:** Given an unauthorized question, when the system responds, then the response contains no document name, code or content.
- **AC-07.2:** Given an unauthorized question, when the system responds, then the response is identical to the fixed message for a question with no matching document.
- **AC-07.3:** Given an unauthorized question, when it is logged, then the log records which documents were filtered out by permissions.

---

## Epic 3 — Document Change Sync

### US-08 — Daily automatic sync
**Traces to:** BR-04, BRL-03, BRL-05
As a **document control / system admin**, I want the system to sync automatically once a day, so that the index stays current without anyone having to remember to run it.

**Acceptance criteria**
- **AC-08.1:** Given the configured daily time, when it is reached, then the sync pulls the master record from the source system and produces a change report listing new, changed, removed, quarantined and held documents with warnings.
- **AC-08.2:** Given a compliant change (version incremented, new file present, old revision archived), when the sync runs and the staged index validation passes, then the change is applied automatically.
- **AC-08.3:** Given a sync already running, when another trigger arrives, then the second run is rejected and logged.

### US-08b — Manual "End of Day" trigger
**Traces to:** BR-04
As a **document control / system admin**, I want to trigger the same sync manually with the "End of Day" button, so that an urgent revision reaches users without waiting for the scheduled run.

**Acceptance criteria**
- **AC-08b.1:** Given I press "End of Day", when the sync runs, then it follows exactly the same rules as the scheduled run.
- **AC-08b.2:** Given a manual run, when it is logged, then the log records the trigger type (manual / scheduled) and who triggered it.

### US-08c — Hold non-compliant changes
**Traces to:** BRL-04, BR-10
As a **document control / system admin**, I want non-compliant changes to be held instead of applied, so that document control errors never reach users and are fixed where they belong, in the source system.

**Acceptance criteria**
- **AC-08c.1:** Given a non-compliant change (skipped revision, quarantined file, missing file, or file location inconsistent with the master record), when the sync runs, then the document is listed as "held" with its reason and the change is not applied.
- **AC-08c.2:** Given a held document, when users ask about it, then answers use its previous active content.
- **AC-08c.3:** Given a held document that is not corrected in the source system, when the next sync runs, then it is listed as "held" again.
- **AC-08c.4:** Given a held document that is corrected in the source system (e.g. a new revision is published), when the next sync runs, then it is processed as a normal compliant change.
- **AC-08c.5:** Given a run with both compliant and non-compliant changes, when it completes, then compliant changes are applied and only non-compliant ones are held.

### US-09 — Re-process only what changed
**Traces to:** BR-05
As a **document control / system admin**, I want only new, changed or removed documents to be re-processed, so that sync is fast and unchanged documents are not touched.

**Acceptance criteria**
- **AC-09.1:** Given one revised document out of 15, when sync runs, then only that document is re-embedded and re-indexed.
- **AC-09.2:** Given a revised document, when the staged content is activated, then answers no longer use the old revision.
- **AC-09.3:** Given a document whose version was incremented but whose content is identical, when sync runs, then it is not re-embedded, only its revision metadata is updated, and the report shows a "version changed, content identical" warning.

### US-10 — Catch skipped revisions
**Traces to:** BRL-01
As a **document control / system admin**, I want to be warned when a document's content changed but its version did not, so that document control nonconformities are caught (ISO 9001 7.5.3).

**Acceptance criteria**
- **AC-10.1:** Given a document with a changed text hash and the same version, when sync runs, then it appears in the report with a "skipped revision" warning.
- **AC-10.2:** Given a "skipped revision" warning, when sync completes, then that document is not indexed and its previous content stays active.
- **AC-10.3:** Given a file saved again without any change to its text, when sync runs, then no change and no warning is reported.

### US-11 — Activate only validated content
**Traces to:** BRL-02, NFR-05
As a **document control / system admin**, I want new content to be activated only after automatic validation, so that a broken ingest never reaches users.

**Acceptance criteria**
- **AC-11.1:** Given staged content that fails any validation check (text extraction and clause detection, retrievability of the new revision, old revision still returned, or a role retrieving documents outside its permissions), when sync runs, then the staged content is discarded, the active index stays unchanged and the failed check is shown in the report.
- **AC-11.2:** Given staged content that passes all validation checks, when sync runs, then it is activated and old revisions are deactivated.
- **AC-11.3:** Given a sync in progress, when a user asks a question, then the answer uses only the active index and no staged content.

### US-16 — Dry-run the sync
**Traces to:** BR-09
As a **document control / system admin**, I want to run the sync in dry-run mode, so that I can see what would change before anything is applied.

**Acceptance criteria**
- **AC-16.1:** Given a dry-run, when it completes, then a full change report is produced.
- **AC-16.2:** Given a dry-run, when it completes, then the index and the index state are unchanged.

### US-17 — Require full rebuild when index settings change
**Traces to:** BRL-07
As a **document control / system admin**, I want the system to require a full rebuild when the embedding model or chunking settings change, so that old and new vectors are never mixed.

**Acceptance criteria**
- **AC-17.1:** Given a configured embedding model or chunking setting different from the one the index was built with, when sync is triggered, then the incremental sync does not run and the report states that a full rebuild is required.

---

## Epic 4 — Audit

### US-12 — Review query and sync logs
**Traces to:** NFR-02
As a **document control / system admin**, I want to see who asked what, which documents were used and which were filtered out, so that I can audit the system.

**Acceptance criteria**
- **AC-12.1:** Given any query, when I open the log screen, then I see the user, question, documents used with revisions, documents filtered by permissions and the answer type (answer / negative).
- **AC-12.2:** Given any sync run, when I open the log screen, then I see its trigger type, who or what triggered it, time, change report, held documents and validation result.

---

## Epic 5 — Source System Independence

### US-13 — Connect a different source system
**Traces to:** BR-07, NFR-04, SC-05
As a **document control / system admin**, I want to switch the source system through configuration, so that the same wrapper can serve a different document management system.

**Acceptance criteria**
- **AC-13.1:** Given the provider is changed in configuration (Mock DMS ↔ Folder), when the system starts and syncs, then ingest, permission filtering and Q&A work without any change to wrapper code.
- **AC-13.2:** Given either provider, when the provider contract tests run, then all of them pass.
- **AC-13.3:** Given the same document set in both sources, when the validation checks and test set run, then both providers meet the success criteria.

### US-14 — Apply permission changes from the source system
**Traces to:** BR-08
As a **department manager**, I want permission changes made in the source system to take effect in the assistant, so that access always matches the official permission matrix.

**Acceptance criteria**
- **AC-14.1:** Given a grant removed from a role in the source system, when the next sync completes, then that role receives a neutral refusal for the affected document.
- **AC-14.2:** Given a grant added to a role in the source system, when the next sync completes, then that role receives answers from the affected document.

### US-15 — Fail safely when the source system is unavailable
**Traces to:** Assumptions (Section 5)
As a **field / maintenance staff** member, I want the assistant to keep working when the source system is down, so that my work is not interrupted.

**Acceptance criteria**
- **AC-15.1:** Given the source system is unreachable, when a sync is triggered, then the sync stops, the active index stays unchanged and the failure is logged.
- **AC-15.2:** Given the source system is unreachable, when I ask a question, then I receive an answer from the active index.
- **AC-15.3:** Given my role cannot be retrieved, when I ask a question, then access is denied with the fixed message.

---

## Traceability: BRD → User Stories

| BRD item | User stories |
|---|---|
| BR-01 | US-01, US-04, US-05, US-06 |
| BR-02 | US-02 |
| BR-03 | US-03 |
| BR-04 | US-08, US-08b |
| BR-05 | US-09 |
| BR-06 | US-06, US-07 |
| BR-07 | US-13 |
| BR-08 | US-14 |
| BR-09 | US-16 |
| BR-10 | US-08c |
| BRL-01 | US-09, US-10 |
| BRL-02 | US-11 |
| BRL-03 | US-08 |
| BRL-04 | US-08c |
| BRL-05 | US-08 |
| BRL-06 | US-03, US-07 |
| BRL-07 | US-17 |
| NFR-02 | US-12 |
| NFR-04 | US-13 |
| NFR-05 | US-11 |
| Assumptions (Section 5) | US-15 |

## Revision History

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-09 | Initial draft from BRD v0.2 | Arda |
| 0.2 | 2026-12-10 | Sync stories split into scheduled (US-08), manual (US-08b) and approval (US-08c) per BRD v0.3 | Arda |
| 0.3 | 2026-12-10 | Aligned with BRD v0.4: approval replaced by holding non-compliant changes (US-08c); test score replaced by staged validation (US-11); metadata-only updates (AC-09.3); fixed message (BRL-06); new Epic 5 (US-13–15) for source independence, permission changes and safe failure; dry-run (US-16) and full rebuild (US-17) added | Arda |