# Secure Local Document-QA System

## System Design Document

### 1. Introduction, Purpose, and Scope

This document defines the implementable design for an offline document-question-answering application installed on one air-gapped laptop. The MVP serves one authorized local user, processes a permanent approved PDF library, and returns grounded answers with expandable page citations. It includes no cloud services, standalone browser interface, externally reachable service, autonomous agents, application authentication, role-based access control, dynamic model routing, or integration with live sensitive systems.

The same user performs two activities in the desktop application: managing the document library and asking questions. These are interface areas, not security roles.

#### 1.1 Design Basis and Traceability

This SDD follows Atlassian’s software design document guidance and the linked engineering guides. Each important MVP behavior is assigned to an owning module and verified through that module’s public interface. Architecture changes must update this SDD or a linked architecture decision record before implementation.

### 2. Principles, Assumptions, and Constraints

- **Offline by construction:** Every dependency, model, asset, and workflow remains local after installation.
- **Evidence first:** Retrieval precedes generation, and document-supported claims require valid citations.
- **Workflow-centered design:** A small set of deep modules hides orchestration and third-party libraries.
- **Replaceable external seams:** Storage, model runtime, and operating-system behavior are accessed through stable interfaces.
- **Deterministic operations:** Collection publication, citation validation, and release verification produce repeatable results.
- **Resource discipline:** One question is processed at a time on the 8 GB reference laptop.
- **Cross-platform behavior:** Windows x86-64, macOS on Apple silicon, and Ubuntu Linux x86-64 receive separate tested packages.

Functional compatibility is required on all three supported platforms. The response-time and memory targets are measured only on the designated reference laptop.

#### 2.1 Assumptions and Dependencies

- The approved corpus contains digitally extractable PDFs and enters through controlled removable media.
- The operating system is configured for full-disk encryption, and the user locks or powers off the laptop when unattended.
- The target platform bundle uses the React/TypeScript frontend and Python host, Tauri, Python/PyInstaller, PyMuPDF, Sentence Transformers, llama.cpp, SQLite, and the selected document store. The pinned Open WebUI Svelte original remains in Git history for parity comparison and rollback; [ADR 0004](decisions/0004-react-frontend-parity.md) records the accepted migration and its qualification limits.
- The final embedding and answering models may be distributed in the signed release and support the target platforms.

### 3. System Context

A connected staging machine builds and signs platform-specific release bundles. Controlled removable media carries a bundle and approved PDFs to the air-gapped laptop. The installed desktop application performs document publication, retrieval, model inference, citation display, and conversation storage locally. It exposes no externally reachable service.

The operating system provides full-disk encryption through BitLocker, FileVault, or LUKS. SQLite is not independently encrypted in the MVP, and no separate application password is required.

### 4. System Architecture and Interfaces

The target architecture pairs the React/TypeScript interface (reading-room design system, [ADR 0010](decisions/0010-reading-room-visual-redesign.md)) with a Python host inside a custom Tauri desktop shell. [ADR 0004](decisions/0004-react-frontend-parity.md) supersedes the frontend framework decision; backend interfaces and storage are unchanged. In the packaged target, Tauri starts and stops the Python host and llama.cpp runtime. The implemented developer host currently uses Python ThreadingHTTPServer; production FastAPI hosting remains a target; the merged Windows development preview implements Tauri/Python process lifecycle and packaging under ADRs 0007–0008. The host and model runtime bind only to 127.0.0.1; the UI uses the host through local loopback HTTP. This local transport is not a standalone browser workflow and is not externally reachable. Five dedicated Python workflow modules own product behavior behind the interfaces in this SDD. PyMuPDF, Chroma, llama.cpp, SQLite, Tauri, and operating-system details remain inside implementations or adapters.

*Figure 1. Workflow-centered architecture and external seams.*

#### 4.1 Collection Library

**Interface:** Review selected PDFs (uploaded from the browser as base64, staged to a temp directory) and return accepted files, every rejection reason, and warnings; publish only after explicit confirmation when any file is rejected; add accepted PDFs to the existing library; list individual PDFs with persistent retrieval on/off state; delete a PDF only with explicit confirmation; re-verify a published version's stored counts and checksums against its manifest; and retain snapshot identifiers internally for citation provenance. The host exposes the browser-upload wire (`library.review` → `library.publish {review_id, confirmed}`, `library.versions`, `library.cancel`, `library.status`, `library.rollback`, `library.integrity`) over E2's real ingestion pipeline (see [ADR 0004](decisions/0004-e3-document-store-on-e2-ingestion.md) as superseded for the wire).

The module hides PDF validation, extraction, chunking (E2's real ingestion pipeline), embedding, indexing, manifest creation, integrity checks, atomic activation, rollback, and cleanup. Publication also caches each published document's source PDF under `sources/<version_id>/<document_id>.pdf` so citations can be opened in the source later ([ADR 0006](decisions/0006-cache-source-pdfs-for-citation-viewing.md)); cached sources follow the same active+previous retention as versions. A failed or unconfirmed build leaves the active version untouched. The local host exposes versioned `library.review`, `library.publish`, `library.status`, `library.rollback`, and `library.integrity` operations; publication acquires a single-job lock and reports `busy` if another is running. Review state is local and temporary; rejected files remain visible until the user confirms the accepted remainder or starts another review. Progress events and cancellation (below) are not implemented yet; publication completes in one request.

**Invariants:**

- A failed or cancelled publication never changes the active collection.
- The UI manages individual PDFs. Internal active and previous snapshots are normally retained; confirmed deletion prunes previous snapshots so removed PDFs cannot be restored through rollback.
- Rejected files are never silently omitted; the user reviews them before publishing the valid remainder.

#### 4.2 Question Answering

**Interface:** Accept a question, a retrieval source, and optional conversation memory, and return a structured answer containing either document-supported claims or general-knowledge text, citations, warnings, evidence mode, model version, collection version, and timing.

The module hides retrieval, relevance filtering, visual-evidence selection, page rendering, prompt construction, inference, citation validation, and — for a multi-turn thread — follow-up query rewriting and running-summary maintenance (see [ADR 0005](decisions/0005-per-conversation-context-management.md)).

**Invariants:**

- Every claim labeled as document-supported cites retrieved evidence.
- A supported document answer takes precedence over general knowledge. New responses never contain both document claims and general-knowledge text. General knowledge is an optional fallback when no validated document answer exists; it is visibly labeled and never receives document citations.
- No more than two page images are supplied for automatic visual analysis.
- Conversation memory (running summary and recent turns) is supplied to the model as delimited context only; it is never a citable passage, and citation validation is unchanged. The running summary uses bounded deterministic excerpts of validated exchanges; only follow-up retrieval rewriting can add a memory-related model call ([ADR 0011](decisions/0011-text-answer-latency.md)). Memory is bounded to a token budget and adds at most one small generation per turn; citation correction and general fallback have independent limits (§12).

#### 4.3 Conversation History

**Interface:** Persist conversations as threads — an ordered list of user and assistant turns plus a running `summary` — and save, list, load, rename, delete, clear, and disable persistence. The module hides the SQLite schema and migrations (including the upgrade from the earlier one-answer-per-row schema). The local host exposes versioned `history.save`, `history.list`, `history.open`, `history.delete`, `history.clear`, `history.enabled`, and `history.set_enabled` operations; `history.open` returns the thread's ordered `messages` and `summary` (and, for the legacy contract, the latest `answer`). Turn-level writes (`append_turn`, `recent_turns`, `get_summary`/`set_summary`) back the answering module's conversation memory ([ADR 0005](decisions/0005-per-conversation-context-management.md)). An assistant turn stores its model ID and collection version alongside the answer payload. A save error is reported separately and does not remove the answer already shown in Chat.

**Invariants:**

- Disabling persistence prevents new turns and conversations from being written.
- Each assistant turn records the collection version and model version that produced it.
- A conversation is one thread addressed by a stable `conversation_id`; turns append to it rather than creating a new record per message.

#### 4.4 Local Settings

**Interface:** Read and update the default general-knowledge preference, control history persistence through the Conversation History interface, and read live readiness from the host health operation. The general-knowledge preference is stored in local SQLite and defaults to enabled. Readiness is derived from the current model and active collection; it is not a persisted user preference. Settings do not add remote models, web search, plugins, downloads, or autonomous tools.

The host exposes `settings.get` and `settings.update`. The frontend uses the History interface to change persistence so there is one owner for that preference. SQLite files rely on operating-system full-disk encryption as specified in §3; the application does not claim database-level encryption.

#### 4.5 Release Verification

**Interface:** Verify a release bundle and return verified release metadata or a rejection. The module hides checksum calculation, signature validation, platform matching, and verification logging.

**Invariant:** An unsigned, modified, corrupt, or wrong-platform bundle cannot be installed.

#### 4.6 External Seams and Adapters

- **Document-store seam:** Chroma is the selected production document-store adapter for the single-worker MVP; workflow tests use a deterministic fake adapter. Revisit this choice through an SDD update or ADR if it fails qualification.
- **Model-runtime seam:** llama.cpp is the production adapter; tests use a deterministic fake that returns controlled outputs.
- **Platform-operations seam:** Tauri commands and Windows, macOS, and Linux adapters provide approved paths, atomic file operations, free-space checks, sidecar lifecycle management, and installation integration.
- PDF processing remains inside the Collection Library and Question Answering implementations unless a second genuine implementation requires a new seam.
- LangChain Core may be used internally when it reduces orchestration code, but LangChain objects must not appear in workflow interfaces or persistent records.

#### 4.7 Frontend-to-Host HTTP Contract

The React frontend sends versioned local HTTP requests to the Python host, with a request ID, operation name, and validated payload. Each request returns one result or error associated with that request ID. `answering.ask` carries an optional `conversation_id`; when present, the host threads the turn into that conversation's memory ([ADR 0005](decisions/0005-per-conversation-context-management.md)). The host also serves `history.*` and `settings.*` operations, and a read-only `GET /v1/source?document_id=…&version=…` route that streams a cached source PDF for citation viewing ([ADR 0006](decisions/0006-cache-source-pdfs-for-citation-viewing.md)) — the only non-envelope route besides `GET /health`, behind the same loopback/origin guard. Publication completes within its request and returns the resulting version and integrity report; progress events and cancellation are a planned addition, not yet implemented. Schemas reject unknown operations or fields. The Python host and llama.cpp listener bind only to 127.0.0.1, and the developer launcher manages their lifecycle (the Windows Tauri development preview also manages this lifecycle). No listener binds to a non-loopback address, and the application does not support a standalone browser workflow.

#### 4.8 Frontend Composition and QA Harness

The canonical frontend is React/TypeScript/Vite. [ADR 0004](decisions/0004-react-frontend-parity.md) records the framework decision, safety exceptions and accepted migration evidence. Its Open WebUI v0.11.4 presentation-parity clause is superseded by [ADR 0010](decisions/0010-reading-room-visual-redesign.md): the reading-room design system replaces that presentation, and every host contract stays the same. [React contracts](../development/react-migration/react-contracts.md) defines pinned dependency compatibility, exported types/hooks, provider lifecycle and exclusive component ownership. The original Svelte source remains available through Git history for comparison/rollback, and accepted screenshots remain separate evidence; framework replacement does not add PRD scope.

Thin routes compose feature-owned views under `frontend/src/lib/features/<feature>/react/`. Shared composition, routes and providers live in `frontend/src/react/`. `/` and `/qa` mount new Chat views with saved mode by default; `/library`, `/history` and `/settings` mount their workflows. `/c/:id` explicitly redirects to `/`, since local History stores individual answers rather than native Open WebUI branch graphs. Browser navigation/reload and New Chat start a fresh in-memory message graph; saved threads resume through `/conversation/:id`. No upstream session, chat-list, websocket or authentication bootstrap is used.

Shared presentation lives in two features. `personality/` holds the light/dark tokens and presentation copy. `design-system/react/` is the shared UI kit: primitives (`Button`, `IconButton`, `Switch`, `Segmented`, `Tooltip`, `PendingDots`), overlays (`Popover`, `Dialog`, `ConfirmDialog`, `Menu`), toasts and icons. Its classes use a `ui-` prefix, and features import it rather than copying prototype components. `desktop-shell/react/` owns the sidebar, top bar, drawer, shortcuts and theme sync. `document-viewer/react/` owns the document viewer slot. Providers add `useHealth()`, which reads only `/health`, and `useDocumentViewer()`, which opens one viewer at a time and restores focus on close. The matching `AppRuntime` fields are `health` and `documentViewer`. The review-only prototype under `frontend/prototypes/ui-revamp/` is reference material; production code never imports from it.

The existing AnsweringClient validates loopback destinations, request/response envelopes and the backend-owned answer schema. Workflow modules remain authoritative for evidence selection, answer status, citation validation, publication and persistence. Chat formatting selects one labeled document or general answer and preserves limitations and safety warnings. Full returned metadata is retained independently of editable presentation text. Sources preserve the observed quote/page-range UI; the absent page-render operation is an existing gap against §7.3, not permission to invent an API during migration. History uses its distinct plain claims and source-details presentation.

An application-lifetime answering coordinator permits one dispatched request, including across route/provider remounts. It sends the latest question, committed general-knowledge preference and, for saved chats, a stable conversation ID. The host persists threaded turns; only non-temporary requests without a conversation ID use the one-off best-effort history save. A save failure does not hide the answer. Chat owns its temporary graph, branch navigation, presentation edits, composer and ordinary queue. Navigation/New Chat discards unsent questions and prevents late results from entering the new session while the dispatched request still completes/saves. Cosmetic Stop and overlapping Send now are omitted: the host returns one result and has no answer cancellation operation.

Shared preferences publish host-confirmed writes to Header, Settings and History. Serialized writes and invalidated stale reads prevent contradictory displays; failed writes retain the confirmed value. Library's application-lifetime coordinator retains review needed for an active publication, its request ID, progress, status polling and cancellation across navigation. Cancellation acknowledgement is not completion, and fetch failure/abort is not cancellation. Hard reload still loses frontend in-memory job identity; backend remains workflow authority. No durable browser storage or recovery endpoint is introduced.

Rich rendering preserves safe observed Markdown, code editing/copy/save, math, Mermaid, inline-data Vega/Vega-Lite, tables/export, writing/alerts/details and inert HTML/SVG previews. All content is untrusted: no model code execution, external anchor destinations, remote media or arbitrary loopback resource loads. Charts use the local Vega AST interpreter and a rejecting resource loader; Mermaid has fixed application-owned strict configuration; HTML preview documents are sanitized, sandboxed without script/form/navigation tokens and restricted by their own CSP. SVG previews retain sanitized inline SVG/panzoom with scripts, events, foreignObject and external/resource URLs removed. Generic blocked iframe content retains its observed placeholder geometry without a fetch. These rules apply to generated/downloaded SVG and every preview path. Python Run is omitted. The redesign restyles these renderers only; it never weakens these rules.

React is now served by the canonical `npm run dev:qa` command at `127.0.0.1:5173`; static assets are built with `npm run build` and served for review with `npm run preview`, which binds to loopback. The deterministic QA host normally uses `127.0.0.1:8765`; migration fixtures use an isolated disposable host on 8766 or request interception, leaving user state untouched. Test injection is at public client/runtime seams, not a production URL validation bypass. The browser is developer QA only; the product remains Tauri. No runtime assets or model weights are downloaded.

To exercise the production answering adapter, start the staged `docqa-runtime` separately with its offline `runtime.toml`, then run the host with `--runtime http://127.0.0.1:8080`; automatic embedding selection then loads the staged local Sentence Transformers model and uses a separate local-embedding store. Pass `--embedding-model` or `--store` to select non-default local paths. Real mode never seeds the fake golden collection, and health remains degraded until a collection built with the selected embedding model is published. A model mismatch is reported before a question is accepted, with a republish hint. Model files and a published collection are staged locally; developer startup does not download either. The runtime's configured model, offline flag, loopback binding, and one-slot setting remain owned by `answering/llama_cpp/runtime.toml`; the selected Qwen3-4B Q4_K_M candidate is not considered qualified until it passes the real-weight quality and reference-machine evaluation in §13. `answering/llama_cpp/release-manifest.json` records the frozen model's SHA-256, the llama.cpp build, and the runtime settings that affect output or exposure; `docqa-runtime verify` checks a machine against it and the gateway's `/health.release` reports whether the frozen model is loaded. The desktop package stages the manifest in `payload/runtime/`; the release build refuses to package when the manifest, `runtime.toml` and `app/release/assets.lock.json` disagree on the model, its SHA-256, the llama.cpp version or a frozen setting, and records the frozen release in `provenance.json`. When the runtime cannot start, `up --ready-file` writes the error code and user-facing hint; the desktop shell passes `--ready-file <app data>/runtime/runtime-ready.json` (removing any earlier file first) and, if the runtime exits before it is healthy, shows that message, hint and code instead of a generic error. The gateway (API `2026-09-v1`, additive changes only; `answering/llama_cpp/docs/api.md`) accepts an `X-Request-ID` per completion and `POST /v1/requests/{id}/cancel`, cancels on caller disconnect and on shutdown, and reports `requests.in_flight`, so answer cancellation by request ID (§4.6) can free the single model slot. Model selection and runtime benchmarks use a copy of the Question Answering prompt, kept identical by a parity test.

The original Open WebUI license/branding conditions remain recorded in frontend `LICENSE*` notices and [UPSTREAM.md](../../app/document-qa/frontend/UPSTREAM.md). Preserve applicable provenance for translated components/assets. A visible "Built on Open WebUI" credit with the Open WebUI logo from `static/` appears in the sidebar footer and on Settings/About. License, notice and branding files and assets are never modified or removed ([ADR 0010](decisions/0010-reading-room-visual-redesign.md)). The Svelte graph was removed from the active workspace at cutover; completed migration checks and their limits are recorded in the [acceptance report](../development/react-migration/acceptance.md). Packaged desktop, physically disconnected operation and reference-machine qualification remain product acceptance work. Windows Tauri development-preview packaging is implemented under ADRs 0007–0008; production release qualification remains pending.

### 5. Data Design

A collection is a searchable snapshot of approved PDFs' derived data. Each version contains the manifest, extraction metadata, chunks, embeddings, document index, and import report. The source PDFs themselves live in the user's document folder (the host's `--corpus`), referenced by file name and checksum; they are not copied into the version (see [ADR 0004](decisions/0004-e3-document-store-on-e2-ingestion.md)).

#### 5.1 Persistent Records

- **Collection version:** Version ID, status, creation time, document manifest, embedding-model version, chunking configuration, and integrity checksum.
- **Document:** Stable ID derived from file checksum, display title, original filename, page count, and import warnings.
- **Chunk:** Stable ID, document ID, page number, chunk order, extracted text, text coordinates when reliable, and embedding.
- **Conversation:** Conversation ID, title, creation and update times, collection version, persistence setting, and a running memory summary of earlier turns.
- **Message:** An ordered turn within a conversation — role (user or assistant), text content, timestamp, and, for assistant turns, the full answer payload (model version, latency, evidence mode, citations, and warnings).
- **Citation:** Document ID, page number, supporting chunk IDs, and text or visual evidence classification.  Note that citation payload carries page range plus per-page spans. Allow page ranges and add hyperlink to first page of page range
- **Operational event:** Event type, timestamp, duration, version identifiers, evidence IDs, and sanitized error details.

Stable identifiers make benchmark results and citations reproducible. Historical conversations retain their original collection version even after a new collection is published.

### 6. Collection Publication Workflow

*Figure 2. Staged and atomic collection publication.*

#### 6.1 Validate and Review

The user selects PDFs in the Library screen. The application copies them to staging, computes checksums, and validates type, readability, extractable text, page count, and basic size limits. Password-protected, corrupt, scanned-only, oversized, and non-PDF files are rejected for the MVP.

The review screen lists accepted files, rejected files, warnings, page counts, and rejection reasons. If any file is rejected, explicit user confirmation is required before publishing the valid remainder.

#### 6.2 Build and Verify

For accepted files, the application extracts page text and text coordinates, creates stable chunks, generates embeddings, and builds the candidate document store. It writes a manifest and import report, verifies counts and checksums, and runs a search smoke test before activation.

The active collection remains available throughout this work. Only one publication job may run at a time. The interface shows the current phase, completed files, processed pages, warnings, and elapsed time.

#### 6.3 Apply Document Changes

Successful publication adds reviewed PDFs to the existing library and atomically activates a verified combined snapshot. Unchanged vectors and cached sources are copied; incoming PDFs are embedded. Matching document IDs replace the same PDF. On/off state is atomically stored separately from immutable manifests and filters retrieval before top-k. Delete requires explicit confirmation and activates a verified snapshot without the PDF, then prunes previous snapshots, cached sources, and obsolete reports. Deleting the final PDF leaves an empty library. Failed builds leave the current library unchanged. Snapshot IDs remain internal; the UI has no rollback control. See [document management and retrieval selection](retrieval-selection-design.md).

Publication supports cancel and restart. Pause and resume are outside the MVP. The application warns before shutdown while publication is active.

### 7. Question Answering and Visual Analysis

*Figure 3. Retrieval, automatic visual evidence, generation, and citation validation.*

#### 7.1 Retrieval

Each question is searched against enabled documents in the active collection, using a fixed selection captured at question start. An empty enabled set skips embedding and vector search and returns no evidence. The retriever returns ranked text chunks and their document, page, and coordinate metadata. A configurable minimum relevance threshold excludes weak evidence. The benchmark dataset is used to tune the threshold, which is frozen for the final release.

If no chunk meets the threshold, the application states that the collection lacks sufficient evidence and produces no document-supported section. General model knowledge may still be shown.

#### 7.2 Automatic Visual Evidence

A deterministic visual-evidence selector examines the question and retrieved page metadata. When visual interpretation is indicated, the application renders and supplies at most two relevant PDF pages to the same multimodal answering model. Ordinary text questions do not render or attach page images.

Visual retrieval depends on surrounding extractable text because the MVP has no separate visual index. If the relevant page cannot be found through text retrieval, the answer discloses that limitation.

#### 7.3 Answer Structure and Citations

General model knowledge is enabled by default and may be disabled by the user. Every response presents one natural answer with one basis label:

- **Based on your documents:** Assistant-written synthesis supported by the active collection, with citations for document claims. Partial coverage is explained naturally in this answer; no supplemental general-knowledge answer is appended.
- **General knowledge · no supporting documents:** Used only when no validated document claims exist and general knowledge is enabled. This answer has no document citations.
- With general knowledge disabled and insufficient evidence, explain the missing evidence plainly, labeled **No supporting documents**.

The grounded generation requests document synthesis only. If it yields no validated claims and general knowledge is enabled, the workflow uses a general-only fallback. Citation-validation, truncation and other safety warnings remain visible. Existing saved payloads may contain both fields: presentation prefers document claims without rewriting the original record. Limits remain visible in the answer without mandatory competing section headings.

The grounded prompt asks for direct, concise facts and only relevant limitations. Missing requested facts belong only in limitations, without document citations or a document-backed absence claim. Prompt version `e3-rag-2026-11-17.1` retains the same retrieval budget, output ceiling and citation-validation workflow ([ADR 0011](decisions/0011-text-answer-latency.md)).

Every citation identifies the document and page and opens an anchored, non-modal quote pop-up showing the exact citation text as plain untrusted text. Escape, the close button and outside interaction dismiss it; keyboard dismissal returns focus to its trigger. PDF loading is deferred until Show document page opens the shared document viewer: a side panel at 1180px and wider, a full-screen dialog below that. When reliable text coordinates are available, the supporting passage is highlighted. Source pages are rendered client-side by the bundled pdf.js from the cached source PDF (fetched over the loopback `GET /v1/source` route), rather than rasterized to page images on the server ([ADR 0006](decisions/0006-cache-source-pdfs-for-citation-viewing.md)); the cited sentence is boxed from the stored `highlight_rects` when `coordinates_reliable`, else by matching the quote in the rendered text layer.

After generation, the application verifies that document citations refer to evidence actually supplied to the model. Invalid or missing citations trigger one corrective generation attempt. If validation still fails, unsupported document claims are withheld and the interface explains the failure; correctly labeled general knowledge may remain.

#### 7.4 User Interface Design

The desktop shell uses the reading-room design ([ADR 0010](decisions/0010-reading-room-visual-redesign.md)). A sidebar groups saved threads by date and links to New Chat, Search chats (⌘/Ctrl+K), Library and Settings. Below 860px it becomes a drawer. The top bar shows the open thread title, a Temporary badge and a readiness pill. The pill's popover shows document and model readiness from `/health`, and holds the general-knowledge switch and a Check again action. Chat uses a centered reading column. The answering adapter presents one answer with exactly one basis label ("Based on your documents", "General knowledge · no supporting documents" or "No supporting documents"), inline citations, natural limitations, and necessary safety warnings shown once. While an answer is pending, Chat shows one "Working on your answer…" status, because the host returns one result without progress events.

A citation opens an anchored, non-modal pop-up with the exact quote as plain text, the document title and the page range. The PDF loads only when the user chooses Show document page. It then opens in the document viewer: a side panel at 1180px and wider, otherwise a full-screen dialog. The viewer uses hardened pdf.js and highlights the cited passage. Library, persistent History, and Settings workflows remain owned by their feature modules. Library visually separates files under review from documents already in use. Search chats filters History results client-side. Settings presents the general-knowledge and history preferences with clear Saving/Saved/error states, readiness, a System/Light/Dark theme choice, and the Open WebUI credit.

The interface uses a calm, evidence-led visual voice. It has warm paper surfaces, ink text, and three colors that each mean one thing: evergreen for document-backed answers, primary actions and citations; indigo for general knowledge; saffron for the original source quote rule and PDF highlight. Original source quotes and headings use the system serif; interface text uses bundled Inter. Document-backed claims, general model knowledge, uncertainty, warnings, and errors have distinct semantic labels and visual treatments, and color never carries meaning alone. Light and dark tokens follow `prefers-color-scheme` unless the user picks a theme. Tokens and presentation copy live in the frontend `personality` feature, and shared components live in `design-system`. See [ADR 0003](decisions/0003-research-workspace-personality.md) for the voice's origin and [ADR 0004](decisions/0004-react-frontend-parity.md) for the framework replacement.

- Show one primary action per workflow step and use plain-language labels rather than implementation terms.
- During publication, show the progress, status and cancel action the Library coordinator supports. Phase, file/page counts and elapsed time require host progress events (§4.7) and are not invented in the frontend.
- Keep the current answer visible if saving fails, and pair each error with an actionable next step.
- Support keyboard navigation, visible focus, semantic labels, WCAG AA contrast in both themes, and screen-reader announcements for progress and errors. Escape dismisses overlays and focus returns to the trigger. Modal dialogs trap focus, make the rest of the page inert and never stack. Nonessential motion stops under `prefers-reduced-motion`.
- Disable or queue a second question while generation is active; the MVP processes one question at a time.

### 8. Conversation Storage and Privacy

Conversation history persists across restarts in SQLite by default. Users may delete one conversation, clear all history, or disable persistence. Persistent data remains on operating-system-encrypted storage; application-level database encryption and password recovery are outside the MVP.

Conversation records contain questions, answers, citations, collection versions, model versions, evidence modes, warnings, and timings. Diagnostic logs do not duplicate complete questions, answers, or document text.

### 9. Error Handling and Recovery

- **Import errors:** Identify the file and reason, allow reviewed publication of valid files, and preserve the active collection.
- **Insufficient disk space:** Stop before building or activating a candidate and report the required and available space.
- **Model-load failure:** Keep the library available, disable answering, and display a recoverable error.
- **Retrieval failure:** Return no document-supported answer and record a sanitized diagnostic event.
- **Citation failure:** Retry once, then withhold unsupported document claims.
- **History failure:** Keep the current answer visible, warn that it was not saved, and avoid silently discarding it.
- **Unexpected shutdown:** Recover the last active collection and remove or quarantine incomplete staging data on next startup.
- **Release failure:** Reject invalid signatures, checksums, platform identifiers, or incomplete bundles without an override.

Errors shown to users use plain language and include an actionable next step. Operational logs retain stable error codes for diagnosis.

### 10. Security and Offline Operation

- No runtime network dependency, telemetry, automatic download, or externally reachable listener.
- All release dependencies, models, and assets are included in the signed platform-specific bundle; the application performs no runtime installation or download.
- The retained Python host and llama.cpp runtime bind to `127.0.0.1` only. They are reachable to local processes within the operating-system trust model, but are not exposed on a network interface.
- Release manifests list file checksums and are digitally signed on the connected staging machine.
- The installed verification key validates the signature before installation; the private signing key never enters the air-gapped laptop.
- Source PDFs and retrieved content are treated as untrusted data, delimited from model instructions, and cannot grant tools or system access. Cached source PDFs served over `GET /v1/source` are rendered only by the in-canvas pdf.js viewer (never an `<iframe>`/`<embed>`), and a requested `document_id` is validated and must belong to the named version, so it cannot traverse outside that version's cached-sources folder.
- The model receives no browser, shell, network, file-modification, or autonomous action capability.
- Full-disk encryption is required and the user is responsible for locking or powering off the laptop when unattended.

Prompt injection remains a documented risk and benchmark category, not a standalone release gate. Lightweight adversarial tests verify that embedded document instructions do not override answer-format and evidence rules.

### 11. Technology Stack, Decisions, and Trade-offs

- **Core workflow implementation:** Python, packaged as a PyInstaller sidecar.
- **Desktop interface:** React/TypeScript/Vite with the reading-room design system (ADR 0010), built on Open WebUI with its credit retained, and retains the implemented Python development host/workflow API and planned Python/FastAPI–Tauri production boundary; ADR 0004 governs migration/cutover.
- **PDF processing and page rendering:** PyMuPDF.
- **Embeddings:** A small Sentence Transformers model selected for offline CPU use.
- **Document store:** Chroma, behind the Collection Library adapter seam.
- **Model runtime:** llama.cpp.
- **Answering model:** One benchmark-selected multimodal GGUF model.
- **Conversation history:** SQLite.
- **Encryption at rest:** BitLocker, FileVault, or LUKS.
- **Packaging:** A separate Tauri bundle for each platform containing the matching PyInstaller Python sidecar and llama.cpp binary.
- **Distribution:** Versioned and digitally signed USB release bundle.

Chroma is selected for offline persistence, metadata filtering, atomic collection replacement through versioned snapshots, packaging reliability, memory use, and performance at the 10,000-page stress-test target. The MVP implements only this store. Tauri packages the React frontend and manages the local Python host and llama.cpp runtime. The loopback-only HTTP transport is internal to the desktop application; the laptop has no externally reachable service.

Docker, self-updating behavior, and an internal web server are not required.

### 12. Performance and Capacity Requirements

- Reference hardware: 8 GB RAM, integrated graphics, and no dedicated accelerator.
- Straightforward text questions: target response time below 30 seconds.
- Visually complex questions: maximum target response time of two minutes.
- Concurrency: One question or generation job at a time.
- Initial collection: Approximately 2,000 to 5,000 pages.
- Stress-test collection: Up to 10,000 pages.
- Visual evidence: At most two rendered page images per question.

The explicitly selected [Apple-silicon text-demo profile](../development/macos-text-demo.md) uses a staged Qwen3-1.7B Q4_K_M model with Metal and thinking disabled ([ADR 0011](decisions/0011-text-answer-latency.md)). It does not replace the CPU reference/release configuration or qualify visual answering. Its prepared launcher performs no installs or downloads.

The selected model must fit in memory with the desktop application and active document store. Functional compatibility is tested on all supported platforms; latency and peak-memory qualification occur on the reference laptop.

The [17 November 2026 investigation](../performance/2026-11-17-local-answer-latency.md) records real-weight HTTP end-to-end timings, including saved-chat work, prompt processing, generation, validation, retries, additional calls, RSS and system swap. Its Apple M3/16 GB results are development measurements, not qualification of the 8 GB reference laptop. The existing answer wire timing covers the answering-service interval; it does not include host persistence after that interval.

### 13. Testing, Model Evaluation, and Acceptance

Development follows test-driven vertical slices: one failing behavior test at an agreed seam, the smallest implementation that passes, then cleanup while tests remain green. Tests verify behavior through public interfaces rather than private implementation details. React tests cover user-visible states and accessibility; integration tests cover Tauri-to-host requests and workflow behavior without reaching into workflow internals.

#### 13.1 Agreed Test Seams

- **Collection Library:** Candidate PDFs become a validated searchable collection, or the active version remains unchanged.
- **Question Answering:** A question becomes a structured answer with correct evidence classification, citations, visual limits, and warnings.
- **Conversation History:** Conversations persist, load, delete, clear, or remain unsaved according to settings.
- **Release Verification:** Authentic platform-matching bundles pass; altered, unsigned, corrupt, or wrong-platform bundles fail.
- **Document Store and Model Runtime:** Production adapters receive focused integration tests; workflow tests use deterministic fakes.

#### 13.2 Model Selection

A candidate model is eligible only if it runs fully offline through llama.cpp, fits within the 8 GB system budget, satisfies citation rules, meets the text and visual latency targets on the reference laptop, and passes stability plus basic adversarial checks.

Among eligible models, select the model with the strongest combined answer correctness, grounding, citation correctness, refusal accuracy, and visual-question accuracy. Report retrieval recall, latency percentiles, peak memory, and tokens per second separately.

Model quality is evaluated with the benchmark suite rather than ordinary unit tests. Benchmark records include the question, expected answer or refusal, evidence identifiers, question type, and visual-evidence expectation.

### 14. Packaging, Release, and Cross-Platform Verification

The initial Windows desktop shell and development CI implementation are described in
[ADR 0007](decisions/0007-desktop-build-and-ci.md). Demo CI artifacts are development
previews, not qualified signed production releases.

[ADR 0008](decisions/0008-real-model-push-packaging.md) supersedes the demo-only CI
flow with a shared source-to-real-model-package command, pinned build asset
preparation and push-triggered Windows artifacts. These remain development previews
until the production qualification gates below are complete.

The build process produces separate release bundles for Windows x86-64, macOS on Apple silicon, and Ubuntu Linux x86-64. Each bundle contains the pinned Open WebUI source revision and built React assets, Tauri shell, platform-matching Python host, llama.cpp binary, model, embedding model, dependencies, verification key, manifest, signature, version, supported-platform identifier, and installation instructions.

Application updates occur outside the running application. The user closes the application and runs the verified installer from controlled removable media.

A release is complete only after packaged acceptance tests pass in network-disabled virtual machines or CI environments on all three platforms. Tests cover React interface behavior, Tauri-to-host messaging, startup, collection loading, document import, retrieval, answering, citation expansion, history, absence of non-loopback listeners, and absence of DNS or outbound connection attempts.

### 15. Operational Logging

Operational logs remain local and contain timestamps, event types, durations, application/model/collection versions, evidence IDs, error codes, and sanitized diagnostic details. They exclude complete questions, answers, and document text. Logs rotate automatically, and the user may export a diagnostic report that excludes sensitive content.

### 16. Risks and Limitations

- Cross-platform packaging may require platform-specific native dependencies and separate troubleshooting.
- Virtual-machine or CI results prove functional compatibility but do not predict physical-device performance.
- Multimodal inference may approach the memory and latency limits on the reference laptop.
- Visual evidence can be missed when nearby text does not identify the relevant page.
- Scanned-only PDFs are unsupported without OCR.
- Full-disk encryption does not protect data while the laptop is unlocked and the application is running.
- Loss or compromise of the release-signing private key disrupts or weakens release trust.
- Prompt injection cannot be eliminated completely; the no-tools architecture limits its consequences.
- The benchmark may not represent every future document collection or question style.

### 17. Glossary and Development Methodology

#### 17.1 Glossary

- **Collection:** An immutable searchable snapshot of approved PDFs and derived data.
- **Grounded claim:** A claim supported by evidence retrieved from the active collection.
- **Citation:** A document-and-page reference tied to supporting text or visual evidence.
- **Module:** Behavior hidden behind one small public interface.
- **Seam:** The location where an interface allows behavior to vary.
- **Adapter:** An implementation that satisfies an interface at a seam.
- **Sidecar:** The packaged Python process invoked locally by the Tauri desktop application.
- **Air-gapped:** Operating without a network connection or runtime dependency on external systems.

#### 17.2 Engineering Guides

Contributors and AI coding agents should use the following engineering guides:

- **Codebase Design skill:** Use deep modules with small interfaces, place seams where behavior genuinely varies, keep implementation details private, and test through the same interfaces used by callers.
- **Test-Driven Development skill:** Work in vertical red-green-refactor slices. Write one failing behavior test at an agreed seam, implement only enough to pass, and keep tests focused on observable behavior rather than internal structure.

Architectural changes must update this SDD or a linked architecture decision record before implementation.

### 18. Out of Scope and Post-MVP Work

- Application authentication, user accounts, roles, document-level permissions, and real identity management.
- Application-level encrypted conversation database and separate application password.
- Fine-tuning, autonomous agents, tools, internet search, cloud services, and dynamic model routing.
- Documents attached directly to individual chats.
- OCR for scanned-only PDFs and a standalone visual index.
- Pause and resume for collection publication.
- Self-updating behavior, multi-device deployment, and live sensitive-system integration.
- Simultaneous implementation of multiple document stores or answering models.

#### Local conversation presentation

The local sidebar lists saved threads through `history.list`. `/conversation/[id]` loads ordered messages through `history.open` and adapts them to the native Open WebUI Chat message tree, preserving structured-answer citations and collection versions. Follow-ups send the same stable conversation ID to `answering.ask`; new local chats use UUIDs. Upstream Open WebUI persistence stays disabled; workflow History owns storage and its enabled setting. Successful answers and deletions refresh the sidebar. History provides a resume link into the same chat view. Opening a citation shows its quote pop-up first; Show document page fetches the cached PDF into the document viewer (§7.4). A failed source fetch leaves the supporting quotation visible and permits retry.


#### Library PDF previews and retrieval selection design

Library review lists accepted filenames as buttons that open the selected local PDF bytes in the same in-canvas pdf.js viewer used by Sources. Changing the file selection invalidates the review; selection is disabled during review/publication so the preview always refers to the reviewed bytes. No preview is uploaded or published by opening it. The Knowledge Collections section lists each retained snapshot's PDF filenames as preview buttons. `library.versions` includes `documents` entries containing `document_id`, `source_filename`, `display_title`, and `page_count`, projected through the Library's public summary. Published previews use the existing guarded `/v1/source` route with both document and version IDs. Internal version IDs remain unchanged for citations, rollback, and storage. Multiple PDFs in one snapshot retain separate filename buttons. Publication atomically replaces the internal active snapshot with a combined library that retains existing PDFs.

The implemented per-document on/off, confirmed deletion, and additive upload architecture is documented in [retrieval selection design](retrieval-selection-design.md).


#### Document management update (supersedes snapshot UI behavior in sections 4.1 and 6.3)

Knowledge Collections now manages individual PDFs with persistent retrieval switches and confirmed deletion, and uploads are additive. Internal snapshots remain an implementation detail; rollback controls are removed from the UI. The current implemented storage, wire, job-gate, retention, deletion, and retrieval rules are specified in [document management and retrieval selection](retrieval-selection-design.md), superseding the earlier design-only extension above.

#### Local chat privacy flag

React navigation owns a URL-derived `RouteState.temporary` flag that defaults to false. The shell starts a fresh temporary chat through `/?local-temporary=true` and a saved chat through `/`. The same flag drives the React chat notice and answering controller. Navigation increments `chatEpoch` to discard the old view and queue on a mode switch, including browser back/forward on the same path. Only `/` and `/qa` with `local-temporary=true` enable temporary mode; New Chat, saved threads and other workflows clear it.

The chat controller snapshots the mode for its mounted session and carries it on each `AnswerRequest`. The shared answering coordinator enforces privacy: temporary requests omit `conversation_id` and skip the one-off `history.save` fallback, even if an ID was supplied. Dispatched requests retain this behavior when the user navigates away before completion. Temporary chats have no follow-up memory; the chat notice states this limitation. Saved chats retain stable conversation IDs and host-owned history. No backend contract or global persistence setting changes. There is no Svelte store or upstream chat-storage path in the React runtime.
