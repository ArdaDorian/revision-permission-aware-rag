# Business Requirements Document (BRD) — Document-Controlled, Permission-Matrix Enterprise RAG (Phase 1)

| Field | Value |
|---|---|
| Document | docs/BRD.md |
| Version | 0.4 (Draft) |
| Date | 2026-12-10 |
| Author | Arda |
| Status | Draft |

> Note: All company, employee and document data in this project is fictional.

---

## 1. Purpose and Background
Build a testable, **source-system-independent** RAG wrapper that tracks changes in corporate documents, answers according to the user's permissions, and shows the source and revision in every answer. The wrapper reads documents, users and permissions from an external document management system (DMS) through a standard contract, so the same wrapper can be connected to different source systems without changing its core logic.

## 2. Problem Statement
Typical chatbots can answer from outdated revisions or from documents the user is not authorized to see, which undermines both trust and information security. They are also usually built tightly around one data source, so connecting them to a different document system means rebuilding them.

## 3. Stakeholders and User Roles

| Role | Description |
|---|---|
| Field / maintenance staff | Can access all Internal documents; cannot access Confidential or Restricted documents. |
| Department manager | Can access all Internal documents and the Confidential documents of their own department. |
| HR Manager | Can access all Internal documents and all Restricted HR documents (e.g. payroll). |
| Subcontractor foreman (external) | Can access maintenance procedures and only the specific instructions explicitly granted to this role; no access to any other document. |
| Document control / system admin | Triggers the "End of Day" sync and reviews the change report and logs; resolves held documents in the source system. Content access is the same as field staff. |

### 3.1 Classification Levels
- **Internal:** Accessible to all company employees.
- **Confidential:** Accessible only to the owning department's manager.
- **Restricted:** Accessible only to explicitly authorized roles (e.g. HR Manager for payroll).

Access is granted either by classification level or by explicit per-document grant (e.g. instructions shared with subcontractors). The permission matrix is owned by the source system, not by the wrapper.

## 4. Scope

### 4.1 In Scope
- **RAG wrapper:** ingest and incremental sync ("End of Day"), permission-filtered RAG Q&A, staged index validation, logging, API.
- **Provider layer:** a standard source-system contract (documents, document files, users, permissions) and two implementations:
  - **Mock DMS provider:** pulls from the Mock DMS over its REST API.
  - **Folder provider:** reads documents and metadata from a local folder with YAML files.
- **Mock DMS (source system simulation):** a separate service that owns the master data (documents, versions, statuses, classifications, HR data and permission matrix) and exposes it only through a REST API.
- **UI (single application):** chat with role simulation and sources; admin view with "End of Day", change report and logs; a separate "Source system" tab that talks directly to the Mock DMS (add document, upload revision, change status, edit permission matrix, demo action "change content without revision").
- **Synthetic dataset:** 10–15 documents (procedures, instructions, maintenance/failure records, payroll list, supplier information), 2–3 of them with revisions.
- **Test assets:** automatic staged-index validation checks and a 20–30 question answer-quality test set.

### 4.2 Out of Scope (Phase 2 or later)
- Adapters for real source systems (e.g. SharePoint, commercial DMS products)
- EPC JSON extraction from documents and the process explanation endpoint
- Text-to-SQL over structured data (e.g. HR database queries)
- Fine-tuning
- Clause-level incremental re-embedding (Phase 1 works at document level)
- An approval step or manual override inside the wrapper (document approval belongs to the source system; can be added later as an optional extension)
- Mock DMS features beyond demo needs: authentication, approval workflow, file preview

## 5. Assumptions and Constraints
- The system runs on a single machine (RTX 4060 8 GB, 16 GB RAM) with local Ollama.
- The source system's master record is the authority on which version and status of a document is valid. The wrapper never changes master data.
- The wrapper **pulls** data from the source system; the source system does not push data to the wrapper and does not need to know the wrapper exists.
- If the source system cannot be reached, the sync stops safely and the active index stays unchanged. If a user's role cannot be retrieved, access is denied.
- Content changes are detected by a hash of the extracted and normalized text, not of the file bytes, so saving a file without changing its content does not count as a change.

## 6. Business Requirements (Functional)
- **BR-01:** When a user asks a question, the system answers only from current revisions of documents the user is authorized to access.
- **BR-02:** Every answer shows the document code, clause number and revision.
- **BR-03:** If no supporting source is found, the system does not guess and replies with the fixed "no information" message.
- **BR-04:** The system runs a sync automatically once a day at a configured time. The sync pulls the master record from the source system, compares it with the indexed state and produces a change report (new / changed / removed / quarantined / warnings). An administrator can also trigger the same sync manually with the "End of Day" button; both triggers use the same sync logic.
- **BR-05:** Only documents that are new, changed or removed according to the master record are re-processed; unchanged documents are not re-indexed. A document whose version changed but whose content did not is updated in metadata only, without re-embedding.
- **BR-06:** When a user asks about a document they are not authorized to access, the system returns a neutral refusal that does not reveal the document's existence or content.
- **BR-07:** The wrapper accesses source systems only through the provider contract. Connecting a new source system requires only a new provider; ingest, permission and Q&A logic stay unchanged.
- **BR-08:** Changes to the permission matrix in the source system are detected during the sync and applied to the indexed content.
- **BR-09:** The administrator can run the sync in dry-run mode, which produces the change report without applying any change.
- **BR-10:** Documents that cannot be applied are held and listed in the change report with the reason, in every sync until they are resolved in the source system.

## 7. Non-Functional Requirements
- **NFR-01 Performance:** A question is answered within 15 seconds (target value, to be validated by benchmark).
- **NFR-02 Traceability:** Every query and every sync run is logged: user, question, documents used, documents removed by the permission filter, answer type (answer / negative), trigger type (manual / scheduled), change report and validation result.
- **NFR-03 Privacy:** All processing, including the LLM and embeddings, runs locally; no document content leaves the machine.
- **NFR-04 Source independence:** The provider in use is selected in configuration; switching provider requires no code change in the wrapper.
- **NFR-05 Availability during sync:** Users keep querying the active index while a sync is running; changes become visible only after activation.

## 8. Business Rules
- **BRL-01 Content / version matrix:**

  | Content | Version | Result |
  |---|---|---|
  | Unchanged | Unchanged | No action |
  | Changed | Incremented | Normal update, re-indexed |
  | Changed | Unchanged | "Skipped revision" warning; held and not indexed; previous content stays active (ISO 9001 7.5.3) |
  | Unchanged | Incremented | "Version changed, content identical" warning (possible wrong file); metadata updated only |

- **BRL-02:** New and changed content is first prepared as staged content that users cannot see. It is activated only if the staged index validation passes: text is extracted and clauses are detected; each new revision is retrievable by its code or title; old revisions are no longer returned; no role can retrieve documents outside its permissions. If validation fails, the staged content is discarded and the active index stays unchanged.
- **BRL-03:** A change that followed the document control process is applied automatically, without approval. A change is considered compliant when the version is incremented in the master record, the new file is present, the old revision is moved to the archive, and the staged index validation passes.
- **BRL-04:** A non-compliant change (skipped revision, quarantined file, missing file, or file location inconsistent with the master record) is not applied; the document is held, its previous content stays active and it is reported as a warning. It is resolved only by correcting it in the source system; the wrapper has no manual override in Phase 1.
- **BRL-05:** Only one sync can run at a time; a trigger received while a sync is running is rejected and logged.
- **BRL-06:** All negative outcomes (no accessible document, no relevant document, unauthorized) return the same configurable fixed message.
- **BRL-07:** If the embedding model or the chunking settings change, the system requires a full rebuild of the index instead of an incremental sync.

## 9. Risks and Failure Consequences

| Risk | Consequence | Mitigation |
|---|---|---|
| Unauthorized answer | Confidential information (e.g. salaries) leaks, including to external subcontractors. | Filter applied at retrieval; unauthorized chunks never reach the model; leakage checks in staged validation. |
| Answer from an old revision | Staff follow a withdrawn procedure, creating safety/quality risk. | Incremental sync, deactivation of old revisions, "old revision not returned" validation. |
| Hallucination | An unsourced, wrong instruction is given. | Grounding threshold and fixed "no information" answer. |
| Uncontrolled document change | Content changed without a new revision enters the system unnoticed. | Text-hash check and "skipped revision" rule (BRL-01). |
| Wrong file uploaded with a new revision | The real changes never reach the system. | "Version changed, content identical" warning (BRL-01). |
| Permission matrix changes in the source system | Indexed content carries outdated permissions. | Permission matrix comparison in every sync (BR-08). |
| Source system unreachable | Sync cannot complete. | Sync stops safely; active index unchanged; event logged. |

## 10. Success Criteria (Measurable)
- **SC-01:** 0% leakage in unauthorized-access negative tests.
- **SC-02:** 0% answers from old revisions in post-revision tests.
- **SC-03:** Correct source cited in at least 90% of answers (on the 20–30 question test set).
- **SC-04:** 100% of skipped-revision cases in the demo dataset are detected and held, and 100% of identical-content cases are reported as warnings.
- **SC-05:** The same validation checks and test set pass with both providers (Mock DMS and Folder) without any change to wrapper code.

## 11. Dependencies
Ollama (qwen3.5:9b, bge-m3), Chroma, SQLite, FastAPI, React, the Mock DMS service and the synthetic dataset.

## 12. Open Questions
- Should the answer-quality test set block publishing, or only be used for monitoring? (Proposal: only the content-independent validation checks block publishing; the answer-quality set is run for monitoring.)

## 13. Glossary
- **Master record:** The record in the source system that holds the intended version and status of a document.
- **Per-document grant:** An explicit permission giving a role access to a single document regardless of its classification.
- **Wrapper:** The RAG system of this project: sync, permission filter, Q&A, validation and logging.
- **Provider:** The wrapper component that reads a specific source system and returns its data in the standard contract format.
- **Mock DMS:** A simulated document management system used as the source system in Phase 1.
- **Staged content:** Newly prepared index content that is not yet visible to users.
- **Staged index validation:** Automatic, content-independent checks that must pass before staged content is activated.

## 14. Revision History

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-09 | Initial draft | Arda |
| 0.2 | 2026-12-09 | Roles revised (HR Specialist removed, Subcontractor foreman added), classification levels defined, BR-04/05 clarified, BR-06 and BRL-03 added, assumptions restored | Arda |
| 0.3 | 2026-12-10 | BR-04: daily scheduled sync + manual "End of Day" trigger; BRL-03 rewritten (compliant changes auto-applied), BRL-04 (non-compliant changes need approval) and BRL-05 (single sync lock) added | Arda |
| 0.4 | 2026-12-10 | Source-system-independent wrapper as main goal; provider layer, two providers, Mock DMS and source system UI tab added to scope; |