---
layout: project
title: 'MemorySet'
description: 'An on-device intelligent personal knowledge base for HarmonyOS combining multi-format parsing, hybrid RAG, knowledge graphs, and local multi-model inference.'
date: '2026-11-30'
category: HarmonyOS Development
tags: [HarmonyOS, ArkTS, ArkUI, C++, llama.cpp, RAG, Knowledge Graph]
displayOrder: 1
source: https://gitcode.com/beginnerwang/memoryset
sample: false
draft: false
---

## Project Overview

**MemorySet (智忆随记)** is an on-device intelligent personal knowledge base application built for HarmonyOS smartphones (engineering version `0.8.1 / 80001`, bundle name `com.memoryset.app`, compatible SDK `5.0.0(12)`, target SDK `6.1.1(24)`). Developed around the OpenHarmony University Student Innovation Competition, the app **is now officially published on the HarmonyOS AppGallery**.

During daily study and engineering work, course handouts, lab logs, personal notes, and phone photos tend to be scattered everywhere: sometimes you remember a sentence without remembering the filename, and other times you need to connect people, tools, and events across multiple documents. Without relying on cloud LLMs, MemorySet brings document parsing, semantic vector indexing, hybrid retrieval, knowledge graphs, and local multi-model inference together right on the phone—forming a complete closed loop of **"Save Materials — Search Content — Understand Connections — Verify Against Originals"**.

At the core of its engineering design, retrieval, question answering, and the knowledge graph all share a single source of truth for document identity, versions, and character-level source coordinates—so every generated answer and graph node links directly back to the exact paragraph in the original file for verification.

## Core Features

| Module | Core Capabilities | Scope & Design Notes |
| --- | --- | --- |
| Multi-Format Docs & Image Understanding | Import TXT / Markdown / CSV / text PDF / DOCX / PPTX / XLSX, create notes, and save photos from gallery or camera | Preserves original files with section, page, slide, or sheet coordinates; images get descriptions from a local vision model and are indexed alongside manual notes without running OCR or image entity extraction |
| Multi-Channel Unified Search | Supports keyword, natural-language description, and entity-name queries | Runs BM25, BGE semantic vectors, entity matching, and graph-assisted recall in parallel; pure search and source browsing do not invoke generative models |
| Scoped Document QA & Long-Text Reading | Select up to 20 documents for scoped QA, summarization, and follow-up questions | Builds context from relevant source passages on search hits; on misses or long-doc summaries, partitions text by real token capacity for grouped reading and hierarchical synthesis; answer body and source cards are displayed separately |
| General QA & Local Sessions | Ask questions directly without selecting files; restore, rename, and manage local chat history | Can optionally invoke local retrieval to assist answers; restored history is separated from generation context to reduce interference from prior turns on independent new queries |
| Document Knowledge Graph & Visualization | Extracts entities, relations, and semantic themes from docs and notes, rendered on native Canvas 2D/3D | Supports rotation, zoom, node focus, theme and source views, plus pause/resume indexing and incremental updates when docs change; tapping a node jumps straight to the source text |
| On-Device AI Content Moderation | Performs local safety moderation on both user prompts and model-generated text | Covers QA outputs, image descriptions, intermediate summaries, and entity-relation text, with result caching, cancellation, and timeouts; opening original files or full-text search bypasses moderation |

## System Architecture

The application is structured in three layers: the **ArkTS / ArkUI UI & orchestration layer** handles file ingestion, QA routing, graph layout, and task version control; the **SQLite local storage layer** stores document metadata, raw paragraphs, Float32 embeddings, graph structures, and chat sessions; and the **C++ / Node-API native inference layer** wraps `llama.cpp` for text generation, vision understanding, vector encoding, and content safety, supporting both CPU and Vulkan GPU scheduling on ARM64 devices.

```mermaid
flowchart TD
    D["Files & Notes"] --> P["Multi-Format Parsing & Structural Anchoring"]
    P --> C["Streaming Semantic Chunking & Source Coordinates"]
    C --> I["BM25 Keyword Index & BGE Embeddings"]
    C --> G["Entity-Relation Extraction & Incremental Graph"]
    V["Gallery & Camera"] --> M["Local Image Captioning & Manual Notes"]
    M --> I
    I --> S["Multi-Channel Hybrid Search & RRF Fusion"]
    G --> S
    G --> W["ArkUI Native Canvas 2D/3D Graph"]
    Q["User Query & Document Scope"] --> A["Local Prompt Content Moderation"]
    A --> R["Query Planning & QA Routing"]
    R --> S
    S --> L["Retrieval-Grounded QA or Grouped Full-Text Reading"]
    R --> U["General Model QA"]
    L --> O["Local Output Content Moderation"]
    U --> O
    O --> F["Answer Body & Independent Source Cards"]
```

## Key Technical Implementations

### Multi-Format Parsing & Streaming Semantic Chunking

Document parsing extracts structural context before semantic segmentation: TXT and Markdown preserve heading hierarchies, lists, and code blocks; text PDFs extract page text while detecting repeated headers/footers and linking cross-page sections (supporting up to the first 200 pages); DOCX, PPTX, and XLSX/CSV retain paragraph styles, slide order, and worksheet column-header context (PPTX/XLSX support up to 200 items, capped at 100,000 characters per file). Sections, slides, and sheets constrain logical ownership, while PDF page numbers serve as citation coordinates rather than hard chunk boundaries.

Semantic chunking runs in streaming fashion: structural blocks are first packed into bounded text units, batch-encoded into vectors, and compared via cosine similarity against the current chunk's semantic centroid; when similarity drops, a lookahead check over upcoming units distinguishes brief fluctuations from genuine topic shifts, updating the centroid dynamically via normalized Exponential Moving Average (EMA) while keeping exact original text spans intact across merged chunks.

### Joint Filename & Body Vectorization

The system uses `BGE-small-zh-v1.5` (CLS pooling) to produce 512-dimensional Chinese semantic embeddings. Beyond paragraph body text, encoded inputs inject section paths and table context; normalized filenames and document titles are also encoded separately, fused with body vectors, normalized, and stored as Float32 BLOBs in SQLite—bound to account ID, document version, chunk position, and index strategy version. Identical inputs reuse cached embeddings to avoid redundant compute, and keyword indexing is decoupled from vector indexing so full-text search becomes usable before embedding finishes.

### Multi-Channel Hybrid Search & Evidence Assembly

The retrieval pipeline follows **"Query Normalization — Scope Filtering — Multi-Channel Recall — Rank Fusion — Evidence Assembly"**: before recall, results are filtered by account, document version, selected files, format, source, and section; next, character-bigram/English BM25 search, BGE cosine matching, entity matching, and up to two-hop knowledge-graph relation expansion (assisted by local personalized PageRank) run in parallel.

Standard searches blend BM25 and semantic scores; when graph signals participate, Reciprocal Rank Fusion (RRF) prevents scale distortion across heterogeneous channels, followed by an MMR-inspired selection step balancing relevance and diversity while retaining the source passages needed to substantiate multi-hop paths.

### On-Device Knowledge Graph Construction & Native 2D/3D Visualization

Documents and notes are fed in extraction windows to `Qwen3-4B` to extract entities, relations, and verbatim supporting spans (without hardcoding a fixed category whitelist), scoping first-person pronouns like "I" strictly within each source document. Extraction progress and graph contributions per chunk are committed transactionally in SQLite, enabling interruption and checkpointed resumption as well as incremental index updates on file edits or deletions.

Entities and their contexts are encoded with BGE and grouped into semantic themes via incremental cosine clustering (with fixed anchors and drift constraints)—strictly separating same-name linking from thematic clustering so semantically similar entities are never erroneously merged merely for sharing a theme. On the frontend, ArkUI's native Canvas handles spatial layout and perspective projection, supporting 2D/3D switching, drag rotation, pinch/zoom exploration, and jumping straight from any node to its source passage.

### QA Routing, Hierarchical Long-Text Reading & Consistency Guarantees

| QA State | Scheduling Strategy |
| --- | --- |
| No documents selected | Runs general model QA directly, automatically triggering local retrieval when helpful |
| Documents selected with search hits | Assembles context strictly from matching source passages within the selected scope |
| Documents selected with no hits | Reads extracted full text of selected docs, partitioning by real token budget for grouped reading and synthesis |
| Long-document summarization | Produces grouped reading summaries first; when exceeding context limits, synthesizes hierarchically before answering |
| Explicit follow-up questions | Carries over only the latest 1–2 turns within the same document scope and re-runs retrieval for the new query |

Account ID, document version, and task version are propagated end-to-end across parsing, retrieval, generation, and moderation; if a task is canceled or the user switches accounts or document scope, stale results are intercepted so dirty data is never written to the local database.

## On-Device Multi-Model Orchestration

To balance responsiveness, multimodal understanding, graph extraction quality, and content safety within tight smartphone memory and compute budgets, the app coordinates four quantized GGUF model groups (configured in `config/*.json`):

| Role | Local Model | Quantization & Size | Execution & Scheduling Notes |
| --- | --- | --- | --- |
| QA, Summarization & Image Captioning | `Qwen3.5-0.8B` + `mmproj` vision module | Language `Q4_K_M` (~553 MiB) + Vision `f16` (~195 MiB) | Shares language model between QA and image captioning with on-demand vision loading; supports CPU or Vulkan GPU on ARM64 |
| Semantic Chunking & Embedding | `BGE-small-zh-v1.5` | `q8_0` (~25 MiB, 512-dim) | Handles local vectorization for text units, retrieval chunks, queries, and graph entities |
| Document Entity-Relation Extraction | `Qwen3-4B-Instruct-2507` | `Q4_K_M` (~2.33 GiB) | Temporarily unloads QA, vision, and embedding model resources during extraction batches, restoring prior settings afterward |
| On-Device AI Content Moderation | `Qwen3Guard-Gen-0.6B` | `Q4_K_M` (~462 MiB) | Runs on an independent CPU instance with result caching to avoid blocking the primary generative model |

## Release Proof & Showcase

The app has been packaged and approved for release. Below is the HarmonyOS AppGallery release verification screenshot (click to zoom):

![MemorySet HarmonyOS AppGallery release proof](/images/memoryset/appgallery-proof.png)

## Repository Structure & Local Build

The source repository is hosted on GitCode: [beginnerwang/memoryset](https://gitcode.com/beginnerwang/memoryset). Key directories are organized as follows:

```text
memoryset/
├── AppScope/                App identity, version (0.8.1), and icon assets
├── entry/src/main/
│   ├── ets/                 ArkUI pages and services (document / rag / knowledge / safety)
│   ├── cpp/                 Node-API bindings, llama.cpp inference, and vector engine
│   └── resources/           App resources and model configurations
├── cloud/memoryset-auth-agc/ SMS authentication cloud function
├── config/                  Model manifests and build templates
├── third_party/             Native dependencies such as llama.cpp
└── scripts/                 Model download, dependency setup, and HAP build scripts
```

Run the following scripts from the repository root to fetch models, prepare native dependencies, and build the Release HAP (prepend `rtk proxy` if needed):

```bash
python3 scripts/prepare_project.py
python3 scripts/prepare_models.py
python3 scripts/prepare_extraction_model.py
python3 scripts/prepare_safety_model.py
python3 scripts/fetch_llama.py
python3 scripts/prepare_vulkan.py
python3 scripts/build_harmony.py --mode release --gpu
```

## Engineering Reflections & Next Steps

Fitting multiple GGUF models onto a single phone and running a full **"Parse — Chunk — Embed — Graph — RAG — Moderate"** pipeline end-to-end is rarely limited by any single model alone; the real challenges lie in bounding peak on-device memory, keeping state consistent after async task cancellation, and ensuring every answer links accurately back to the exact passage in the original file.

Planned next steps focus on:

- Further tuning CPU / Vulkan GPU inference throughput and memory scheduling across different mobile SoCs;
- Expanding real-device benchmarks and demo cases while accelerating long-document extraction and multi-hop retrieval accuracy.
