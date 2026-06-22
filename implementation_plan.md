# TenderSphere — Full Architecture Deep-Dive & Implementation Plan

> **Updated**: Local-only, Ollama-powered, standalone application, all file formats supported.

---

## 1. What Are We Building? (The Big Picture)

TenderSphere is a **local, self-contained AI system** that reads tender documents and acts as two specialized agents:

```
┌─────────────────────────────────────────────────────────────────┐
│                        TenderSphere                             │
│                                                                 │
│   📄 Upload ANY document ──► 🤖 Agent 1 Analyzes ──► 📊 Report │
│                                                                 │
│   💬 Ask ANY question ────► 🤖 Agent 2 Answers ───► ✅ Answer  │
│                                                                 │
│   Everything runs LOCALLY on your machine. No cloud. No APIs.   │
└─────────────────────────────────────────────────────────────────┘
```

**No cloud APIs. No data leaves your machine. Fully private.**

---

## 2. Core Architecture — The Three Pillars

TenderSphere is built on **three pillars** that work together:

```mermaid
graph TB
    subgraph "Pillar 1: Document Intelligence"
        DOC[Any Document] --> PARSE[Multi-Format Parser]
        PARSE --> CHUNK[Smart Chunker]
        CHUNK --> EMBED[Local Embeddings]
        EMBED --> VS[(Vector Store)]
    end

    subgraph "Pillar 2: Multi-Agent RAG"
        VS --> AGENT1[Agent 1: Tender Analyst]
        VS --> AGENT2[Agent 2: Q&A Assistant]
        OLLAMA[Ollama LLM - Local] --> AGENT1
        OLLAMA --> AGENT2
    end

    subgraph "Pillar 3: Web Dashboard"
        AGENT1 --> UI[Next.js Dashboard]
        AGENT2 --> UI
        UI --> USER[User]
    end

    style OLLAMA fill:#10b981,stroke:#059669,color:#fff
    style VS fill:#6366f1,stroke:#4f46e5,color:#fff
    style UI fill:#f59e0b,stroke:#d97706,color:#fff
```

---

## 3. The RAG Pipeline — How It Actually Works

RAG = **Retrieval-Augmented Generation**. Instead of asking the LLM to "remember" the document (it can't — documents are too large), we:

1. **Break** the document into small chunks
2. **Convert** each chunk into a mathematical vector (embedding)
3. **Store** vectors in a searchable database
4. **When asked a question**, find the most relevant chunks
5. **Feed** those chunks to the LLM as context
6. **LLM generates** an answer using ONLY that context

Here's the complete RAG pipeline for TenderSphere:

### 3.1 — Document Ingestion (How documents get into the system)

```mermaid
graph LR
    subgraph "Step 1: Parse"
        PDF[PDF] --> PARSER
        DOCX[DOCX] --> PARSER
        XLSX[XLSX/CSV] --> PARSER
        PPTX[PPTX] --> PARSER
        IMG[Images] --> PARSER
        TXT[TXT/RTF] --> PARSER
        PARSER[Universal Parser]
    end

    subgraph "Step 2: Structure"
        PARSER --> |Raw Text + Tables| DETECT[Section Detector]
        DETECT --> |Sections, Headings| HIERARCHY[Hierarchy Builder]
        HIERARCHY --> PAGES["Page-Tagged Content"]
    end

    subgraph "Step 3: Chunk"
        PAGES --> CHUNKER[Semantic Chunker]
        CHUNKER --> CHUNKS["Chunks with Metadata"]
    end

    subgraph "Step 4: Embed & Store"
        CHUNKS --> EMBEDDER["Ollama Embeddings<br/>(nomic-embed-text)"]
        EMBEDDER --> CHROMA[(ChromaDB)]
    end
```

#### How Each Step Works:

**Step 1 — Parse (Multi-Format Support)**

| Format | Library | What We Extract |
|--------|---------|----------------|
| PDF | PyMuPDF + pdfplumber | Text, tables, images, page numbers |
| DOCX | python-docx | Paragraphs, tables, headings, styles |
| XLSX/CSV | openpyxl + pandas | Structured data, sheet names, formulas |
| PPTX | python-pptx | Slide text, tables, notes |
| Images | Tesseract OCR | Text from scanned documents |
| TXT/RTF | Built-in + striprtf | Plain text content |

**Step 2 — Structure Detection**

The parser doesn't just dump text — it understands the **document's hierarchy**:

```
Document
├── Section 1: "Scope of Work" (Page 5-12)
│   ├── 1.1 "Project Overview" (Page 5)
│   ├── 1.2 "Deliverables" (Page 7)
│   │   ├── Table: "Deliverables List" (Page 8)
│   │   └── 1.2.1 "Phase 1 Deliverables" (Page 9)
│   └── 1.3 "Timeline" (Page 11)
├── Section 2: "Eligibility Criteria" (Page 13-18)
│   ├── 2.1 "Financial Requirements" (Page 13)
│   └── 2.2 "Technical Requirements" (Page 15)
├── Annexure A: "Bid Form" (Page 45)
└── Annexure B: "Pricing Template" (Page 50)
```

This structure is **critical** — it lets us tag every piece of information with its source location.

**Step 3 — Semantic Chunking**

We don't blindly split text every 500 words. Instead:

```
┌──────────────────────────────────────────────┐
│              Chunking Strategy                │
│                                              │
│  1. Split at SECTION boundaries first        │
│     (never mix "Scope" with "Eligibility")   │
│                                              │
│  2. Within sections, split at PARAGRAPHS     │
│     (natural semantic boundaries)            │
│                                              │
│  3. Keep TABLES intact                       │
│     (never split a table mid-row)            │
│                                              │
│  4. Max chunk: ~1000 tokens                  │
│     Overlap: 150 tokens between chunks       │
│                                              │
│  5. Each chunk carries METADATA:             │
│     • page_number(s)                         │
│     • section_heading                        │
│     • parent_section                         │
│     • chunk_type (text/table/list)            │
│     • is_mandatory_clause (bool)             │
│     • clause_id (if detected)               │
└──────────────────────────────────────────────┘
```

**Why overlap?** If a clause spans two chunks, the overlap ensures we don't lose context at the boundary.

**Step 4 — Embedding & Storage**

Each chunk gets converted to a **vector** (a list of numbers representing its meaning):

```
"The bidder must have minimum annual 
 turnover of ₹50 crore for last 3 years"
                    │
                    ▼
        Ollama: nomic-embed-text
                    │
                    ▼
  [0.023, -0.156, 0.892, 0.445, ...]  ← 768 dimensions
                    │
                    ▼
            Stored in ChromaDB
            with metadata:
            {
              page: 14,
              section: "Eligibility Criteria",
              type: "mandatory",
              chunk_type: "text"
            }
```

---

### 3.2 — Retrieval (How we find relevant information)

When Agent 1 or Agent 2 needs information, they use **hybrid retrieval**:

```mermaid
graph TB
    Q["Query: What is the minimum turnover requirement?"]
    
    Q --> SEM[Semantic Search]
    Q --> META[Metadata Filter]
    
    SEM --> |"Find chunks with similar MEANING"| VS[(ChromaDB)]
    META --> |"Filter by section='Eligibility'"| VS
    
    VS --> RANK[Re-Ranker]
    RANK --> TOP["Top 5-10 Most Relevant Chunks"]
    
    TOP --> LLM["Ollama LLM + Chunks = Grounded Answer"]
```

**Two search strategies combined:**

| Strategy | How It Works | When It's Best |
|----------|-------------|----------------|
| **Semantic Search** | Finds chunks with similar *meaning* to the query (even if different words) | "What's the financial requirement?" finds "turnover criteria" |
| **Metadata Filter** | Filters by section, page, type, mandatory/optional | "Show all mandatory clauses" — exact metadata match |

**Result**: We get chunks that are both **semantically relevant** AND **structurally correct**.

---

### 3.3 — Generation (How answers are produced)

```mermaid
graph LR
    CONTEXT["Retrieved Chunks<br/>(with page refs)"] --> PROMPT[Structured Prompt]
    SYSTEM["System Instructions<br/>(role, rules, format)"] --> PROMPT
    PROMPT --> OLLAMA["Ollama LLM<br/>(llama3 / mistral)"]
    OLLAMA --> RAW[Raw Output]
    RAW --> PARSE_OUT[Pydantic Parser]
    PARSE_OUT --> VALIDATED["Validated Structured Output<br/>(with citations)"]
```

**The prompt is engineered to enforce:**
- Only use provided context
- Cite page numbers for every claim
- Say "not stated" if information is missing
- Output in strict JSON schema

---

## 4. Agent 1 Architecture — Tender Intelligence Engine

Agent 1 is a **LangGraph state machine** — a directed graph where each node is a specialized analysis step:

```mermaid
stateDiagram-v2
    [*] --> ParseDocument
    ParseDocument --> ExtractInformation
    ExtractInformation --> AnalyzeCompliance
    AnalyzeCompliance --> AssessRisks
    AssessRisks --> EvaluateBusiness
    EvaluateBusiness --> DecideGoNoGo
    DecideGoNoGo --> BuildKnowledgeBase
    BuildKnowledgeBase --> ValidateOutput
    ValidateOutput --> [*]: Pass ✅
    ValidateOutput --> ExtractInformation: Fail ❌ (retry)
```

### How Each Node Works:

#### Node 1: Parse Document
```
Input:  Raw uploaded file
Action: Parse all formats → structured pages → detect hierarchy
Output: ProcessedDocument with page-tagged content & structure map
Tool:   Multi-format parser (no LLM needed — pure code)
```

#### Node 2: Extract Information
```
Input:  ProcessedDocument + all chunks
Action: LLM reads chunks section-by-section, extracts 30+ categories
Output: Structured extraction (metadata, scope, eligibility, SLAs, etc.)
Tool:   Ollama LLM with extraction prompt + Pydantic schema enforcement

Categories extracted:
┌─────────────────────┬──────────────────────┬────────────────────────┐
│ Tender Metadata     │ Scope & Deliverables │ Commercial Terms       │
│ Issuing Authority   │ SLA/OLA Requirements │ Payment Milestones     │
│ Submission Deadline │ Eligibility Criteria │ Penalties & LD Clauses │
│ Bid Validity        │ Turnover Req.        │ IP Ownership           │
│ Tender Reference #  │ Certification Req.   │ Liability Clauses      │
│ Bid Format          │ Experience Req.      │ Warranty Obligations   │
│ Evaluation Method   │ Staffing Req.        │ Termination Clauses    │
│ Annexure List       │ Technical Req.       │ Renewal Clauses        │
│ Pricing Structure   │ Infrastructure Req.  │ Confidentiality        │
└─────────────────────┴──────────────────────┴────────────────────────┘
```

#### Node 3: Analyze Compliance
```
Input:  Extracted requirements
Action: LLM classifies each requirement as mandatory/optional/conditional
Output: ComplianceChecklist with tags and page references
Tool:   Ollama LLM with compliance analysis prompt
```

#### Node 4: Assess Risks
```
Input:  All extracted data + compliance gaps
Action: LLM identifies risks across 6 categories
Output: List of RiskItems with severity, impact, mitigation
Tool:   Ollama LLM with risk assessment prompt

Risk Categories:
┌──────────┬────────────────────────────────────────────────────┐
│ Category │ What We Look For                                  │
├──────────┼────────────────────────────────────────────────────┤
│ Commercial│ Thin margins, aggressive pricing, LD clauses     │
│ Legal     │ Unlimited liability, unfavorable IP terms         │
│ Delivery  │ Unrealistic timelines, resource constraints       │
│ Timeline  │ Tight deadlines, parallel deliverables            │
│ Resource  │ Specialized skills needed, high staffing demands  │
│ Compliance│ Missing certifications, gap in eligibility        │
└──────────┴────────────────────────────────────────────────────┘
```

#### Node 5: Evaluate Business
```
Input:  Full extraction + risk analysis
Action: LLM assesses strategic fit, revenue opportunity, feasibility
Output: BusinessAssessment with scores
Tool:   Ollama LLM with business evaluation prompt
```

#### Node 6: Decide Go/No-Go
```
Input:  Everything above
Action: LLM makes final recommendation with confidence score
Output: GO | NO_GO | HOLD + rationale + mandatory conditions
Tool:   Ollama LLM with decision prompt
```

#### Node 7: Build Knowledge Base
```
Input:  All structured outputs
Action: Package findings into searchable knowledge base for Agent 2
Output: Indexed knowledge entries in ChromaDB + PostgreSQL
Tool:   Code-only (no LLM) — data transformation
```

#### Node 8: Validate Output
```
Input:  Complete analysis output
Action: Check schema completeness, verify page refs exist, detect gaps
Output: Pass → done | Fail → retry extraction (max 2 retries)
Tool:   Code-only validation + optional LLM consistency check
```

### Agent 1 State — What flows through the graph:

```python
class Agent1State:
    # Input
    tender_id: str
    document: ProcessedDocument
    
    # Progressively filled by each node
    tender_metadata: TenderMetadata           # Node 2
    scope_deliverables: ScopeAndDeliverables   # Node 2
    eligibility: EligibilityRequirements       # Node 2
    commercial_terms: CommercialTerms          # Node 2
    evaluation_method: EvaluationMethodology   # Node 2
    compliance_checklist: List[ComplianceItem]  # Node 3
    risks: List[RiskItem]                      # Node 4
    business_assessment: BusinessAssessment    # Node 5
    go_no_go: GoNoGoDecision                   # Node 6
    knowledge_base: KnowledgeBase              # Node 7
    
    # Traceability
    traceability_refs: List[TraceabilityRef]
    clarifications_needed: List[Clarification]
    errors: List[str]
    iteration_count: int  # For retry logic
```

---

## 5. Agent 2 Architecture — Q&A Knowledge Assistant

Agent 2 is a **RAG-powered Q&A agent** that answers questions using ONLY the knowledge base built by Agent 1:

```mermaid
stateDiagram-v2
    [*] --> ClassifyQuery
    ClassifyQuery --> RetrieveContext
    RetrieveContext --> GenerateAnswer
    GenerateAnswer --> ValidateResponse
    ValidateResponse --> [*]: Grounded ✅
    ValidateResponse --> Unavailable: Not Found
    Unavailable --> [*]
```

### How Agent 2 Answers a Question:

```
User Question: "What certifications do we need for this tender?"
        │
        ▼
┌─ Step 1: CLASSIFY ──────────────────────────────────────────┐
│  Query Type: "eligibility"                                   │
│  Sub-type: "certifications"                                  │
│  This helps us target the right sections in retrieval        │
└──────────────────────────────────────────────────────────────┘
        │
        ▼
┌─ Step 2: RETRIEVE ──────────────────────────────────────────┐
│  Strategy A: Semantic search for "certifications required"   │
│  Strategy B: Metadata filter section="Eligibility Criteria"  │
│  Strategy C: Check Agent 1's structured eligibility output   │
│                                                              │
│  Result: 6 relevant chunks found                             │
│    Chunk 1: Page 14 - "ISO 27001 mandatory" (score: 0.94)   │
│    Chunk 2: Page 15 - "CMMI Level 3 required" (score: 0.91) │
│    Chunk 3: Page 14 - "ISO 9001 preferred" (score: 0.87)    │
│    ...                                                       │
└──────────────────────────────────────────────────────────────┘
        │
        ▼
┌─ Step 3: GENERATE ──────────────────────────────────────────┐
│  Prompt to Ollama:                                           │
│  "Using ONLY the following context, answer the question.     │
│   Cite page numbers. If not found, say 'not stated'."       │
│                                                              │
│  [Context: Chunk 1, 2, 3...]                                │
│  [Question: What certifications do we need?]                 │
│                                                              │
│  LLM Output:                                                 │
│  "The tender requires the following certifications:          │
│   1. ISO 27001 (mandatory) — Page 14                        │
│   2. CMMI Level 3 or above (mandatory) — Page 15            │
│   3. ISO 9001 (preferred, not mandatory) — Page 14"         │
└──────────────────────────────────────────────────────────────┘
        │
        ▼
┌─ Step 4: VALIDATE ──────────────────────────────────────────┐
│  ✅ All cited pages exist in the document                    │
│  ✅ Claims match retrieved chunks                            │
│  ✅ Confidence: 0.92 (High)                                  │
│  ⚠️ Ambiguity: CMMI level "3 or above" — unclear if         │
│     Level 5 preferred                                        │
│                                                              │
│  Final Response:                                             │
│  {                                                           │
│    answer: "...",                                             │
│    page_references: [14, 15],                                │
│    confidence: 0.92,                                         │
│    ambiguities: ["CMMI level preference unclear"]            │
│  }                                                           │
└──────────────────────────────────────────────────────────────┘
```

---

## 6. Technology Stack (Updated — Fully Local)

| Layer | Technology | Why |
|-------|-----------|-----|
| **LLM** | **Ollama** (llama3.1 8B / mistral 7B) | Runs 100% local, no API keys, free, private |
| **Embeddings** | **Ollama** (nomic-embed-text) | Local embeddings, 768-dim, fast |
| **Vector Store** | **ChromaDB** | Embedded, no server needed, great Python API |
| **Backend** | **FastAPI** (Python 3.11+) | Async, typed, auto-docs, WebSocket |
| **Agent Framework** | **LangGraph** | Deterministic multi-agent state machines |
| **Database** | **SQLite** (via SQLAlchemy) | Zero config, file-based, standalone |
| **Task Queue** | **Threading + asyncio** | No Redis needed — simpler standalone |
| **Frontend** | **Next.js 14** | Premium UI with SSR |
| **PDF** | PyMuPDF + pdfplumber | Tables + layout-aware extraction |
| **DOCX** | python-docx | Word document parsing |
| **XLSX/CSV** | openpyxl + pandas | Spreadsheet parsing |
| **PPTX** | python-pptx | PowerPoint parsing |
| **Images/OCR** | Tesseract + Pillow | Scanned document support |
| **RTF/TXT** | striprtf + built-in | Plain text formats |

> [!TIP]
> **Why Ollama?** It runs LLMs locally with a simple API (`localhost:11434`). Install once, pull a model (`ollama pull llama3.1`), and you have a private, free LLM. No API keys. No data leaves your machine.

---

## 7. Complete Data Flow — End to End

### 7.1 Full Analysis Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Next.js Frontend
    participant API as FastAPI Backend
    participant Parser as Document Parser
    participant Chunker as Semantic Chunker
    participant Embedder as Ollama Embeddings
    participant VDB as ChromaDB
    participant A1 as Agent 1 (LangGraph)
    participant LLM as Ollama LLM
    participant DB as SQLite

    User->>UI: Upload tender.pdf
    UI->>API: POST /api/tenders/upload
    API->>DB: Create tender record (status: processing)
    API-->>UI: 202 Accepted
    
    Note over API,LLM: Background Processing Begins
    
    API->>Parser: Parse document
    Parser->>Parser: Detect format (PDF)
    Parser->>Parser: Extract text + tables per page
    Parser->>Parser: Build section hierarchy
    Parser-->>API: ProcessedDocument (pages, tables, structure)
    
    API->>Chunker: Chunk document
    Chunker->>Chunker: Split by sections
    Chunker->>Chunker: Split by paragraphs (max 1000 tokens)
    Chunker->>Chunker: Preserve tables intact
    Chunker->>Chunker: Add metadata (page, section, type)
    Chunker-->>API: List[DocumentChunk] (~200 chunks for 100pg doc)
    
    API->>Embedder: Embed all chunks
    Embedder->>LLM: nomic-embed-text (batch)
    LLM-->>Embedder: 768-dim vectors
    Embedder->>VDB: Store chunks + vectors + metadata
    
    Note over A1,LLM: Agent 1 Pipeline Begins
    
    API->>A1: Start analysis (tender_id)
    
    A1->>VDB: Retrieve ALL chunks (full document)
    A1->>LLM: Extract tender metadata
    LLM-->>A1: TenderMetadata (with page refs)
    
    A1->>LLM: Extract scope & deliverables
    LLM-->>A1: ScopeAndDeliverables (with page refs)
    
    A1->>LLM: Extract eligibility criteria
    LLM-->>A1: EligibilityRequirements (with page refs)
    
    A1->>LLM: Extract commercial terms
    LLM-->>A1: CommercialTerms (with page refs)
    
    A1->>LLM: Analyze compliance requirements
    LLM-->>A1: ComplianceChecklist (mandatory/optional tags)
    
    A1->>LLM: Assess risks
    LLM-->>A1: List[RiskItem] (severity, impact, mitigation)
    
    A1->>LLM: Evaluate business viability
    LLM-->>A1: BusinessAssessment (scores)
    
    A1->>LLM: Make Go/No-Go decision
    LLM-->>A1: GoNoGoDecision (GO/NO_GO/HOLD + confidence)
    
    A1->>VDB: Store knowledge base entries
    A1->>DB: Store full analysis results
    A1-->>UI: WebSocket: Analysis complete ✅
    
    User->>UI: View analysis report
    UI->>API: GET /api/analysis/{tender_id}
    API->>DB: Fetch analysis
    API-->>UI: Full structured report (13 sections)
```

### 7.2 Q&A Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Chat Interface
    participant WS as WebSocket
    participant A2 as Agent 2 (LangGraph)
    participant VDB as ChromaDB
    participant DB as SQLite
    participant LLM as Ollama LLM

    User->>UI: "What are the penalty clauses?"
    UI->>WS: Send question
    
    WS->>A2: Process question
    
    A2->>LLM: Classify query type
    LLM-->>A2: Type: "commercial_terms.penalties"
    
    A2->>VDB: Semantic search: "penalty clauses"
    A2->>VDB: Metadata filter: section contains "penalty" OR "commercial"
    VDB-->>A2: Top 8 relevant chunks (with scores)
    
    A2->>DB: Fetch Agent 1's commercial_terms analysis
    DB-->>A2: Structured penalty data (if available)
    
    A2->>LLM: Generate answer from chunks + structured data
    Note over A2,LLM: "Using ONLY this context, answer...<br/>Cite pages. Say 'not stated' if missing."
    
    LLM-->>A2: Raw answer with citations
    
    A2->>A2: Validate: Do cited pages exist?
    A2->>A2: Validate: Do claims match chunks?
    A2->>A2: Score confidence
    
    A2->>DB: Log Q&A session
    
    A2-->>WS: Stream response tokens
    WS-->>UI: Display answer with page refs
```

---

## 8. How the Two Agents Communicate

Agent 1 and Agent 2 don't talk directly. Instead, Agent 1 **builds a structured knowledge base** that Agent 2 **queries**:

```
┌──────────────────────────────────────────────────────────────┐
│                     SHARED KNOWLEDGE LAYER                    │
│                                                              │
│  ┌────────────┐    writes     ┌───────────────────────────┐ │
│  │  Agent 1   │ ──────────►   │  ChromaDB Vector Store    │ │
│  │  (Analyst) │               │  • Document chunks        │ │
│  └────────────┘               │  • Embeddings             │ │
│                               │  • Page references        │ │
│                               │  • Section hierarchy      │ │
│  ┌────────────┐    reads      │  • Clause tags            │ │
│  │  Agent 2   │ ◄──────────   │                           │ │
│  │  (Q&A)     │               └───────────────────────────┘ │
│  └────────────┘                                              │
│                    writes     ┌───────────────────────────┐ │
│  ┌────────────┐ ──────────►   │  SQLite Database          │ │
│  │  Agent 1   │               │  • Structured analysis    │ │
│  └────────────┘               │  • Go/No-Go decision      │ │
│                               │  • Compliance checklist   │ │
│  ┌────────────┐    reads      │  • Risk assessments       │ │
│  │  Agent 2   │ ◄──────────   │  • Business assessment    │ │
│  └────────────┘               └───────────────────────────┘ │
│                                                              │
│  Agent 2 gets the BEST of both worlds:                       │
│  • Semantic search on raw document (ChromaDB)                │
│  • Pre-analyzed structured data (SQLite)                     │
└──────────────────────────────────────────────────────────────┘
```

---

## 9. Ollama Integration Architecture

```mermaid
graph TB
    subgraph "Ollama Server (localhost:11434)"
        LLM1["llama3.1:8b<br/>(Analysis & QA)"]
        EMB1["nomic-embed-text<br/>(Embeddings)"]
    end

    subgraph "TenderSphere Backend"
        SVC["LLM Service Layer"]
        SVC -->|"POST /api/generate"| LLM1
        SVC -->|"POST /api/embeddings"| EMB1
        
        A1_NODES["Agent 1 Nodes"] --> SVC
        A2_NODES["Agent 2 Nodes"] --> SVC
        EMBEDDER["Embedding Pipeline"] --> SVC
    end

    subgraph "Abstraction Layer"
        ADAPTER["OllamaAdapter"]
        ADAPTER -->|"generate(prompt, schema)"| SVC
        ADAPTER -->|"embed(text)"| SVC
        
        NOTE["Swappable: Could switch to<br/>Gemini/OpenAI later by<br/>changing just this adapter"]
    end
```

**Model Recommendations:**

| Use Case | Model | Size | Why |
|----------|-------|------|-----|
| **Analysis & Q&A** | `llama3.1:8b` | ~4.7 GB | Best balance of quality & speed for 8B class |
| **Alternative** | `mistral:7b` | ~4.1 GB | Slightly faster, great for structured output |
| **Heavy Analysis** | `llama3.1:70b` | ~40 GB | If you have a GPU with 48GB+ VRAM |
| **Embeddings** | `nomic-embed-text` | ~274 MB | Excellent quality, fast, small |

> [!NOTE]
> **Minimum Hardware**: 16GB RAM, any modern CPU. **Recommended**: 32GB RAM + NVIDIA GPU with 8GB+ VRAM for faster inference.

---

## 10. Updated File Structure

```
c:\Users\Utsav\Desktop\TM\
├── README.md
├── .env.example
├── setup.py                      # One-command setup script
│
├── backend/
│   ├── main.py                   # FastAPI entry point
│   ├── config.py                 # Settings (Ollama URL, model names, etc.)
│   ├── requirements.txt
│   │
│   ├── api/
│   │   ├── routes/
│   │   │   ├── tenders.py        # Upload, list, delete tenders
│   │   │   ├── analysis.py       # Trigger & fetch analysis
│   │   │   ├── qa.py             # Q&A endpoint + WebSocket
│   │   │   └── dashboard.py      # Stats & analytics
│   │   └── schemas/
│   │       ├── tender_schemas.py
│   │       ├── analysis_schemas.py
│   │       └── qa_schemas.py
│   │
│   ├── agents/
│   │   ├── llm_service.py        # Ollama adapter (swappable)
│   │   ├── agent1/
│   │   │   ├── graph.py          # LangGraph state machine
│   │   │   ├── state.py          # Agent1State TypedDict
│   │   │   ├── schemas.py        # 13 output Pydantic models
│   │   │   ├── nodes/
│   │   │   │   ├── parse_document.py
│   │   │   │   ├── extract_information.py
│   │   │   │   ├── analyze_compliance.py
│   │   │   │   ├── assess_risks.py
│   │   │   │   ├── evaluate_business.py
│   │   │   │   ├── decide_go_nogo.py
│   │   │   │   ├── build_knowledge_base.py
│   │   │   │   └── validate_output.py
│   │   │   └── prompts/
│   │   │       ├── extraction.py
│   │   │       ├── compliance.py
│   │   │       ├── risk.py
│   │   │       ├── business.py
│   │   │       ├── decision.py
│   │   │       └── validation.py
│   │   │
│   │   └── agent2/
│   │       ├── graph.py
│   │       ├── state.py
│   │       ├── nodes/
│   │       │   ├── classify_query.py
│   │       │   ├── retrieve_context.py
│   │       │   ├── generate_answer.py
│   │       │   └── validate_response.py
│   │       └── prompts/
│   │           ├── classification.py
│   │           ├── answer.py
│   │           └── validation.py
│   │
│   ├── ingestion/
│   │   ├── parser.py             # Universal multi-format parser
│   │   ├── pdf_parser.py         # PDF-specific logic
│   │   ├── docx_parser.py        # DOCX-specific logic
│   │   ├── xlsx_parser.py        # Excel/CSV logic
│   │   ├── pptx_parser.py        # PowerPoint logic
│   │   ├── ocr_parser.py         # Image/scanned doc OCR
│   │   ├── text_parser.py        # TXT/RTF logic
│   │   ├── chunker.py            # Semantic chunking engine
│   │   ├── embedder.py           # Ollama embedding pipeline
│   │   └── schemas.py            # DocumentPage, DocumentChunk, etc.
│   │
│   ├── knowledge/
│   │   ├── vector_store.py       # ChromaDB wrapper
│   │   └── knowledge_base.py     # Structured KB manager
│   │
│   ├── db/
│   │   ├── models.py             # SQLAlchemy ORM models
│   │   ├── database.py           # SQLite engine & sessions
│   │   └── migrations/           # Alembic (if needed)
│   │
│   ├── services/
│   │   ├── tender_service.py
│   │   ├── analysis_service.py
│   │   ├── qa_service.py
│   │   └── document_processor.py
│   │
│   └── core/
│       ├── exceptions.py
│       └── middleware.py
│
├── frontend/
│   ├── package.json
│   ├── next.config.js
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx              # Dashboard
│   │   ├── upload/page.tsx       # Upload tender
│   │   ├── analysis/[id]/page.tsx # Analysis report
│   │   ├── qa/[id]/page.tsx      # Q&A chat
│   │   └── tenders/page.tsx      # All tenders list
│   ├── components/               # Reusable UI components
│   ├── styles/                   # CSS modules
│   └── lib/                      # API client, types, utils
│
├── data/
│   ├── uploads/                  # Uploaded documents
│   ├── tendersphere.db           # SQLite database
│   └── chroma/                   # ChromaDB persistence
│
└── tests/
    ├── test_ingestion/
    ├── test_agents/
    └── test_api/
```

---

## 11. Key Design Decisions (Updated)

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **LLM** | Ollama (local) | Privacy, no cost, no API keys, offline-capable |
| **Database** | SQLite (not PostgreSQL) | Zero-config, file-based, perfect for standalone |
| **Task Queue** | Python threading (not Celery/Redis) | No external services needed |
| **Vector Store** | ChromaDB (embedded) | No server process, file-based persistence |
| **File Formats** | ALL (PDF, DOCX, XLSX, PPTX, images, TXT, RTF, CSV) | Maximum flexibility |
| **Auth** | None for v1 | Local standalone — security via OS-level access |
| **Deployment** | `python main.py` + `npm run dev` | Simple, no Docker required |

---

## Verification Plan

### Automated Tests
```bash
# Backend tests
cd backend && pytest tests/ -v

# Type checking
cd backend && mypy .
cd frontend && npx tsc --noEmit
```

### Manual Verification
1. Upload a multi-format tender (PDF with tables, DOCX annexures)
2. Verify all 13 analysis sections are populated with page references
3. Ask 10+ questions via Agent 2, verify grounded answers with citations
4. Confirm "not stated" responses for genuinely missing information
5. Test with a scanned PDF to verify OCR pipeline
