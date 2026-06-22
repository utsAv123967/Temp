# TenderSphere — Platform Design Document

### Enterprise-Grade Multi-Agent Bid Intelligence System

---

# PART 1: THE PROBLEM

---

## 1.1 What Happens Today

When TechM receives a tender/RFP/EOI/RFQ document, here's what happens:

```
Day 1:  Bid Manager receives 180-page PDF from procurement portal
Day 1:  Forwards to 4-5 people: legal, finance, delivery, solution architect
Day 2:  Each person reads their portion (often re-reading overlapping sections)
Day 3:  Informal discussions — "Did you see the LD clause on page 78?"
Day 4:  Someone discovers a hidden eligibility requirement on page 112
Day 5:  Team debates Go/No-Go in a meeting with incomplete information
Day 6:  Decision made — often based on gut feeling + partial analysis
Day 7:  If GO → scramble to find all compliance requirements for proposal

Total: 5-7 days of senior talent burned on document reading
Accuracy: ~60-70% of critical information actually captured
Risk: Hidden clauses missed → project losses post-award
```

## 1.2 The Five Core Problems

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Problem 1: INFORMATION OVERLOAD                                │
│  ───────────────────────────                                    │
│  100-300 page documents with dense legal/technical language.     │
│  No human can absorb all of it accurately. Critical details     │
│  get buried in annexures, footnotes, and cross-references.      │
│                                                                 │
│  Problem 2: SCATTERED REQUIREMENTS                              │
│  ──────────────────────────────                                 │
│  The same topic appears in 5 different sections. Eligibility    │
│  criteria in the intro, scope section, evaluation section,      │
│  and annexures. No single place to find "everything about X".   │
│                                                                 │
│  Problem 3: NO STRUCTURED OUTPUT                                │
│  ────────────────────────────                                   │
│  Analysis lives in emails, sticky notes, and meeting minutes.   │
│  No standardized format. No traceability. No audit trail.       │
│  When someone asks "why did we bid on this?" — no clear answer. │
│                                                                 │
│  Problem 4: REPEATED QUESTIONS                                  │
│  ─────────────────────────                                      │
│  5 different people ask the same questions about the same       │
│  tender. "What's the submission deadline?" gets looked up       │
│  10 times by 10 people. Zero knowledge reuse.                   │
│                                                                 │
│  Problem 5: INCONSISTENT DECISIONS                              │
│  ──────────────────────────────                                 │
│  Go/No-Go depends on who reads the document. Different people   │
│  weigh different factors. No scoring framework. No consistency   │
│  across opportunities. No way to learn from past decisions.     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 1.3 What a Solution Must Achieve

```
INPUT:  Any tender document (any format, any length)
        ↓
OUTPUT: 
  1. Complete structured analysis (not a vague summary)
  2. Every requirement tagged as mandatory/optional
  3. All risks identified with severity and mitigation
  4. Clear Go/No-Go recommendation with reasoning
  5. An always-available Q&A system for the team
  6. Full traceability — every claim linked to source page
  7. Zero hallucination — never invent information
```

---

# PART 2: THE SOLUTION — TENDERSPHERE

---

## 2.1 The Core Idea

TenderSphere is **two AI agents working in sequence**:

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   AGENT 1 reads the entire document once.                   │
│   It produces a complete, structured, traceable analysis.   │
│   It builds a searchable knowledge base.                    │
│   It recommends GO / NO_GO / HOLD.                         │
│                                                             │
│   Then...                                                   │
│                                                             │
│   AGENT 2 uses that knowledge base to answer questions.     │
│   Any stakeholder can ask anything about the tender.        │
│   Answers are grounded, cited, and verified.                │
│   It never makes things up.                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Agent 1** is like hiring a world-class bid analyst who reads the entire document, highlights every important clause, maps every risk, and writes a 15-page executive brief. But it does it in **15 minutes instead of 5 days**.

**Agent 2** is like having that analyst sitting next to every team member, available 24/7 to answer "What does clause 12.4 say?" or "Do we meet the turnover requirement?" — with exact page citations.

## 2.2 Design Principles

```
1. ACCURACY OVER SPEED
   Better to take 20 minutes and be right than 2 minutes and miss something.
   Every claim must trace to a source page.

2. SILENCE OVER FABRICATION
   If information isn't in the document, say "not stated."
   Never guess. Never assume. Never fill gaps with plausible fiction.

3. STRUCTURE OVER PROSE  
   A checklist of 45 compliance items is more useful than a 3-page paragraph.
   Structured data enables dashboards, filtering, and comparison.

4. COMPLETENESS OVER BREVITY
   Extract ALL mandatory requirements, not just the obvious ones.
   Scan the ENTIRE document, not just named sections.

5. SEPARATION OF CONCERNS
   Facts extracted from the document stay separate from
   inferences made by the AI, which stay separate from
   recommendations. The user always knows which is which.

6. FULL PRIVACY
   Everything runs locally. No document data leaves the machine.
   Use local LLMs via Ollama. No cloud APIs. No telemetry.
```

---

# PART 3: THE RAG PIPELINE — COMPLETE MECHANICS

---

## 3.1 What Is RAG and Why Do We Need It?

**The fundamental constraint**: A large language model cannot "read" a 200-page document in one go. Even models with large context windows suffer from the "lost in the middle" problem — they pay attention to the beginning and end but miss details buried in the middle.

**RAG (Retrieval-Augmented Generation)** solves this:

```
WITHOUT RAG:
  "Here's a 200-page document. What's the submission deadline?"
  → LLM tries to process 120,000 tokens at once
  → Misses details, hallucinates, gives vague answers
  → Slow, expensive, unreliable

WITH RAG:
  Step 1: Break document into 200 small chunks
  Step 2: Convert each chunk into a mathematical vector
  Step 3: Store vectors in a searchable database
  Step 4: When asked about "submission deadline," find the 5 most 
          relevant chunks using vector similarity
  Step 5: Give ONLY those 5 chunks to the LLM as context
  → LLM reads 5 small pieces instead of 200 pages
  → Focused, accurate, traceable, fast
```

## 3.2 The Four Stages of Our RAG Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  STAGE 1: INGEST                                                │
│  ─────────────                                                  │
│  Accept any document format → convert to structured text        │
│  with page numbers, tables, and detected headings               │
│                                                                 │
│  STAGE 2: CHUNK                                                 │
│  ────────────                                                   │
│  Break structured text into intelligent pieces that             │
│  preserve meaning, context, and document hierarchy              │
│                                                                 │
│  STAGE 3: EMBED & INDEX                                         │
│  ───────────────────                                            │
│  Convert each chunk into a vector and store in a                │
│  searchable vector database with rich metadata                  │
│                                                                 │
│  STAGE 4: RETRIEVE & GENERATE                                   │
│  ─────────────────────────                                      │
│  Find relevant chunks for a question → feed to LLM →           │
│  generate grounded answer with citations                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### STAGE 1: INGEST — Turning Any Document Into Structured Text

**The challenge**: Tender documents come in every format imaginable. PDF is most common, but annexures might be in Excel, supporting documents in Word, site photos as images, and presentations as PowerPoint. Some PDFs are scanned paper — just images of text.

**Our approach**: A universal parser that auto-detects format and extracts content with page-level tracking.

```
What the parser does for each format:

PDF (most common):
  → Extract text blocks preserving reading order
  → Detect and extract tables as structured data (rows/columns)
  → Identify bold/large text as headings
  → Track page boundaries precisely
  → For scanned pages: run OCR to convert images to text
  → Handle multi-column layouts (common in government tenders)
  → Extract embedded images and their captions

Word (DOCX):
  → Extract paragraphs with their heading levels (H1, H2, H3)
  → Extract tables with row/column structure
  → Map Word sections to page equivalents
  → Preserve bullet lists and numbered lists

Excel (XLSX/CSV):
  → Each sheet becomes a "section"
  → Tables are preserved as structured data
  → Formulas are evaluated to their values
  → Column headers become field names

PowerPoint (PPTX):
  → Each slide becomes a "page"
  → Extract text from all text boxes
  → Extract tables and charts (as text descriptions)
  → Speaker notes extracted as supplementary content

Images (PNG/JPG/TIFF):
  → OCR (Optical Character Recognition) to extract text
  → Multiple languages supported
  → Table detection in scanned documents

Plain Text (TXT/RTF):
  → Direct text extraction
  → Paragraph boundary detection
  → RTF formatting stripped, text preserved
```

**The output of ingestion**: A standardized internal representation regardless of input format.

```
For a 150-page tender PDF, the output is:

Page 1:
  heading: "TENDER NOTICE"
  text: "Government of India, Ministry of Electronics..."
  tables: []
  is_scanned: false

Page 2:
  heading: "TABLE OF CONTENTS"
  text: "1. Introduction.....5\n2. Scope.....12\n..."
  tables: []
  
Page 45:
  heading: "DELIVERABLES SCHEDULE"
  text: "The following deliverables shall be submitted..."
  tables: [
    {
      headers: ["Deliverable", "Timeline", "Phase"],
      rows: [
        ["SRS Document", "Week 4", "Phase 1"],
        ["Prototype", "Week 8", "Phase 1"],
        ...
      ]
    }
  ]

...and so on for all 150 pages
```

### STAGE 2: CHUNK — Breaking Documents Intelligently

**The challenge**: We need to break the document into pieces small enough for the LLM to process, but each piece must be self-contained and meaningful. Bad chunking = bad retrieval = bad answers.

**What makes chunking hard**:

```
PROBLEM 1: Naive splitting destroys meaning

  Bad chunk boundary:
  "...the bidder must have a minimum annual turnover of"
  ──── chunk break ────
  "Rs 100 crore for each of the last three financial years."

  If we retrieve only Chunk 1, we know there's a turnover 
  requirement but not the amount. If we retrieve only Chunk 2,
  we see "Rs 100 crore" but don't know what it refers to.


PROBLEM 2: Tables must stay together

  Bad: Splitting a pricing table in the middle of a row
  Good: Keep the entire table as one chunk (even if it's large)


PROBLEM 3: Context from headings is lost

  Bad chunk: "The vendor shall provide 24x7 support."
  → Support for what? Network? Application? Helpdesk?
  
  Good chunk: "[Section 5.3: Network Operations Support] 
               The vendor shall provide 24x7 support."
  → Now we know it's about network operations


PROBLEM 4: Cross-references need context

  "As per the requirements in Section 3.2 above, the bidder..."
  → This chunk is meaningless without Section 3.2
```

**Our chunking strategy** (5 rules):

```
RULE 1: SECTION-FIRST SPLITTING
  ─────────────────────────────
  Never mix content from different sections in one chunk.
  If "Scope of Work" ends on page 28 and "Eligibility" starts 
  on page 29, the chunk boundary MUST be between pages 28 and 29.
  
  This preserves topical coherence — a chunk about scope will 
  never contain eligibility criteria.


RULE 2: PARAGRAPH-LEVEL SPLITTING WITHIN SECTIONS
  ────────────────────────────────────────────────
  Within a section, split at natural paragraph boundaries.
  A paragraph is a complete thought — splitting within a paragraph 
  often breaks the meaning.
  
  Target chunk size: ~800-1000 tokens (~600-750 words)
  This fits comfortably in LLM context with room for the prompt.


RULE 3: OVERLAP BETWEEN CHUNKS
  ────────────────────────────
  Each chunk overlaps with the previous and next chunk by ~150 tokens.
  
  Why? Consider a requirement that spans two paragraphs:
  
  Paragraph A: "The bidder must demonstrate experience in 
                managing IT infrastructure for organizations 
                with at least 5000 users..."
  
  Paragraph B: "...across a minimum of 3 geographic locations.
                Supporting documents for such experience must 
                be submitted as per Annexure-D."
  
  Without overlap: Chunk 1 has "5000 users" but misses "3 locations"
                   Chunk 2 has "3 locations" but misses "5000 users"
  
  With overlap: Both chunks contain the full requirement.


RULE 4: TABLES ARE ATOMIC
  ───────────────────────
  A table is NEVER split. Even if a table is 2000 tokens (larger than 
  our target), it stays as one chunk. Tables lose all meaning when split.
  
  The table chunk includes:
  - The section heading it belongs to
  - Any paragraph immediately before it (usually describes the table)
  - The full table data
  - Any footnotes/notes below the table


RULE 5: HEADING INHERITANCE
  ────────────────────────
  Every chunk carries its section heading, even if the heading was 
  10 pages earlier. This means:
  
  Chunk from page 35:
  "[Section 4: Technical Requirements > 4.3: Infrastructure]
   The data center must be Tier-III certified with N+1 redundancy..."
  
  Even though "Section 4: Technical Requirements" started on page 30 
  and "4.3: Infrastructure" started on page 34, the chunk on page 35 
  carries both headings. This provides critical context for retrieval 
  and for the LLM.
```

**What each chunk looks like after processing**:

```
Chunk #42:
  ┌──────────────────────────────────────────────────────────┐
  │  Text: "[Section 3: Eligibility > 3.2: Financial]        │
  │         The bidder should have annual turnover of not     │
  │         less than Rs. 100 crore in each of the last      │
  │         three financial years as per audited financial    │
  │         statements. Copies of audited balance sheets     │
  │         and P&L statements must be submitted."           │
  │                                                          │
  │  Metadata:                                               │
  │    page_numbers: [30]                                    │
  │    section: "Eligibility Criteria"                       │
  │    parent_section: "Section 3: Pre-Qualification"        │
  │    chunk_type: "text"                                    │
  │    chunk_index: 42 (position in document)                │
  │    is_mandatory: true (detected from "must be submitted")│
  │    detected_topics: ["financial", "turnover", "audit"]   │
  └──────────────────────────────────────────────────────────┘
```

**For a typical 150-page tender**: ~180-250 chunks produced.


### STAGE 3: EMBED & INDEX — Making Chunks Searchable

**The concept**: Every chunk gets converted into a **vector** — a list of 768 numbers that represent the *meaning* of the text. Texts with similar meanings produce similar vectors, even if they use completely different words.

```
How embedding captures meaning:

  "Annual turnover of Rs 100 crore"
       → Vector A: [0.23, -0.15, 0.89, ...]
  
  "Revenue of one billion rupees per year"
       → Vector B: [0.21, -0.14, 0.87, ...]
  
  "The project timeline is 24 months"
       → Vector C: [-0.45, 0.72, 0.11, ...]

  Vectors A and B are CLOSE (similar meaning)
  Vector C is FAR from A and B (different topic)
  
  Cosine similarity:
    A ↔ B = 0.96  (very similar — same topic, different words)
    A ↔ C = 0.23  (very different — unrelated topics)
```

**Why this matters for tender analysis**:

A user might ask: "What's the financial requirement?"
But the document says: "Minimum annual turnover of Rs 100 crore"

These use completely different words. Keyword search ("financial requirement") would NOT find "annual turnover." But vector similarity would, because they *mean* the same thing.

**The embedding model**: We use `nomic-embed-text` running locally through Ollama. It's small (274 MB), fast, and produces high-quality 768-dimensional vectors.

**The vector database**: ChromaDB stores all vectors with their metadata. It runs as an embedded library — no separate server needed. Data persists to disk automatically.

**What the index looks like**:

```
ChromaDB Collection: "tender_001"

┌──────────┬───────────────────────────────┬──────────────────┬───────────────┐
│ Chunk ID │ Vector (768 dims)             │ Key Metadata     │ Source Text   │
├──────────┼───────────────────────────────┼──────────────────┼───────────────┤
│ chunk_01 │ [0.12, -0.34, 0.56, ...]     │ page:1, sec:Intro│ "Government..."│
│ chunk_02 │ [0.45, 0.23, -0.12, ...]     │ page:2, sec:TOC  │ "Contents..."  │
│ ...      │ ...                           │ ...              │ ...            │
│ chunk_42 │ [0.23, -0.15, 0.89, ...]     │ page:30, sec:Elig│ "Turnover..."  │
│ ...      │ ...                           │ ...              │ ...            │
│ chunk_198│ [-0.67, 0.11, 0.45, ...]     │ page:140, Annex  │ "Price format" │
└──────────┴───────────────────────────────┴──────────────────┴───────────────┘

Each tender gets its own collection → complete data isolation
```

### STAGE 4: RETRIEVE & GENERATE — Finding and Using Information

This is where Agent 1 and Agent 2 differ in their approach:

```
AGENT 1 RETRIEVAL (during analysis):
  Goal: Extract ALL information for a given category
  Strategy: EXHAUSTIVE — get every relevant chunk, miss nothing
  
  How:
    1. Section-based: Grab all chunks from the relevant section pages
    2. Semantic search: Search entire document for related content
    3. Merge both result sets → comprehensive coverage
    4. Feed 12-15 chunks to LLM for extraction

AGENT 2 RETRIEVAL (during Q&A):
  Goal: Find specific information to answer a question
  Strategy: PRECISE — get the most relevant chunks, minimize noise
  
  How:
    1. Semantic search: Find chunks matching the question's meaning
    2. Structured lookup: Check Agent 1's pre-analyzed data
    3. Metadata filter: Narrow by section/type if applicable
    4. Feed top 5-8 chunks to LLM for answer generation
```

**Generation** (both agents): The LLM receives the retrieved chunks as context, along with strict instructions:
- Answer using ONLY the provided context
- Cite page numbers for every factual claim
- If information isn't in the context, say "not stated"
- Output in a strict structured format

---

# PART 4: AGENT 1 — THE TENDER INTELLIGENCE ENGINE

---

## 4.1 The Big Picture

Agent 1 is a **pipeline of 8 specialized analysis steps**. Each step focuses on one specific task, receives the outputs of previous steps, and adds its own analysis to a growing state object.

```
Think of it as an assembly line:

Station 1: UNDERSTAND    "What kind of document is this? 
                          How is it organized?"

Station 2: EXTRACT       "What are the specific requirements,
                          terms, and obligations?"

Station 3: TAG           "Which requirements are mandatory?
                          Which are optional?"

Station 4: RISK SCAN     "What could go wrong if we bid 
                          on this?"

Station 5: EVALUATE      "Is this a good business opportunity 
                          for TechM?"

Station 6: DECIDE        "Should we bid? GO, NO_GO, or HOLD?"

Station 7: PACKAGE       "Convert all findings into a searchable
                          knowledge base for Agent 2"

Station 8: VERIFY        "Is our analysis complete and accurate?
                          Did we miss anything?"
```

Each station is a **node** in a directed graph. The graph ensures they execute in the right order, and includes a retry loop if verification fails.

## 4.2 Station 1: UNDERSTAND THE DOCUMENT

**What happens**: Before any AI analysis, we need to understand what we're looking at.

**This station is mostly code, minimal LLM usage.**

```
Input:  Raw uploaded file (any format)
        
Process:

  Step A — Format Detection & Parsing
    Detect file format → route to appropriate parser
    Extract all content with page-level tracking
    Identify tables, lists, headers, body text
    Run OCR on any scanned/image pages
    Result: Raw structured content (pages + tables + headings)

  Step B — Document Type Classification
    Analyze first few pages + table of contents
    Classify as: RFP | EOI | RFQ | NIT | Corrigendum | Other
    Why this matters: Different document types need different 
    extraction strategies (an EOI has no pricing section, 
    an RFQ focuses heavily on pricing)

  Step C — Section Hierarchy Building
    Detect all headings using:
      • Numbered patterns: 1., 1.1, 1.1.1, Chapter 1, Section A
      • Typography: Bold text, ALL CAPS, larger font size
      • Keywords: "SCOPE", "ELIGIBILITY", "ANNEXURE", "SCHEDULE"
      • Table of Contents: If present, use it as the authoritative map
    
    Build a tree structure:
      Document
      ├── Section 1: Introduction (pages 1-8)
      ├── Section 2: Scope of Work (pages 9-25)
      │   ├── 2.1 Project Overview (pages 9-12)
      │   ├── 2.2 Deliverables (pages 13-18)
      │   └── 2.3 Timeline (pages 19-25)
      ├── Section 3: Eligibility (pages 26-32)
      ...and so on

  Step D — Topic Mapping
    For each detected section, classify what TOPIC it covers:
      "Scope of Work"        → topic: scope
      "Eligibility Criteria"  → topic: eligibility  
      "Financial Bid"         → topic: commercial
      "General Terms"         → topic: legal
      "Annexure A: Forms"     → topic: submission
      "Schedule II: SLA"      → topic: sla
    
    This mapping tells the extraction engine WHERE to look 
    for each category of information.

Output:
  • Document type: "RFP"
  • Total pages: 150
  • Section hierarchy: [tree structure]
  • Topic map: {eligibility: pages 26-32, scope: pages 9-25, ...}
  • All content: [structured pages with text + tables]
  • Potential issues: ["Pages 45-48 are scanned images - OCR applied"]
```

## 4.3 Station 2: EXTRACT INFORMATION

**What happens**: This is the most intensive station. It reads the document section-by-section and extracts all critical information into structured categories.

**This station makes 8 separate LLM calls, one per category.**

**Why 8 separate calls instead of 1?**

```
REASON 1: FOCUS
  Asking the LLM to extract eligibility, scope, commercial terms, 
  legal clauses, and evaluation criteria ALL AT ONCE from the same 
  context produces shallow, incomplete results. The model tries to 
  "spread its attention" and misses details.
  
  Asking it to extract ONLY eligibility criteria with ONLY the 
  relevant chunks produces thorough, detailed results.

REASON 2: TARGETED CONTEXT
  For eligibility extraction, we feed eligibility-related chunks.
  For commercial extraction, we feed commercial-related chunks.
  Each call gets the MOST RELEVANT context, not everything.

REASON 3: STRUCTURED OUTPUT CONTROL
  Each call has its own specific output format.
  Eligibility output looks different from commercial output.
  Simpler output format = higher quality structured output from LLM.

REASON 4: DEBUGGABILITY
  If the commercial terms extraction is wrong, we can re-run 
  JUST that pass without re-doing everything else.
```

**The 8 Extraction Passes**:

```
PASS 1: TENDER METADATA
────────────────────────
  What we read: First 10-15 pages + cover page + TOC
  What we extract:
    • Tender reference number
    • Title of the tender
    • Issuing authority / organization
    • Date of publication
    • Pre-bid meeting date (if any)
    • Submission deadline (date + time + timezone)
    • Bid validity period
    • Document type (RFP/EOI/RFQ/NIT)
    • Estimated contract value (if disclosed)
    • Contract duration
    • Number of positions/locations (if stated)
  
  Why it matters: These are the first things leadership asks.
  "What's the deadline?" "Who's the client?" "How big is this?"


PASS 2: SCOPE & DELIVERABLES
──────────────────────────────
  What we read: Scope section + SLA annexures + deliverables tables
  What we extract:
    • High-level project description (2-3 sentences)
    • Detailed scope items (each as a separate line item)
    • List of deliverables with timelines
    • Milestones and phase definitions
    • SLA/OLA targets (uptime %, response times, resolution times)
    • Locations / sites covered
    • Technologies / platforms mentioned
    • Transition/takeover requirements (if any)
    • Exclusions — what is explicitly OUT of scope
  
  Why it matters: Solution architects need this to estimate effort.
  Delivery managers need this to plan resources.


PASS 3: ELIGIBILITY CRITERIA
──────────────────────────────
  What we read: Eligibility section + semantic search across full doc
  What we extract:
    For each requirement:
      • What the requirement is (plain language)
      • The category (financial / technical / experience / certification / legal)
      • Obligation level (mandatory / preferred / conditional)
      • Specific threshold if stated (e.g., "Rs 100 crore")
      • Time period (e.g., "last 3 financial years")
      • Documentary evidence required (e.g., "audited balance sheets")
      • The verbatim quote from the document
      • Page number
    
    Also extracted:
      • Disqualification criteria
      • Consortium/JV eligibility (if stated)
      • Bidder restrictions (e.g., "not blacklisted")
      • EMD (Earnest Money Deposit) requirements
  
  Why it matters: This is the FIRST filter. If TechM doesn't meet 
  even ONE mandatory criterion, the bid is dead. This must be 100% 
  complete.


PASS 4: TECHNICAL REQUIREMENTS
────────────────────────────────
  What we read: Technical specs section + infrastructure requirements
  What we extract:
    • Technology stack requirements
    • Infrastructure specifications (servers, network, storage)
    • Security requirements (certifications, standards)
    • Staffing requirements (team size, roles, qualifications)
    • Key personnel requirements (designations, experience levels)
    • Training requirements
    • Testing and quality requirements
    • Data migration requirements (if any)
    • Integration requirements (with existing systems)
    • Scalability and performance requirements
  
  Why it matters: Solution architects use this to design the response.
  HR uses staffing requirements to check resource availability.


PASS 5: COMMERCIAL TERMS
──────────────────────────
  What we read: Commercial section + pricing annexure + payment schedule
  What we extract:
    • Pricing model (fixed price / T&M / hybrid / rate card)
    • Pricing format (how to structure the commercial bid)
    • Payment terms (advance, milestone-based, monthly)
    • Payment timeline (e.g., "within 30 days of invoice")
    • Penalties and Liquidated Damages (LD):
        - Delay LD (percentage per week/month)
        - Performance LD (per SLA breach)
        - LD cap (if any)
    • Performance Bank Guarantee (percentage, duration)
    • Warranty obligations (duration, scope)
    • AMC/ATS terms (post-warranty support)
    • Price variation / escalation clause
    • Taxes and duties treatment
    • Insurance requirements
  
  Why it matters: Finance team needs this for margin calculation.
  LD clauses directly impact profitability.


PASS 6: LEGAL CLAUSES
───────────────────────
  What we read: General conditions + special conditions + legal sections
  What we extract:
    • IP ownership (who owns deliverables, tools, IP)
    • Liability clause (capped / uncapped / mutual)
    • Indemnity obligations (scope, triggers, cap)
    • Confidentiality obligations (duration, scope)
    • Termination clauses:
        - Termination for convenience
        - Termination for cause
        - Notice period
        - Exit obligations
    • Non-compete / exclusivity restrictions
    • Dispute resolution mechanism (arbitration / court / mediation)
    • Governing law and jurisdiction
    • Force majeure definition
    • Subcontracting permissions/restrictions
    • Audit rights (scope, frequency)
    • Data protection / privacy obligations
    • Assignment / novation rights
  
  Why it matters: Legal team must review these. Unfavorable clauses 
  (unlimited liability, IP transfer of pre-existing tools) are 
  potential deal-breakers.


PASS 7: EVALUATION METHODOLOGY
────────────────────────────────
  What we read: Evaluation section
  What we extract:
    • Evaluation type (L1 / QCBS / QBS / single-stage / two-stage)
    • Technical evaluation:
        - Criteria and sub-criteria
        - Maximum marks for each
        - Minimum qualifying marks
    • Commercial evaluation:
        - Weightage (e.g., 70% technical, 30% commercial)
        - Scoring formula (if disclosed)
    • Presentation / demo requirements
    • Proof of concept requirements
    • Reference check process
  
  Why it matters: This tells us HOW to win. If technical is 70%, 
  we invest heavily in the solution. If it's L1 (lowest price wins), 
  we focus on cost optimization.


PASS 8: SUBMISSION REQUIREMENTS
─────────────────────────────────
  What we read: Submission section + form annexures
  What we extract:
    • Bid submission mode (online portal / physical / email)
    • Portal details (URL, registration requirements)
    • Number of copies (if physical)
    • Bid format requirements:
        - Pre-qualification bid
        - Technical bid
        - Commercial bid
        - Envelope structure (single / two-bid / three-bid)
    • Mandatory documents checklist
    • Forms to be filled (with list)
    • Sealing and marking instructions
    • Power of Attorney requirements
    • EMD format and amount
    • Document signing requirements (authorized signatory, stamp paper)
    • Page limitations (if any)
  
  Why it matters: Missing even one mandatory document = 
  disqualification. This checklist drives proposal compilation.
```

## 4.4 Station 3: COMPLIANCE ANALYSIS

**What happens**: Takes ALL extracted requirements from Station 2 and classifies each one by obligation level.

```
Why is this a separate step and not part of extraction?

Because obligation language in tenders is TRICKY:

  "shall" → usually mandatory
  "must"  → mandatory  
  "should" → could be mandatory OR preferred (ambiguous!)
  "may"   → usually optional
  "is expected to" → preferred but sometimes mandatory
  "is desirable" → optional
  "will be required to" → mandatory (post-contract)
  
  "The bidder should have ISO 27001" — is this mandatory?
  It depends on context. If it's in the "Minimum Eligibility" section,
  yes. If it's in "Preferred Qualifications," no.
  
  This requires CROSS-REFERENCING across sections, which is why it
  needs to see ALL requirements together, not one section at a time.
```

**Process:**

```
Input: All requirements from ALL 8 extraction passes

For each requirement, the LLM evaluates:

  1. Language analysis:
     What verb is used? (shall/must/should/may/will)
  
  2. Section context:
     Is it in "Mandatory Requirements" or "Desirable Criteria"?
  
  3. Consequence check:
     Does the document state a consequence for non-compliance?
     "Failure to comply will result in rejection" → definitely mandatory
  
  4. Cross-reference check:
     Is this requirement mentioned in the evaluation criteria?
     If yes → effectively mandatory (you lose marks without it)

Output for each requirement:
  MANDATORY   → "Must comply or bid will be rejected"
  PREFERRED   → "Will earn evaluation marks but not disqualifying"
  CONDITIONAL → "Required only if a specific condition applies"
  UNCLEAR     → "Ambiguous language — seek clarification"

The LLM also flags CONFLICTS:
  "Page 30 says turnover of Rs 100 crore, but the evaluation 
   criteria on page 68 mentions Rs 75 crore. Conflict detected."
```

## 4.5 Station 4: RISK ASSESSMENT

**What happens**: Scans ALL extracted data through six risk lenses to identify everything that could go wrong.

```
This is NOT generic risk analysis. It's specifically tuned for 
tender/bid risks. The LLM is given specific risk PATTERNS to look for:

COMMERCIAL RISK PATTERNS:
  ✦ LD penalty rate × potential delay period → total exposure calculation
  ✦ Performance BG > 10% of contract value → high capital lock-in
  ✦ "No price variation" on contract > 3 years → inflation risk
  ✦ Payment terms > 60 days → cash flow risk
  ✦ Back-to-back payment terms → delayed revenue
  ✦ "As per actuals" without cap → unlimited cost exposure
  ✦ Penalty without cure period → immediate financial hit

LEGAL RISK PATTERNS:
  ✦ "Unlimited liability" or liability without cap
  ✦ IP ownership includes pre-existing IP/tools/frameworks
  ✦ Indemnity for "all claims" without limitation
  ✦ Non-compete that restricts other government contracts
  ✦ Termination for convenience with < 30 days notice
  ✦ "No deviation" from any contract terms
  ✦ Jurisdiction in a city far from TechM offices

DELIVERY RISK PATTERNS:
  ✦ Go-live timeline < 3 months for complex projects
  ✦ UAT window < 2 weeks for large systems
  ✦ Resource ramp-up > 30 people within 30 days
  ✦ Technologies TechM has limited experience with
  ✦ 24x7 support with < 15 minute response SLA
  ✦ Multiple parallel workstreams with dependencies
  ✦ Transition from incumbent with no overlap period

TIMELINE RISK PATTERNS:
  ✦ Bid submission deadline < 15 days from now
  ✦ Implementation phases overlap with no buffer
  ✦ Milestones dependent on client-side deliverables (no control)
  ✦ Go-live date is immovable (e.g., regulatory deadline)
  ✦ Multiple review cycles with undefined durations

RESOURCE RISK PATTERNS:
  ✦ Requires certifications TechM may not have enough of
  ✦ Key personnel lock-in > 2 years (restricts bench flexibility)
  ✦ Named resource requirement (specific individuals approved)
  ✦ On-site presence mandate for > 80% of team
  ✦ Specialized domain expertise (e.g., defense, nuclear, BFSI-specific)

COMPLIANCE RISK PATTERNS:
  ✦ Any MANDATORY eligibility criterion TechM might not meet
  ✦ Certification that expires before bid date
  ✦ Past project value falls short of threshold by < 10%
  ✦ Turnover meets threshold marginally (within 5%)
  ✦ Required experience in a specific geography TechM hasn't worked in
```

**For each identified risk, the output includes:**

```
• Risk title (concise, descriptive)
• Risk category (commercial/legal/delivery/timeline/resource/compliance)
• Severity: CRITICAL | HIGH | MEDIUM | LOW
    CRITICAL = potential deal-breaker, could cause major loss
    HIGH = significant impact, needs mitigation before bidding
    MEDIUM = manageable with planning, factor into pricing
    LOW = minor concern, note and monitor
• Impact description (what happens if this risk materializes)
• Source page reference (where in the document this risk comes from)
• Mitigation suggestion (what TechM can do about it)
• Whether it affects the Go/No-Go decision (boolean)
```

## 4.6 Station 5: BUSINESS EVALUATION

**What happens**: Steps back from the details and evaluates the opportunity at a strategic level.

```
This station considers 8 dimensions, each scored 1-10:

DIMENSION 1: STRATEGIC FIT (Weight: 15%)
  Questions the LLM considers:
  • Is this client/sector aligned with TechM's strategic focus?
  • Does this project leverage TechM's core competencies?
  • Will this reference be valuable for future bids?
  • Does TechM have a relationship with this client?
  
  Score guide:
  9-10: Core sector, leverages existing capabilities perfectly
  6-8:  Adjacent sector, mostly aligned with capabilities
  3-5:  Peripheral, partial capability match
  1-2:  Misaligned with strategy, no relevant experience


DIMENSION 2: REVENUE POTENTIAL (Weight: 15%)
  Questions:
  • What is the estimated contract value?
  • Is it multi-year (recurring revenue)?
  • Are there renewal/extension options?
  • Is there scope for additional work (change orders)?
  • How does the value compare to the effort required?
  
  Score guide:
  9-10: High-value, multi-year, strong expansion potential
  6-8:  Moderate value, reasonable term
  3-5:  Small value or short-term
  1-2:  Very low value, likely unprofitable


DIMENSION 3: WIN PROBABILITY (Weight: 20%) ← HIGHEST WEIGHT
  Questions:
  • Does TechM meet ALL mandatory eligibility criteria?
  • How strong is TechM's position on evaluation criteria?
  • Is the evaluation heavily technical (favors TechM) or L1?
  • Is there an incumbent with an advantage?
  • How many competitors are likely?
  
  Score guide:
  9-10: Strong position, meets all criteria with margin
  6-8:  Competitive position, meets all criteria
  3-5:  Marginal position, barely meets some criteria
  1-2:  Unlikely to win, missing key criteria


DIMENSION 4: DELIVERY FEASIBILITY (Weight: 15%)
  Questions:
  • Can TechM deliver within the stated timeline?
  • Are the required resources available?
  • Has TechM done similar projects successfully?
  • Are the SLAs achievable?
  • Are there dependencies that are out of TechM's control?


DIMENSION 5: PROFITABILITY (Weight: 15%)
  Questions:
  • Based on scope and staffing, what's the rough cost estimate?
  • Are LD clauses likely to erode margins?
  • Are payment terms favorable for cash flow?
  • Is there price escalation protection for long contracts?
  • What's the expected gross margin range?


DIMENSION 6: RISK EXPOSURE (Weight: 10%)
  Questions:
  • How many CRITICAL risks were identified?
  • Are the risks mitigatable?
  • What's the worst-case financial exposure?
  • Are there legal risks that could have company-level impact?


DIMENSION 7: LONG-TERM VALUE (Weight: 5%)
  Questions:
  • Does winning this open doors for more business?
  • Is this a "foot in the door" opportunity?
  • Does this build capabilities TechM wants to develop?


DIMENSION 8: COMPETITIVE POSITION (Weight: 5%)
  Questions:
  • Based on evaluation criteria, where does TechM stand?
  • Are there specific advantages TechM has?
  • Are there specific disadvantages?


OVERALL SCORE = Weighted average of all 8 dimensions
```

## 4.7 Station 6: GO / NO-GO DECISION

**What happens**: The final decision. Takes everything — extractions, compliance, risks, business scores — and makes a recommendation.

```
DECISION FRAMEWORK:

  AUTO NO_GO (any one of these → automatic NO_GO):
    ✗ TechM does not meet any MANDATORY eligibility criterion
    ✗ CRITICAL risk with no possible mitigation
    ✗ Submission deadline has already passed
    ✗ Document is a corrigendum/amendment (not a new tender)
    ✗ Overall business score < 3.5

  AUTO HOLD (any one of these → HOLD for more info):
    ◆ Missing information that would change the decision
    ◆ Pre-bid meeting hasn't happened yet (answers may change)
    ◆ Overall business score 3.5-5.0
    ◆ CRITICAL risk that MIGHT be mitigatable with clarification
    ◆ Eligibility criterion is UNCLEAR and could go either way

  GO (all of these must be true):
    ✓ ALL mandatory eligibility criteria met
    ✓ No CRITICAL risks without mitigation
    ✓ Overall business score > 5.0
    ✓ Delivery is feasible within stated timeline
    ✓ Expected profitability is positive

  The LLM can OVERRIDE these rules with explicit justification:
    "Despite the score of 4.8, recommending GO because this is 
     a strategic account entry opportunity that justifies the 
     lower margin. [Page 5: client is Ministry of Defence, aligns 
     with TechM's government sector expansion strategy]"

OUTPUT:
  • Decision: GO | NO_GO | HOLD
  • Confidence: 0.0 to 1.0 (how sure the system is)
  • Primary reasons (top 3-5 points supporting the decision)
  • Key concerns (what could change the decision)
  • Mandatory conditions (things that MUST happen before bidding)
  • Clarifications to raise (questions for the issuing authority)
  • Missing information (what we couldn't find in the document)
```

## 4.8 Station 7: KNOWLEDGE BASE CONSTRUCTION

**What happens**: All analysis outputs are packaged into a searchable knowledge base that Agent 2 can query.

```
This station is PURE CODE — no LLM needed.

It takes all structured outputs from Stations 1-6 and:

  1. Stores the full analysis as structured records in SQLite
     → Agent 2 can do direct lookups: 
       "What's the submission deadline?" → query analysis.metadata.deadline

  2. Indexes all extracted text chunks in ChromaDB with enriched metadata
     → Agent 2 can do semantic search:
       "Tell me about the penalty clauses" → vector similarity search

  3. Creates a CLAUSE RELATIONSHIP MAP
     → Links related requirements across sections:
       "Eligibility (p.30) ←requires→ Submission docs (p.99)"
       "SLA targets (p.115) ←penalized_by→ LD clause (p.58)"

  4. Generates FREQUENTLY ASKED QUESTIONS
     → Based on what was extracted, pre-generates likely questions:
       "What is the submission deadline?" → pre-cached answer
       "What certifications are needed?" → pre-cached answer
       "What are the penalty clauses?" → pre-cached answer
```

## 4.9 Station 8: VALIDATION

**What happens**: Quality control. Checks if the analysis is complete and accurate.

```
VALIDATION CHECKS (all code-based, no LLM):

  CHECK 1: SCHEMA COMPLETENESS
    Are all 13 output sections populated?
    If any section is empty → flag for retry

  CHECK 2: PAGE REFERENCE VALIDITY
    For every cited page number:
      Does that page exist in the document?
      Does the cited quote appear on that page? (fuzzy match)
    If >20% of references are invalid → flag for retry

  CHECK 3: MANDATORY FIELD COVERAGE
    Is submission deadline present?
    Is issuing authority present?
    Is at least 1 eligibility criterion extracted?
    Is go/no-go decision present with rationale?

  CHECK 4: CONSISTENCY
    Does the Go/No-Go rationale match the business scores?
    If score is 3.0 but decision is GO → flag inconsistency
    If eligibility says "ISO 27001 not met" but decision is GO → flag

  CHECK 5: NUMERICAL SANITY
    Are extracted numbers plausible?
    Turnover = "Rs 100" (probably missing "crore") → flag
    LD cap = "150%" (unrealistically high) → flag

IF VALIDATION FAILS:
  Retry the failed extraction passes (max 2 retries)
  If still failing after retries → mark sections as LOW CONFIDENCE
  and include in the report with warnings
```

## 4.10 The Executive Summary — Written Last

```
After ALL stations complete, one final LLM call generates the 
executive summary. It's written LAST because it needs to see 
everything.

The prompt receives a condensed version of all 12 sections 
(~4000 tokens) and produces a 500-800 word brief covering:

  Paragraph 1: What this tender is (client, scope, value, duration)
  Paragraph 2: Key requirements (top eligibility + technical highlights)
  Paragraph 3: Commercial snapshot (pricing model, payment, penalties)
  Paragraph 4: Risk summary (top 3 risks with severity)
  Paragraph 5: Recommendation (GO/NO_GO/HOLD with confidence + reasoning)

This executive summary is what leadership reads first.
Everything else is supporting detail.
```

---

# PART 5: AGENT 2 — THE Q&A KNOWLEDGE ASSISTANT

---

## 5.1 What Agent 2 Does

Agent 2 is an **always-available Q&A interface** that any stakeholder can query:

```
Bid Manager:    "What's the submission deadline?"
Legal Team:     "Is there an unlimited liability clause?"
Finance Team:   "What are the payment terms?"
Solution Arch:  "What infrastructure do they need?"
HR Team:        "How many people do they want on-site?"
Leadership:     "Why did the system recommend GO?"

Agent 2 answers ALL of these using ONLY:
  1. The original document (via vector search)
  2. Agent 1's structured analysis (via database lookup)
  3. NOTHING ELSE — no internet, no training data, no guessing
```

## 5.2 The Four Steps of Every Answer

```
STEP 1: UNDERSTAND THE QUESTION
─────────────────────────────────
"What certifications do we need?"

  → Classify the question type:
    TYPE: eligibility (specifically: certifications)
    
  → Identify search strategy:
    PRIMARY: Look at Agent 1's eligibility.certifications
    SECONDARY: Semantic search for "certifications required"
    
  → Determine expected answer format:
    List of items with mandatory/optional tags


STEP 2: FIND THE INFORMATION
──────────────────────────────
  Three searches happen in parallel:

  Search A — STRUCTURED LOOKUP
    Query Agent 1's analysis in SQLite:
    → analysis.eligibility.requirements WHERE category = "certification"
    → Returns: pre-extracted certification data with page refs
    → Confidence: HIGH (already validated by Agent 1)

  Search B — SEMANTIC SEARCH
    Query ChromaDB with: "certification requirements qualification"
    → Returns: top 8 chunks ranked by similarity
    → May include info Agent 1's extraction missed
    → Confidence: MEDIUM (needs validation)

  Search C — METADATA FILTER
    Query ChromaDB with filter:
    → WHERE section CONTAINS "eligibility" OR "certification"  
    → WHERE is_mandatory = true
    → Returns: chunks that match structurally
    → Confidence: MEDIUM

  MERGE all three result sets → deduplicate → rank by relevance


STEP 3: GENERATE THE ANSWER
─────────────────────────────
  The LLM receives:
    • The user's question
    • Retrieved chunks (with page numbers)
    • Agent 1's structured data (if available)
    • Strict instructions:
      
      "Answer using ONLY the provided context.
       Cite page numbers for every factual claim.
       If the answer is not in the context, say: 
       'This information is not explicitly stated in the tender.'
       If there is ambiguity, state it clearly.
       Do not speculate or use outside knowledge."

  The LLM generates:
    "The tender requires the following certifications:
     1. ISO 27001 — mandatory (page 32, Section 3.4)
     2. CMMI Level 3 or above — mandatory (page 32, Section 3.4)
     3. ISO 9001 — preferred but not mandatory (page 33, Section 3.5)
     
     Note: Certifications must be valid at the time of bid submission,
     not merely applied for (page 32)."


STEP 4: VALIDATE THE ANSWER
─────────────────────────────
  Before sending to the user, we check:

  ✓ Every cited page number exists in the document
  ✓ The claims match the retrieved chunks (no hallucination)
  ✓ If Agent 1 extracted the same data, the answer is consistent
  ✓ Confidence level is assessed:
      HIGH (>0.85):   Answer fully supported by multiple sources
      MEDIUM (0.6-0.85): Answer supported but from limited sources
      LOW (<0.6):     Answer is uncertain, recommend manual check

  FINAL RESPONSE includes:
    • Direct answer
    • Supporting explanation
    • Page references
    • Confidence level
    • Ambiguities flagged (if any)
```

## 5.3 Question Types Agent 2 Handles

```
┌─────────────────────────┬─────────────────────────────────────────┐
│ Question Type           │ Example Questions                       │
├─────────────────────────┼─────────────────────────────────────────┤
│ ELIGIBILITY             │ "What's the minimum turnover?"          │
│                         │ "Do we need CMMI certification?"        │
│                         │ "Can we bid as a consortium?"           │
├─────────────────────────┼─────────────────────────────────────────┤
│ DEADLINES               │ "When is the submission deadline?"      │
│                         │ "When is the pre-bid meeting?"          │
│                         │ "What's the bid validity period?"       │
├─────────────────────────┼─────────────────────────────────────────┤
│ SCOPE                   │ "What are the main deliverables?"       │
│                         │ "How many locations are covered?"       │
│                         │ "Is data migration in scope?"           │
├─────────────────────────┼─────────────────────────────────────────┤
│ COMPLIANCE              │ "What documents do we need to submit?"  │
│                         │ "Is EMD required? How much?"            │
│                         │ "What's the bid format?"                │
├─────────────────────────┼─────────────────────────────────────────┤
│ COMMERCIAL              │ "What's the pricing model?"             │
│                         │ "What are the penalty clauses?"         │
│                         │ "What's the payment terms?"             │
├─────────────────────────┼─────────────────────────────────────────┤
│ LEGAL                   │ "Is there a liability cap?"             │
│                         │ "Who owns the IP?"                      │
│                         │ "What's the termination notice period?" │
├─────────────────────────┼─────────────────────────────────────────┤
│ TECHNICAL               │ "What technology stack is required?"    │
│                         │ "How many resources on-site?"           │
│                         │ "What's the SLA for uptime?"            │
├─────────────────────────┼─────────────────────────────────────────┤
│ EVALUATION              │ "How are bids evaluated?"               │
│                         │ "What's the technical weightage?"       │
│                         │ "Is there a presentation round?"        │
├─────────────────────────┼─────────────────────────────────────────┤
│ RISK                    │ "What are the main risks?"              │
│                         │ "Why was this rated HIGH risk?"         │
│                         │ "What if we miss the SLA?"              │
├─────────────────────────┼─────────────────────────────────────────┤
│ DECISION                │ "Why did the system recommend GO?"      │
│                         │ "What conditions need to be met?"       │
│                         │ "What clarifications should we raise?"  │
├─────────────────────────┼─────────────────────────────────────────┤
│ COMPARISON              │ "Compare the SLA terms with standard"   │
│                         │ "How does the LD compare to market?"    │
│                         │ "Is the EMD amount typical?"            │
└─────────────────────────┴─────────────────────────────────────────┘
```

## 5.4 What Agent 2 Does When It Doesn't Know

```
Scenario: User asks "What is the incumbent vendor?"

  Step 1: Search structured data → not extracted by Agent 1
  Step 2: Semantic search → no chunks mention "incumbent" or "current vendor"
  Step 3: Metadata filter → nothing found

  Response:
  ┌──────────────────────────────────────────────────────────┐
  │  "This information is not explicitly stated in the       │
  │   provided tender document.                              │
  │                                                          │
  │   The document does not mention the current/incumbent    │
  │   vendor or any existing contract details.               │
  │                                                          │
  │   Suggestion: This could be raised as a clarification    │
  │   during the pre-bid meeting.                            │
  │                                                          │
  │   Related information that IS available:                  │
  │   • Transition requirements are mentioned on page 22     │
  │   • A 3-month transition period is specified (page 23)   │
  │                                                          │
  │   Confidence: N/A (information not found)                │
  └──────────────────────────────────────────────────────────┘

  KEY BEHAVIOR: It does NOT guess. It does NOT say "The incumbent 
  is likely Infosys based on the project type." That would be 
  hallucination. Instead, it honestly says "not found" and 
  suggests related information it DID find.
```

---

# PART 6: INTER-AGENT KNOWLEDGE SHARING

---

## 6.1 The Knowledge Layer

```
Agent 1 and Agent 2 don't communicate directly. 
They share a KNOWLEDGE LAYER:

                    WRITES
Agent 1 ─────────────────────────► Knowledge Layer
(runs once)                        │
                                   │  ┌─────────────────┐
                                   ├──│  ChromaDB        │
                                   │  │  (vector search) │
                                   │  └─────────────────┘
                                   │
                                   │  ┌─────────────────┐
                                   ├──│  SQLite          │
                    READS          │  │  (structured     │
Agent 2 ◄─────────────────────────┤  │   analysis)      │
(runs many times)                  │  └─────────────────┘
                                   │
                                   │  ┌─────────────────┐
                                   └──│  Clause Map      │
                                      │  (relationships) │
                                      └─────────────────┘
```

**Why this design?**

```
1. DECOUPLED: Agent 1 can be re-run without affecting Agent 2's history
2. SCALABLE: 100 people can query Agent 2 simultaneously
3. AUDITABLE: Every piece of knowledge has a source and timestamp
4. UPDATABLE: If the tender gets an amendment/corrigendum, 
   re-run Agent 1 and the knowledge base updates automatically
```

## 6.2 What Agent 2 Gets From Agent 1

```
FROM CHROMADB (vector store):
  → All document chunks with embeddings
  → Each chunk tagged with page, section, type, obligation
  → Supports semantic search ("find chunks about penalties")
  → Supports metadata filter ("all mandatory requirements")

FROM SQLITE (structured analysis):
  → The complete structured output (13 sections)
  → Pre-extracted and validated data
  → Go/No-Go decision with rationale
  → Risk items with severity and mitigation
  → Compliance checklist with status

FROM CLAUSE MAP (relationships):
  → Which requirements link to which penalties
  → Which eligibility criteria map to which submission documents
  → Conflicting clauses across sections
```

---

# PART 7: HALLUCINATION PREVENTION — THE FULL FRAMEWORK

---

```
Hallucination = AI confidently stating something that isn't true.
In tender analysis, hallucination is DANGEROUS:
  - Fabricated deadline → missed actual deadline
  - Invented eligibility → assumed we qualify when we don't
  - Made-up penalty rate → incorrect margin calculation

TenderSphere uses 5 LAYERS of hallucination prevention:

LAYER 1: PROMPT ENGINEERING
───────────────────────────
  Every LLM call includes:
  • "Use ONLY the provided context"
  • "If information is not in the context, say 'not stated'"
  • "NEVER invent dates, numbers, names, or requirements"
  • "Every factual claim MUST include a page reference"
  • "Clearly separate: facts (from document) vs inferences (your analysis)"
  
  These aren't suggestions — they're SYSTEM-LEVEL instructions 
  the LLM cannot easily override.


LAYER 2: STRUCTURED OUTPUT ENFORCEMENT
──────────────────────────────────────
  The LLM doesn't produce free-form text. It must fill a STRICT SCHEMA.
  
  For example, an eligibility requirement MUST include:
    - requirement (text)
    - page_reference (integer) ← REQUIRED, not optional
    - exact_quote (text) ← Forces the LLM to cite source text
    - obligation (enum: mandatory/preferred/conditional/unclear)
  
  If the LLM can't fill page_reference, it must say null — and we 
  flag that as potentially unreliable.


LAYER 3: POST-GENERATION VERIFICATION
─────────────────────────────────────
  After EVERY LLM output, we run automated checks:
  
  CHECK A: Page Existence
    "LLM cited page 82 — does the document have 82 pages?"
    If page doesn't exist → flag as hallucination
  
  CHECK B: Quote Verification
    "LLM quoted 'annual turnover of Rs 100 crore' from page 30"
    → Go to page 30 text → fuzzy search for this quote
    → If no match found → flag as potential hallucination
  
  CHECK C: Numerical Consistency
    "LLM says LD is 1% per week, capped at 10%"
    → Search document for "1%" near "week" → verify it exists
    → Search document for "10%" near "cap" → verify it exists


LAYER 4: CROSS-VALIDATION
─────────────────────────
  Agent 1 extracts the same information from multiple angles:
  
  "Submission deadline" might appear in:
    → Pass 1 (Metadata): extracted as "15 July 2025"
    → Pass 8 (Submission): extracted as "15.07.2025, 3:00 PM"
    → Compliance checklist: "Bid submission by 15 July 2025"
  
  If all three agree → HIGH confidence
  If they differ → flag conflict for human review


LAYER 5: CONFIDENCE SCORING
───────────────────────────
  Every piece of output gets a confidence score:
  
  HIGH (>0.85):
    Multiple source chunks support the claim
    Quote verified on cited page
    Consistent across extraction passes
  
  MEDIUM (0.6-0.85):
    Single source chunk supports the claim
    Quote partially matches
    No contradicting information
  
  LOW (<0.6):
    Claim based on inference, not direct text
    Quote not found on cited page
    Potential conflict with other extracted data
  
  The dashboard shows these confidence levels visually,
  so users know which items to double-check.
```

---

# PART 8: EDGE CASES & HOW WE HANDLE THEM

---

```
EDGE CASE 1: SCANNED/IMAGE-ONLY PDF
  Problem: Text extraction returns nothing because it's all images
  Solution: Detect zero-text pages → trigger OCR → extract from images
  Limitation: OCR accuracy ~90-95%. Flag as "OCR-processed, may have errors"

EDGE CASE 2: VERY SHORT DOCUMENT (< 10 pages)
  Problem: Not enough content for meaningful section detection
  Solution: Skip section mapping, treat entire document as one section
  Use semantic search as primary (not section-based) retrieval

EDGE CASE 3: VERY LARGE DOCUMENT (> 500 pages)
  Problem: Thousands of chunks, embedding takes too long
  Solution: Smart filtering — skip blank pages, duplicate pages, 
  and form templates. Batch embedding in groups of 50.

EDGE CASE 4: MULTIPLE DOCUMENTS (main RFP + annexures as separate files)
  Problem: Information spread across files
  Solution: Merge all documents into one processing pipeline
  Each file gets a "source_file" tag in metadata. Page numbers 
  are prefixed: "Main:p45" vs "AnnexA:p3"

EDGE CASE 5: CORRIGENDUM / AMENDMENT
  Problem: Modifies specific clauses of the original tender
  Solution: Re-run Agent 1 with the merged document (original + amendment)
  Highlight what CHANGED between versions

EDGE CASE 6: TENDER IN NON-ENGLISH LANGUAGE
  Problem: Hindi, regional language tenders
  Solution: If Ollama model supports the language, process directly.
  If not, flag as "unsupported language" and recommend translation.

EDGE CASE 7: CONTRADICTING CLAUSES
  Problem: Page 30 says "turnover Rs 100 Cr" but page 68 says "Rs 75 Cr"
  Solution: Flag both with page references, mark as CONFLICT
  "Contradicting information found:
   - Page 30 (Eligibility): Rs 100 Crore
   - Page 68 (Evaluation): Rs 75 Crore
   Recommendation: Seek clarification"

EDGE CASE 8: TABLES SPANNING MULTIPLE PAGES
  Problem: Table starts on page 45, continues on page 46-47
  Solution: Detect continuation patterns ("...continued" or matching headers)
  Merge into single table chunk spanning pages 45-47.

EDGE CASE 9: MISSING CRITICAL INFORMATION
  Problem: Tender doesn't mention submission deadline
  Solution: Mark as "NOT FOUND — CRITICAL" in red
  Add to "Clarifications Needed" list automatically

EDGE CASE 10: ENCRYPTED OR PASSWORD-PROTECTED FILES
  Problem: Can't open the document
  Solution: Prompt user for password. If not available, report 
  "Unable to process — document is password protected"
```

---

# PART 9: THE COMPLETE DATA LIFECYCLE

---

```
┌────────────────────────────────────────────────────────────────────┐
│                       DATA LIFECYCLE                               │
│                                                                    │
│  1. UPLOAD                                                         │
│     User drops file → stored on local disk                         │
│     File hash computed for deduplication                           │
│     Metadata record created in SQLite (status: "uploaded")         │
│                                                                    │
│  2. INGEST                                                         │
│     File parsed → structured pages extracted                       │
│     Section hierarchy built                                        │
│     Status updated to "parsed"                                     │
│                                                                    │
│  3. CHUNK & EMBED                                                  │
│     Pages → semantic chunks (180-250 for typical tender)           │
│     Chunks → embedded via Ollama (nomic-embed-text)                │
│     Vectors → stored in ChromaDB collection (tender-specific)      │
│     Status updated to "indexed"                                    │
│                                                                    │
│  4. ANALYZE (Agent 1)                                              │
│     8 extraction passes → structured data                          │
│     Compliance analysis → tagged checklist                         │
│     Risk assessment → scored risk register                         │
│     Business evaluation → 8-dimension scoring                      │
│     Go/No-Go decision → recommendation + rationale                 │
│     Executive summary → leadership brief                           │
│     Status updated to "analyzed"                                   │
│                                                                    │
│  5. PACKAGE (Knowledge Base)                                       │
│     All analysis → SQLite (structured queries)                     │
│     Enriched chunks → ChromaDB (semantic search)                   │
│     Clause relationships → mapped and indexed                      │
│     Pre-generated FAQs → cached                                    │
│     Status updated to "ready"                                      │
│                                                                    │
│  6. QUERY (Agent 2 — repeatable)                                   │
│     User question → classified → retrieved → answered              │
│     Every Q&A session logged in SQLite                              │
│     Answer includes page refs + confidence                         │
│                                                                    │
│  7. AUDIT                                                          │
│     Every action logged: who, what, when                           │
│     Analysis results versioned (re-analysis creates new version)   │
│     Q&A history preserved for compliance                           │
│                                                                    │
│  8. EXPORT (optional)                                              │
│     Full analysis exportable as PDF report                         │
│     Structured data exportable as JSON                             │
│     Q&A history exportable for records                             │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

# PART 10: SYSTEM CAPABILITIES SUMMARY

---

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  📄 DOCUMENT INTELLIGENCE                                       │
│     • Accepts ANY format (PDF, Word, Excel, PPT, images, text) │
│     • OCR for scanned documents                                │
│     • Automatic section detection and hierarchy building        │
│     • Table extraction with structure preservation              │
│     • Multi-document support (main + annexures)                 │
│                                                                 │
│  🔍 SEMANTIC UNDERSTANDING                                      │
│     • RAG pipeline with hybrid retrieval                        │
│     • Semantic search (meaning-based, not keyword-based)        │
│     • Section-aware retrieval (knows WHERE to look)             │
│     • Cross-reference detection (scattered requirements)        │
│     • Conflict detection (contradicting clauses)                │
│                                                                 │
│  📊 STRUCTURED ANALYSIS                                         │
│     • 13-section comprehensive report                           │
│     • 30+ information categories extracted                      │
│     • Compliance checklist (mandatory/optional tagging)          │
│     • Multi-dimensional risk assessment (6 categories)          │
│     • 8-dimension business scoring                              │
│     • Go/No-Go recommendation with confidence                   │
│                                                                 │
│  💬 KNOWLEDGE ASSISTANT                                         │
│     • Natural language Q&A over tender content                  │
│     • Grounded answers with page citations                      │
│     • Confidence scoring per answer                             │
│     • "Not stated" responses (never fabricates)                  │
│     • Handles 10+ question categories                           │
│                                                                 │
│  🔒 TRUST & TRACEABILITY                                        │
│     • Every claim linked to source page                         │
│     • 5-layer hallucination prevention                          │
│     • Fact/inference/recommendation separation                  │
│     • Audit trail for all actions                               │
│     • 100% local — no data leaves the machine                   │
│                                                                 │
│  ⚡ PERFORMANCE                                                  │
│     • ~15-25 min analysis on CPU, ~3-5 min on GPU               │
│     • Q&A responses in 5-15 seconds                             │
│     • 14 focused LLM calls (not one giant one)                  │
│     • Batch embedding for efficiency                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
