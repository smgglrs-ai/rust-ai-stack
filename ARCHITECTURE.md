# Rust AI Stack Architecture

A layered, open-source Rust stack for building sovereign AI-powered
desktop applications. Every component runs locally — no cloud
dependencies, no data leaves the device.

## Components

| Layer | Project | Role |
|-------|---------|------|
| **App** | [Syllogis](https://github.com/fabiendupont/syllogis) | Domain-specific AI application (French legal assistant) |
| **Runtime** | [Rendra](https://github.com/fabiendupont/rendra) | Lightweight desktop app runtime (Servo-based Electron alternative) |
| **AI Gateway** | [smgglrs](https://github.com/smgglrs-ai/smgglrs) | MCP gateway with capability security, inference, RAG, safety |
| **Vector Search** | [turbovec](https://github.com/RyanCodrai/turbovec) | SIMD-accelerated vector indexing (TurboQuant, 2/4-bit) |

## Stack Diagram

```
┌─────────────────────────────────────────────────────────┐
│                   Application Layer                      │
│                                                          │
│  Syllogis (or any domain app)                            │
│  ● Domain knowledge (legal codes, case law, glossary)    │
│  ● Domain UI (workbench, document editor, chat)          │
│  ● Domain prompts & templates                            │
│  ● User data (encrypted, local SQLCipher)                │
│                                                          │
│  Brings knowledge via MCP Resources + RAG ingestion      │
├─────────────────────────────────────────────────────────┤
│                   Runtime Layer                           │
│                                                          │
│  Rendra                                                  │
│  ● Servo web engine (HTML/CSS/JS rendering)              │
│  ● winit windowing (X11, Wayland, Cocoa, Win32)          │
│  ● IPC bridge (typed JS ↔ Rust commands + events)        │
│  ● Rendra UI widget library (25 components, theming)     │
│  ● Sandboxed filesystem, permissions, packaging          │
│                                                          │
│  Knows nothing about AI or domain logic                  │
├─────────────────────────────────────────────────────────┤
│                   AI Infrastructure Layer                 │
│                                                          │
│  smgglrs                                                 │
│  ● MCP server (JSON-RPC 2.0 over Unix socket)            │
│  ● LLM inference (GPU: vLLM/ollama, CPU: ONNX)          │
│  ● Embeddings (Granite Embedding, in-process ONNX)       │
│  ● RAG pipeline (FTS5 + vector search + RRF + rerank)    │
│  ● PII detection & anonymization (regex + NER)           │
│  ● Safety filtering (Granite Guardian)                   │
│  ● OCR / document extraction (vision modal)              │
│  ● Capability-based security & audit trail               │
│  ● Multi-agent orchestration (flows, handoffs, mesh)     │
│                                                          │
│  Knows nothing about law, UI, or rendering               │
├─────────────────────────────────────────────────────────┤
│                   Search Layer                            │
│                                                          │
│  turbovec (embedded in smgglrs-rag)                      │
│  ● TurboQuant scalar quantization (2-bit / 4-bit)        │
│  ● SIMD search kernels (AVX2, NEON)                      │
│  ● IdMapIndex with O(1) deletion + filtered search       │
│  ● Binary persistence (.tvim files)                      │
│                                                          │
│  Pure vector math — no AI, no protocol, no storage       │
└─────────────────────────────────────────────────────────┘
```

## Design Principles

### 1. Each layer knows only its concern

- **turbovec** does vector math. It doesn't know about MCP, embeddings, or apps.
- **smgglrs** provides AI capabilities. It doesn't know about French law or UI.
- **Rendra** renders apps. It doesn't know about AI or domain logic.
- **Syllogis** knows French law. It delegates AI to smgglrs, rendering to Rendra.

### 2. Apps bring their knowledge

The application layer owns its domain corpus. The AI layer provides
domain-agnostic capabilities. Apps deliver knowledge to smgglrs
through three tiers:

**Tier 1 — MCP Resources (structured, declarative):**
```
resources://syllogis/codes/{code_id}/articles/{article_id}
resources://syllogis/glossary/{domain}
resources://syllogis/templates/{template_name}
```
Apps expose knowledge as MCP resources. smgglrs pulls them into LLM
prompts as needed, applying safety and token budget controls.

**Tier 2 — RAG ingestion (semantic, searchable):**
Apps push their corpus into a namespaced index at startup or on update.
smgglrs stores the index namespaced per app — no cross-contamination.
When the app calls RAG search, it searches only its own namespace.

**Tier 3 — Per-request context (dynamic, ephemeral):**
Apps attach context to individual LLM calls (system prompts, retrieved
articles, dossier metadata). smgglrs doesn't persist this — it just
forwards to the LLM with safety checks applied.

### 3. Security at the infrastructure layer

smgglrs enforces security via OS-like primitives, not prompt engineering:

- **Capability tokens**: Apps get Ed25519-signed, attenuated, time-limited
  tokens scoped to specific tools and namespaces.
- **PII detection**: Automatic regex + NER filtering on all content
  flowing through the gateway.
- **Audit trail**: Every tool call is logged with cryptographic identity.
- **Namespace isolation**: App A cannot read App B's RAG index or
  resources.

### 4. All local, all the time

Every component runs on the user's device. No cloud APIs, no telemetry,
no data exfiltration. This is a hard architectural constraint, not a
preference — it enables:

- Attorney-client privilege compliance (Syllogis)
- GDPR compliance by design
- Air-gapped deployment capability
- Zero-trust: the AI gateway treats agents as untrusted processes

## Integration Flow (Syllogis Example)

```
User clicks "Analyze document" in Syllogis UI
  │
  ├─ [Rendra] IPC: JS → Rust backend
  │
  ├─ [Syllogis] Rust: read dossier from local SQLCipher DB
  │
  ├─ [smgglrs] MCP tool: ocr(document_path)
  │   └─ Vision modal extracts text
  │
  ├─ [smgglrs] MCP tool: anonymize(text)
  │   └─ PII detection replaces names, addresses with tags
  │
  ├─ [smgglrs] MCP tool: rag_search(query, namespace="syllogis.codes")
  │   └─ FTS5 + turbovec hybrid search → relevant legal articles
  │
  ├─ [smgglrs] MCP tool: llm_generate(prompt, context=[articles, doc])
  │   └─ Ministral-3B-Reasoning generates analysis
  │
  ├─ [Syllogis] Rust: store result in SQLCipher, return to frontend
  │
  └─ [Rendra] IPC: Rust → JS, update preview pane with analysis
```

## Portable Knowledge Packs (Future)

An app's domain corpus (turbovec index + FTS5 database + metadata
manifest) can be packaged as a distributable artifact — a "knowledge
pack" that any smgglrs-connected app can mount. This enables:

- Pre-built legal knowledge packs (78 French codes + embeddings)
- Community-contributed domain packs
- Versioned updates (delta ingestion, not full rebuilds)
- Shared knowledge across apps (tax law app + corporate law app
  sharing the Code Général des Impôts)

## Component Versions (as of 2026-05-28)

| Component | Version | Status |
|-----------|---------|--------|
| Rendra | 0.1.0 | v1 complete — runtime, IPC, UI library, CLI |
| smgglrs | 0.1.0 | Active development — 22 crates, 2160+ tests |
| turbovec | latest | Stable — published on crates.io + PyPI |
| Syllogis | 1.0.0+1 | Flutter MVP — Rendra port planned |
