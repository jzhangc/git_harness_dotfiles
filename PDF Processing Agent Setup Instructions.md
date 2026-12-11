# Master Implementation Instruction: Local-First PDF Processing Agent

**Target environment:** Existing OpenCode V2 (OpenCode CLI) orchestrator with locally hosted `llama.cpp` models.  
**Deliverable:** An operational, tested PDF-processing agent with reusable sub-agents, skills, scripts, tool interfaces and optional MCP integration.  
**Implementation approach:** Extend the existing OpenCode installation; do not replace or reconfigure working agents, providers, models, or MCP connections unnecessarily.

> **Instruction to the implementing OpenCode orchestrator:** Execute the staged implementation below. Inspect the current environment and official documentation before editing configuration. Build working code, configurations, skills and tests, not just a proposal. Run stage-level and end-to-end checks, repair failures, and produce an installation report. Ask for human approval before destructive changes, external transmission, or modifying originals.

## 1. Objectives and scope

Build a local-first PDF agent capable of:

1. **Intake and inspection:** Detect PDF validity, encryption, page count, metadata, page sizes, bookmarks, digital signatures, embedded attachments, text layers and suspected scans.
2. **Reading and extraction:** Extract text with page references, reading order, headings, tables, links, images, footnotes, references, annotations, forms, and document metadata. Preserve provenance.
3. **OCR:** Detect image-only or mixed pages, perform selective offline OCR with language support, and record OCR confidence and page coverage.
4. **Understanding:** Answer grounded questions, summarize long documents, compare multiple PDFs, extract structured fields, identify claims and citations, and distinguish missing evidence from inferred conclusions.
5. **Scientific documents:** Support multi-column papers, equations, tables, figures, captions, bibliographies, and page-specific quotations; optionally produce research-paper summaries and publication/formatting checklists.
6. **Transformation:** Split, merge, rotate, reorder, crop, add/remove pages, extract figures, add watermarks, fill forms, annotate, redact, and convert to searchable PDF, TXT, Markdown, JSON, CSV and images; optional DOCX export with fidelity caveats.
7. **Generation:** Create new PDF reports from validated source content, using templates when provided.
8. **Search and retrieval:** Build a local searchable index of extracted page/chunk text, with optional embeddings and retrieval-augmented Q&A.
9. **Verification:** Validate generated PDFs, inspect rendered pages, test redactions, verify that answers cite actual source pages, and flag extraction uncertainty.
10. **Security:** Keep data local by default; never send PDFs or derived text to remote APIs without explicit authorization.

### Non-goals and boundaries
- Do not assume all PDF content can be faithfully converted to editable DOCX or Markdown.
- Do not fabricate OCR text, references, table cells, figure interpretations or page numbers.
- Do not treat a visual overlay as a secure redaction. Remove underlying content and verify the output.
- Do not bypass passwords, DRM or access restrictions. Accept user-supplied credentials only through approved secure mechanisms.
- Do not promise faithful reconstruction of complex equations or multi-column layouts without visual validation.
- Do not use unrestricted shell execution on untrusted PDF content.

## 2. Architecture

**OpenCode orchestrator** (primary agent) -> **task planner/router** -> specialized PDF sub-agents -> deterministic Python/CLI tools -> artifact validation -> provenance-aware response.

**Model layer:** Existing `llama.cpp` server exposed through an OpenAI-compatible local endpoint (typically `http://127.0.0.1:8080/v1`). Use an already configured model ID and endpoint, discovered at runtime. A tool-calling-capable local model is strongly recommended. Use a separate local vision model only if available and validated. An embeddings model is optional and must be served/configured separately as appropriate.

**Processing layer:** Python virtual environment; PyMuPDF, pypdf, pdfplumber, pdfminer.six as needed; Tesseract + OCRmyPDF for offline OCR; Pillow, optional Camelot or tabula-py for tables; ReportLab for generation; Poppler tools (`pdfinfo`, `pdftoppm`, `pdftotext`) for diagnostics and independent checks; `qpdf` for structural repair and encryption inspection. Check license suitability and supported versions.

**Storage:** Local workspace with `inputs/`, `work/`, `outputs/`, `indexes/`, `logs/`, `tests/`; SQLite FTS5 as the default lexical index. Optional local vector store (e.g. FAISS or Chroma) only if semantic search is needed. No PostgreSQL dependency required, but expose a clean adapter if integrating later with Research DataHub.

**Interfaces:** Prefer OpenCode native agents, skills, commands and local custom tools. Add a dedicated local stdio MCP server only when multiple agents/apps need stable shared PDF operations or native tools cannot provide the required isolation/reuse. MCP is **not mandatory** for Version 1.

## 3. Environment discovery and non-destructive setup

1. Inspect `opencode --version`, `llama-server --version` (or equivalent), Python, `uv`/pip, Node/Bun, OS, GPU/RAM and installed PDF utilities.
2. Inspect existing `opencode.json`/`opencode.jsonc`, `.opencode/`, global OpenCode configuration, `AGENTS.md`, agents, skills, commands, plugins, tools and MCP entries. Back up files before changes.
3. Read the official documentation for the installed OpenCode version, especially provider configuration, custom agents, agent frontmatter, skills, permissions, custom tools, commands and MCP syntax. **Do not assume the example snippets below match every release.**
4. Check `GET /v1/models` on the configured local `llama.cpp` endpoint and run a small completion and a real tool-call smoke test. Never invent a model ID.
5. Determine whether a multimodal local model and an embeddings model are available. Mark optional capabilities unavailable if not.
6. Create an isolated project directory, virtual environment and pinned dependency lockfile. Prefer CPU-compatible baseline dependencies and opt-in heavyweight models.
7. Confirm PDF inputs and output directories are inside allowed local roots; define size, page-count, runtime and memory limits.
8. Produce `docs/environment_inventory.md`, `docs/compatibility_matrix.md` and a reversible change plan before modifying shared configuration.

### Suggested project layout

```text
pdf-agent/
  AGENTS.md
  opencode.jsonc                 # only if needed; merge safely
  .opencode/
    agents/
      pdf-orchestrator.md
      pdf-intake.md
      pdf-extractor.md
      pdf-ocr.md
      pdf-layout-tables.md
      pdf-research.md
      pdf-editor.md
      pdf-validator.md
    skills/
      pdf-inspection/SKILL.md
      pdf-extraction/SKILL.md
      pdf-ocr/SKILL.md
      pdf-research-qa/SKILL.md
      pdf-editing/SKILL.md
      pdf-validation/SKILL.md
    commands/                   # optional user-facing commands
    tools/                      # optional native OpenCode tools
  src/pdf_agent/
    cli.py
    intake.py
    extract.py
    ocr.py
    tables.py
    images.py
    index.py
    transform.py
    generate.py
    validate.py
    provenance.py
    schemas.py
    security.py
  scripts/
    bootstrap.sh
    healthcheck.py
    inspect_pdf.py
    extract_pdf.py
    ocr_pdf.py
    render_pdf.py
    extract_tables.py
    index_pdf.py
    search_pdf.py
    split_merge.py
    redact_pdf.py
    validate_pdf.py
    run_e2e_tests.sh
  mcp/                          # optional, disabled by default
    server.py
  tests/
    fixtures/
    test_intake.py
    test_extract.py
    test_ocr.py
    test_tables.py
    test_transform.py
    test_redaction.py
    test_provenance.py
    test_security.py
    test_e2e.py
  docs/
    installation.md
    operations.md
    troubleshooting.md
    environment_inventory.md
    compatibility_matrix.md
    acceptance_report.md
  inputs/ work/ outputs/ indexes/ logs/
  pyproject.toml
  uv.lock                       # if uv is used
  .gitignore
```

## 4. Sub-agent specifications

Implement the following as OpenCode agent Markdown files using **the syntax confirmed for the installed version**. Make the orchestrator a primary agent; specialists should be sub-agents, with least-privilege tool access.

| Agent | Responsibilities | Outputs | Restrictions |
|---|---|---|---|
| `pdf-orchestrator` | Classify request, plan, delegate, consolidate, enforce approvals and evidence | User answer, artifact links, manifest | No silent edits to originals |
| `pdf-intake` | Validate files, hash, inspect security/structure, classify pages | Intake JSON, page inventory | Read-only |
| `pdf-extractor` | Text, metadata, links, annotations, bookmarks, references | Page-aware text/JSON/Markdown | Read-only |
| `pdf-ocr` | Selective OCR, language detection/config, confidence reporting | Searchable copy and OCR report | Write only to work/outputs |
| `pdf-layout-tables` | Tables, columns, figures, captions, equations; page rendering | Structured table/image assets | Report ambiguous structure |
| `pdf-research` | Summaries, Q&A, cross-document comparison, scientific extraction | Cited responses and evidence ledger | No unsupported citations |
| `pdf-editor` | Merge/split/rotate/forms/annotations/redaction/generation | New PDF artifacts | Approval for consequential edits |
| `pdf-validator` | Independent integrity, visual, security and evidence checks | QA report and pass/fail | Cannot silently waive failed checks |

**Delegation contract:** Each sub-agent receives a task ID, absolute input path(s), requested operation, allowed output root, resource limits, relevant options and expected schema. Return `status`, `artifacts`, `source_hashes`, `page_refs`, `warnings`, `errors`, `validation` and `elapsed_ms`. Never pass the full document through chat when a file handle or compact structured extraction suffices.

## 5. Reusable skills

Each skill directory must contain a concise `SKILL.md` with YAML frontmatter (`name`, `description`) and task-specific instructions. Include when-to-use triggers in the description; keep procedural detail in referenced documents/scripts. Create:

1. `pdf-inspection`: detect malformed/encrypted/scanned/mixed PDFs, metadata, page inventory and limits.
2. `pdf-extraction`: page-aware text, headings, links, metadata, figures, tables, footnotes and Markdown/JSON conversion.
3. `pdf-ocr`: offline OCR, language selection, selective page processing, quality thresholds and fallback.
4. `pdf-research-qa`: evidence-grounded retrieval, page citations, quotations, cross-document comparison and uncertainty reporting.
5. `pdf-editing`: transformations, form filling, secure redaction, annotations and output generation.
6. `pdf-validation`: structural, visual, content, provenance and security verification.

**Example skill entrypoint** (adapt paths to real files):

```markdown
---
name: pdf-research-qa
description: answer questions and summarize or compare local pdf documents with page-level evidence, source quotations and explicit uncertainty; use for document research and scientific literature analysis.
---
# PDF research and Q&A
1. Inspect source manifests and extraction quality.
2. Retrieve relevant pages or chunks with stable document IDs.
3. Check candidate claims against original page text or rendered images.
4. Cite each factual answer using document name and physical page index; include printed page labels if known.
5. State when evidence is absent, ambiguous or OCR-derived.
6. Return answer, evidence ledger and quality flags.
```

## 6. Tool and script contract

Expose deterministic operations through a **single typed Python CLI** (`python -m pdf_agent.cli <command> ...`) with thin named wrappers in `scripts/`. This reduces duplicate implementations and simplifies testing. Each command must support `--help`, nonzero exit on failure, structured JSON output, safe output paths and actionable error messages.

| CLI command | Inputs | Required outputs |
|---|---|---|
| `inspect` | PDF path | SHA-256, page count, encryption, signatures, metadata, page classifications |
| `extract` | PDF, pages, format | Page text + coordinates/blocks + provenance; optional MD/TXT/JSON |
| `ocr` | PDF, page selection, language | Searchable PDF copy, per-page OCR diagnostics |
| `tables` | PDF, pages | CSV/JSON tables, bbox, page and confidence flags |
| `images` | PDF, pages | Extracted assets + page/bbox manifest |
| `render` | PDF, pages, DPI | Page PNGs for visual inspection |
| `index` | Extraction manifest | SQLite FTS5 index with document/page/chunk IDs |
| `search` | Query, index, limit | Ranked snippets with document/page provenance |
| `split`/`merge`/`rotate` | PDF(s), parameters | New PDF, operation manifest |
| `redact` | PDF, approved coordinates/targets | Redacted PDF and verification report |
| `form` | PDF, validated fields | Filled PDF copy, field audit |
| `generate` | Validated structured input/template | New PDF |
| `validate` | PDF and expected properties | Structural, page, visual and security QA JSON |

**Extraction record schema:** `document_id` (SHA-256), `source_path`, `physical_page_1based`, `printed_page_label` (nullable), `block_id`, `bbox` (nullable), `text`, `extraction_method` (`native|ocr|vision`), `confidence` (nullable), `warnings`. Use physical 1-based pages consistently; never confuse printed labels with PDF indices.

**OCR routing:** First sample native text quality and image coverage page by page. OCR only pages needing it, preserve native text on good pages, and never overwrite originals. Tesseract confidence is not a calibrated probability; use it as a diagnostic only. Use OCRmyPDF with safe policies for mixed-content PDFs and validate that page count, rotation and searchable text survive.

**Tables and figures:** Prefer native extraction when robust; cross-check complex tables against rendered pages. Do not silently flatten merged cells. Return table bounding boxes, headers, units and uncertainty. Figure interpretation requires a verified vision-capable local model or explicit human review.

**Redaction:** Require explicit authorization and exact targets; use actual PDF redaction APIs and save with appropriate garbage collection. Reopen output, verify targeted text is absent from extraction, search and rendered output, and inspect annotations/metadata/embedded objects for residual leakage. Flag cases requiring manual review.

## 7. OpenCode and llama.cpp configuration

**Preserve the existing working provider definition.** For a new installation only, a conceptual example is:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "local-llama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Local llama.cpp",
      "options": { "baseURL": "http://127.0.0.1:8080/v1" },
      "models": {
        "REPLACE_WITH_DISCOVERED_MODEL_ID": { "name": "Local PDF agent model" }
      }
    }
  },
  "model": "local-llama/REPLACE_WITH_DISCOVERED_MODEL_ID"
}
```

**This is a template, not a drop-in final configuration.** Check current provider package naming, required options, tool-call behavior and model metadata against installed OpenCode docs. Never overwrite the user's existing provider settings. Do not add fake API keys unless the selected SDK requires a local placeholder. If the server uses authentication, load the key from a secret/environment variable.

Recommended local server smoke tests:

```bash
curl --fail http://127.0.0.1:8080/v1/models
# Test a real /v1/chat/completions request and a function-call request
# using the model ID returned by /v1/models.
```

**Agent configuration:** Implement `.opencode/agents/pdf-orchestrator.md` and specialist files with documented frontmatter such as `description`, `mode`, `model`, `tools`, `permission` and task prompt only after validating supported keys. Prefer no model override so agents inherit the existing local model. Restrict editors to approved output directories. Disable or require approval for risky shell commands and outbound network tools.

**Commands:** Add optional `/pdf-inspect`, `/pdf-read`, `/pdf-ocr`, `/pdf-ask`, `/pdf-compare`, `/pdf-edit`, `/pdf-validate` wrappers if supported by the installed OpenCode version.

## 8. MCP decision and optional implementation

**Default decision: no MCP server needed.** Native OpenCode tools plus a Python CLI are simpler and easier to debug. Add a local stdio MCP server only if (a) other clients must reuse the same PDF tools, (b) typed discovery is materially better than command wrappers, or (c) isolation/access-control requirements justify it.

If MCP is approved:

- Implement `mcp/server.py` with the installed official MCP Python SDK and stdio transport.
- Expose narrowly scoped tools: `pdf_inspect`, `pdf_extract`, `pdf_ocr`, `pdf_render`, `pdf_search`, `pdf_transform`, `pdf_validate`.
- Use typed input/output schemas, absolute-path allowlists, operation timeouts, page/size caps and structured error responses.
- Return artifact paths and compact metadata, not multi-megabyte base64 PDFs.
- Disable write-capable tools unless specifically authorized.
- Keep the server local; do not expose HTTP to a network interface by default.
- Register MCP in OpenCode using the **installed version's verified** `mcp` configuration format; for example, local entries generally specify `type: "local"` and a command array. Test discovery and each tool from OpenCode, not just a standalone Python client.
- Log tool name, timestamp, source hash, outcome and output paths; never log sensitive document text by default.

## 9. Security, privacy and reliability

- Enforce offline-first operation, loopback-only LLM endpoints, no telemetry/external calls without authorization and no automatic cloud OCR.
- Treat PDFs as untrusted inputs: validate file signatures, guard against decompression bombs, malicious attachments, oversized images and parser crashes. Use subprocess timeouts and memory limits.
- Implement allowed-root path validation, symlink escape protection, safe temporary directories, atomic output writes and restrictive file permissions.
- Preserve originals; generate versioned output artifacts and record source hashes.
- Do not execute embedded JavaScript, macros, attachments or arbitrary PDF actions.
- Encrypt sensitive storage at rest where required by the host environment; follow organizational information-handling requirements before ingesting protected documents.
- Make retention/deletion configurable and ensure logs avoid raw confidential content.
- Use deterministic code for page counts, calculations, file edits, and PDF structure; use LLMs only for interpretation, planning and narrative generation.
- For long documents, chunk with overlap, retain page provenance, enforce context limits and synthesize hierarchically.
- Separate model-generated content from verified extracted evidence.

## 10. Phased implementation with exit gates

### Stage 0: Discovery and compatibility
- Inventory environment, existing agents/config, available models and PDF utilities.
- Verify OpenCode and `llama.cpp` API connectivity and real tool-calling behavior.
- Deliver compatibility matrix, dependency plan and backup/rollback strategy.
- **Gate:** No unresolved blocker for a text-only baseline; optional vision/embeddings clearly identified.

### Stage 1: Deterministic PDF engine
- Implement CLI, inspection, native extraction, rendering, basic transforms and JSON schemas.
- Add test fixtures for born-digital, scanned, mixed, encrypted, malformed, multi-column and table-heavy PDFs.
- **Gate:** Commands work without LLM; page counts, hashes, output paths and provenance are correct.

### Stage 2: OCR and complex layout
- Add selective OCR, table/figure extraction, diagnostics and image-based cross-checking.
- Test multiple languages if installed; report unsupported languages.
- **Gate:** Scanned text becomes searchable; original PDF remains intact; table and layout failures are flagged.

### Stage 3: OpenCode agents and skills
- Install orchestrator, specialists, skills and optional slash commands without overwriting existing assets.
- Verify routing and least-privilege permissions.
- **Gate:** User request -> delegated deterministic tool -> structured result -> evidence-grounded response.

### Stage 4: Local retrieval and research workflows
- Add SQLite FTS5, page-level citations, multi-PDF comparison, long-document summarization and optional embeddings.
- Implement hallucination checks against source excerpts.
- **Gate:** All factual answers carry resolvable source/page references; missing evidence is disclosed.

### Stage 5: Editing, generation and QA
- Implement approved transforms, forms, annotations, secure redaction and PDF generation.
- Add structural and rendered visual comparisons with human-review flags for complex cases.
- **Gate:** Outputs reopen, pass structural tests, retain expected pages and meet redaction tests.

### Stage 6: Optional MCP, hardening and documentation
- Decide whether MCP adds value; implement only if justified.
- Run performance, failure, privacy, recovery and end-to-end regression tests.
- Produce operator guide, troubleshooting, capability matrix and final acceptance report.
- **Gate:** Fresh install and rollback are reproducible; all critical tests pass.

## 11. Acceptance test matrix

| Test | Expected outcome |
|---|---|
| Born-digital 10-page PDF | All pages extracted with correct order and page citations |
| Scanned PDF | OCR detects image pages and produces searchable copy |
| Mixed PDF | OCR only where needed; existing text preserved |
| Multi-column scientific paper | Reading order checked; ambiguous blocks flagged |
| Table with merged cells | Structured extraction or explicit uncertainty; no invented values |
| Figure-only evidence | Vision unavailable -> honest limitation; available -> visual verification |
| Encrypted PDF without password | Controlled error; no bypass |
| Malformed PDF | Controlled failure or safe repair copy; no crash |
| 100+ page report | Bounded memory/context; indexed retrieval with correct citations |
| Two-document comparison | Claims traceable to correct file and page |
| Split/merge/rotate | Valid output and correct page order/orientation |
| Secure redaction | Removed text not recoverable via normal text extraction/search; manual security review flags |
| Form filling | Fields saved and values independently checked |
| Confidential input | No network calls or raw-content logs |
| Tool-call failure | Useful diagnostic, bounded retry, safe cleanup |
| Optional MCP | Local discovery, schema validation and end-to-end invocation |

## 12. Required quality metrics and reports

Collect per-job: page count, pages processed, OCR coverage, extraction errors, processing duration, peak memory (if available), output hashes, QA status, and citation coverage. Maintain a test fixture manifest with expected outputs. For summarization, score factual grounding against a human-reviewed gold set; do not use LLM self-grading as the sole acceptance criterion. Record tool versions and model IDs to support reproducibility.

Final `docs/acceptance_report.md` must include:
1. Installed components and versions; existing settings preserved/changed.
2. Agent, skill, script and tool inventory with file paths.
3. Model endpoint, tool-calling test, optional vision/embedding capability.
4. MCP decision and rationale.
5. Stage-by-stage tests, commands, results and unresolved issues.
6. Security/privacy checks and known limitations.
7. Example user commands and sample output locations.
8. Rollback steps and recommended maintenance schedule.

## 13. Sample user workflows

- `Inspect inputs/paper.pdf and report page count, metadata, scans and structural problems.`
- `Extract paper.pdf to Markdown with physical page references, and export tables to CSV.`
- `OCR only unreadable pages in report.pdf using English and French, preserving the original.`
- `Summarize the methods and limitations of paper.pdf; cite exact pages for each finding.`
- `Compare paper_a.pdf and paper_b.pdf on study population, methods and outcomes; cite both.`
- `Merge three PDFs in the specified order and verify the final page count.`
- `Redact these explicitly approved names/regions from a copy and verify removal.`
- `Generate a short PDF report from the validated extraction manifest and inspect rendered pages.`

## 14. Definition of done and execution directive

**Do not stop after generating plans or placeholder files.** Implement a usable text-first baseline, test it with local fixture PDFs, integrate with the existing OpenCode orchestrator, then add OCR and advanced functions. Every stage must finish with tests and fixes before proceeding. If optional capabilities are unavailable, keep the baseline operational and document exact prerequisites rather than inventing success. Do not claim deployment is complete unless the relevant commands were actually run in the user's environment.

**Deliver:** Working project files, agent definitions, skill entrypoints, scripts, optional MCP server (only if justified), lockfile, fixtures, tests, installation guide, operations guide and acceptance report.

## 15. Authoritative references to consult during implementation

- OpenCode configuration: https://opencode.ai/docs/config/
- OpenCode agents: https://opencode.ai/docs/agents/
- OpenCode skills: https://opencode.ai/docs/skills/
- OpenCode custom tools: https://opencode.ai/docs/custom-tools/
- OpenCode MCP: https://opencode.ai/docs/mcp-servers/
- llama.cpp server: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- PyMuPDF: https://pymupdf.readthedocs.io/
- pypdf: https://pypdf.readthedocs.io/
- pdfplumber: https://github.com/jsvine/pdfplumber
- OCRmyPDF: https://ocrmypdf.readthedocs.io/
- Tesseract: https://tesseract-ocr.github.io/
- qpdf: https://qpdf.readthedocs.io/
- MCP: https://modelcontextprotocol.io/

**Note:** These links are implementation references. Validate the exact API/config syntax against the versions actually installed; do not blindly paste examples into a live setup.
