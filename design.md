# Design Document: Civic Engagement Platform

## Overview

The Civic Engagement Platform is a full-stack web application that transforms natural language queries about civic issues into structured, evidence-grounded explainer pages. The system employs a Retrieval-Augmented Generation (RAG) architecture to ensure all generated content is based on retrieved evidence from authoritative sources.

### Architecture Philosophy

**This is NOT a chatbot or conversational AI system.** The platform generates a single, comprehensive, structured explainer page for each user query—not a dialogue.

**This is NOT a simple question-answering RAG system.** The LLM is used exclusively for phrasing and formatting results into natural language. All reasoning, scoring, decision logic, and section gating happens in the backend using:
- Retrieved evidence from authoritative sources
- Computed signals (relevance scores, geographic proximity, urgency metrics, etc.)
- Deterministic algorithms for section selection and content structuring

**The LLM receives pre-computed structured data and evidence, then formats this information into coherent, readable sections.** The LLM performs language reasoning and explanation grounded strictly on verified evidence and computed civic signals.

### System Components

The platform consists of:
- **Backend**: Python FastAPI application handling query processing, retrieval orchestration, computation, and LLM generation
- **Frontend**: React single-page application with headline feed, query input, and structured explainer display
- **Storage**: PostgreSQL for relational data, FAISS for vector embeddings, S3 for document storage, Redis for caching
- **External Services**: News APIs, government/policy APIs, optional web scrapers, LLM API (OpenAI/Gemini)
- **Background Processing**: AWS Lambda+Eventbridge based scheduler for issue monitoring and updates

### Core System Flow

When a user enters a query, the system:
1. **Understands the issue** using NLP (classification + entity extraction)
2. **Retrieves supporting documents** from trusted sources
3. **Computes civic relevance and impact metrics** using deterministic algorithms
4. **Decides which explainer sections apply** based on scoring logic (before LLM invocation)
5. **Generates a structured explainer** by having the LLM phrase pre-computed results into natural language

The system must not produce unsupported claims or hallucinated information. All factual content originates from retrieved evidence, and all analytical insights come from backend computation.

## Architecture

### System Architecture Diagram

```mermaid
flowchart LR

%% =========================
%% CLIENT
%% =========================
subgraph Client
    UI[React Frontend
    Feed + Explainer + Tracker]
end

%% =========================
%% API BACKEND
%% =========================
subgraph Application Backend
    API[FastAPI API Layer]
    Auth[Auth / Session]
    QueryProc[Query Processing
    NER + Classification]
    Retrieve[Retrieval Orchestrator]
    Compute[Scoring & Relevance Engine]
    Gen[LLM Structured Generator]
end

%% =========================
%% STORAGE
%% =========================
subgraph Storage Layer
    PG[(PostgreSQL
    Users + Issue Metadata)]
    VDB[(FAISS Vector DB
    Embeddings)]
    S3[(S3 Document Archive
    Raw + Normalized Articles)]
    Cache[(Redis Cache)]
end

%% =========================
%% OFFLINE INGESTION PIPELINE
%% =========================
subgraph Knowledge Ingestion Pipeline
    Scheduler[EventBridge Scheduler]
    Worker[AWS Lambda Worker]
    Fetch[External Fetcher
    News APIs + Govt APIs + Scrapers]
    Normalize[Normalizer
    Metadata Extraction]
    Embed[Chunking + Embedding]
end

%% =========================
%% EXTERNAL SERVICES
%% =========================
subgraph External Sources
    News[News APIs]
    Govt[Govt / Policy APIs]
    Web[Public Web Sources]
    LLM[LLM Provider]
end

%% =========================
%% USER QUERY FLOW
%% =========================
UI --> API
API --> Auth
API --> QueryProc
QueryProc --> Retrieve
Retrieve --> PG
Retrieve --> VDB
Retrieve --> Cache
Retrieve --> S3
Retrieve --> Compute
Compute --> Gen
Gen --> LLM
LLM --> Gen
Gen --> API
API --> UI

%% =========================
%% INGESTION FLOW
%% =========================
Scheduler --> Worker
Worker --> Fetch
Fetch --> News
Fetch --> Govt
Fetch --> Web
Fetch --> Normalize
Normalize --> S3
Normalize --> PG
Normalize --> Embed
Embed --> VDB
```

### Technology Stack

**Backend:**
- Python 3.11+
- FastAPI for REST API
- Pydantic (validation)
- SQLAlchemy (metadata storage)
- AWS Lambda + EventBridge (scheduled ingestion pipeline)
- Redis (caching & rate-limiting)
- LangChain (LLM reasoning & tool orchestration)
- Sentence-Transformers (semantic embeddings)

**Frontend:**
- React 18+
- TypeScript
- React Router for navigation
- Axios for API calls
- TailwindCSS for styling

**Storage:**
- PostgreSQL (structured metadata)
- FAISS (vector index loaded by API service)
- AWS S3 (document & embedding persistence)
- Redis (cache)

**External Services:**
- OpenAI GPT-4 / Anthropic Claude (generation & reasoning)
- NewsAPI / GNews (news ingestion)
- Congress.gov / Regulations.gov (policy ingestion)
- Fallback HTML extraction via BeautifulSoup (when APIs unavailable)

## Components and Interfaces

### 1. Query Processor

**Responsibility:** Process natural language user input and extract structured information.

**Interface:**
```python
class QueryProcessor:
    def process_query(self, query: str) -> ProcessedQuery:
        """
        Process a natural language query.
        
        Args:
            query: Raw user input string
            
        Returns:
            ProcessedQuery containing:
                - keywords: List[str]
                - entities: List[Entity]
                - issue_type: IssueType (enum)
                - sub_queries: List[str] (2-3 retrieval queries)
        """
        pass
```

**Implementation Details:**
- Use spaCy for NER (Named Entity Recognition)
- Use keyword extraction (TF-IDF or RAKE)
- Use zero-shot classification (Hugging Face) for issue type
- Generate sub-queries using LLM with prompt template
- Handle ambiguous entities using context from full query

**Dependencies:**
- spaCy NLP model (en_core_web_lg)
- Hugging Face transformers for classification
- LLM API for sub-query generation

---

### 2. Retrieval System

**Responsibility:** Fetch relevant documents from multiple sources and orchestrate retrieval.

**Interface:**
```python
class RetrievalSystem:
    def retrieve_documents(
        self, 
        sub_queries: List[str],
        issue_type: IssueType,
        top_k: int = 10
    ) -> List[RawDocument]:
        """
        Retrieve documents from all available sources.
        
        Args:
            sub_queries: List of retrieval queries
            issue_type: Type of issue for source prioritization
            top_k: Number of documents to retrieve per source
            
        Returns:
            List of RawDocument objects from all sources
        """
        pass
    
    def retrieve_for_section(
        self,
        section_type: SectionType,
        processed_query: ProcessedQuery,
        top_k: int = 5
    ) -> List[Chunk]:
        """
        Retrieve relevant chunks for a specific explainer section.
        
        Args:
            section_type: Type of section being generated
            processed_query: Processed query information
            top_k: Number of chunks to retrieve
            
        Returns:
            List of Chunk objects with embeddings and metadata
        """
        pass
```

**Implementation Details:**
- **External Sources:**
  - News APIs: Use requests library with API keys
  - Government APIs: Use requests with proper authentication
  - Web Scraping: Use BeautifulSoup/Scrapy with rate limiting
- **Internal Sources:**
  - Query FAISS vector database with embedded sub-queries
  - Use cosine similarity for ranking
- **Error Handling:**
  - Implement exponential backoff for rate limits
  - Log failures and continue with available sources
  - Return partial results if some sources fail
- **Source Prioritization:**
  - Prioritize government APIs for policy issues
  - Prioritize news APIs for event issues
  - Use internal sources for all issue types

**Dependencies:**
- requests for HTTP calls
- FAISS for vector search
- Sentence-Transformers for query embedding
- BeautifulSoup for HTML parsing

---

### 3. Document Processor

**Responsibility:** Normalize, chunk, embed, and store retrieved documents.

**Interface:**
```python
class DocumentProcessor:
    def process_document(self, raw_doc: RawDocument) -> ProcessedDocument:
        """
        Normalize a raw document into structured format.
        
        Args:
            raw_doc: Raw document from retrieval
            
        Returns:
            ProcessedDocument with normalized structure and metadata
        """
        pass
    
    def chunk_document(
        self, 
        processed_doc: ProcessedDocument,
        chunk_size: int = 512,
        overlap: int = 50
    ) -> List[Chunk]:
        """
        Split document into overlapping chunks.
        
        Args:
            processed_doc: Normalized document
            chunk_size: Maximum tokens per chunk
            overlap: Overlapping tokens between chunks
            
        Returns:
            List of Chunk objects
        """
        pass
    
    def embed_and_store(self, chunks: List[Chunk]) -> None:
        """
        Embed chunks and store in vector database.
        
        Args:
            chunks: List of chunks to embed and store
        """
        pass
```

**Implementation Details:**
- **Normalization:**
  - Extract text content from various formats (HTML, JSON, PDF)
  - Extract metadata: source URL, publisher, date, location, document type
  - Store in consistent dictionary structure
- **Chunking:**
  - Use LangChain's RecursiveCharacterTextSplitter
  - Maintain semantic boundaries (paragraphs, sentences)
  - Include overlap to preserve context
- **Embedding:**
  - Use Sentence-Transformers (all-MiniLM-L6-v2 or similar)
  - Batch embed for efficiency
  - Store embeddings in FAISS index
- **Storage:**
  - Store chunk text and metadata in PostgreSQL
  - Store embeddings in FAISS with chunk IDs
  - Implement deduplication based on content hash

**Dependencies:**
- LangChain for text splitting
- Sentence-Transformers for embeddings
- FAISS for vector storage
- SQLAlchemy for database operations

---

### 4. Computation Layer

**Responsibility:** Calculate all structured signals, metrics, and decisions using deterministic algorithms BEFORE LLM invocation. This layer performs all reasoning and analysis—the LLM only formats the results.

**Interface:**
```python
class ComputationLayer:
    def compute_personal_relevance(
        self,
        user_profile: UserProfile,
        issue: ProcessedQuery,
        retrieved_docs: List[ProcessedDocument]
    ) -> PersonalRelevance:
        """
        Calculate personal relevance metrics using deterministic algorithms.
        
        Args:
            user_profile: User's profile data
            issue: Processed query information
            retrieved_docs: Retrieved documents for context
            
        Returns:
            PersonalRelevance with interest_alignment, role_impact, exposure_risk
        """
        pass
    
    def compute_geographic_analysis(
        self,
        user_location: Location,
        issue_location: Location
    ) -> GeographicAnalysis:
        """
        Calculate geographic relevance metrics using deterministic algorithms.
        
        Args:
            user_location: User's location
            issue_location: Issue's location
            
        Returns:
            GeographicAnalysis with proximity, jurisdiction_match
        """
        pass
    
    def compute_civic_dynamics(
        self,
        issue: ProcessedQuery,
        retrieved_docs: List[ProcessedDocument]
    ) -> CivicDynamics:
        """
        Calculate civic dynamics metrics using deterministic algorithms.
        
        Args:
            issue: Processed query information
            retrieved_docs: Retrieved documents about the issue
            
        Returns:
            CivicDynamics with urgency_score, lifecycle_stage, trend_momentum, attention_signal
        """
        pass
    
    def compute_actionability(
        self,
        user_profile: UserProfile,
        issue: ProcessedQuery,
        civic_dynamics: CivicDynamics,
        retrieved_docs: List[ProcessedDocument]
    ) -> Actionability:
        """
        Generate and score personalized action suggestions using deterministic algorithms.
        
        Args:
            user_profile: User's profile data
            issue: Processed query information
            civic_dynamics: Civic dynamics metrics
            retrieved_docs: Retrieved documents for action extraction
            
        Returns:
            Actionability with ordered actions and consequences
        """
        pass
    
    def compute_section_relevance(
        self,
        section_type: SectionType,
        computed_metrics: ComputedMetrics,
        evidence_quality: float,
        issue_type: IssueType
    ) -> float:
        """
        Calculate relevance score for a section to determine if it should be included.
        This decision happens BEFORE LLM invocation.
        
        Args:
            section_type: Type of section being evaluated
            computed_metrics: All computed metrics
            evidence_quality: Quality score of retrieved evidence
            issue_type: Type of issue being analyzed
            
        Returns:
            Relevance score (0-1), used to gate section generation
        """
        pass
    
    def gate_sections(
        self,
        all_sections: List[SectionType],
        computed_metrics: ComputedMetrics,
        evidence_map: Dict[SectionType, List[Chunk]],
        issue_type: IssueType,
        threshold: float = 0.5
    ) -> List[SectionType]:
        """
        Determine which sections to generate based on relevance scores.
        This decision happens BEFORE LLM invocation.
        
        Args:
            all_sections: All possible section types
            computed_metrics: All computed metrics
            evidence_map: Retrieved evidence for each section
            issue_type: Type of issue being analyzed
            threshold: Minimum relevance score for inclusion
            
        Returns:
            List of section types that passed the relevance threshold
        """
        pass
```

**Implementation Details:**

**Personal Relevance (Deterministic Algorithms):**
- **Interest alignment**: Cosine similarity between user interests embedding and issue keywords embedding
- **Role impact**: Rule-based scoring matrix (occupation × issue_type → impact_score)
- **Exposure risk**: Distance-based scoring for location-dependent issues using Haversine formula
- All computations use only retrieved data and user profile—no LLM inference

**Geographic Analysis (Deterministic Algorithms):**
- **Proximity**: Haversine distance calculation between user and issue coordinates
- **Jurisdiction match**: String matching and hierarchy comparison (city/state/federal)
- Pure mathematical and rule-based computation

**Civic Dynamics (Deterministic Algorithms):**
- **Urgency score**: Exponential decay function based on days since issue date: `urgency = exp(-days/30)`
- **Lifecycle stage**: Keyword extraction from policy documents (regex patterns for "proposed", "enacted", "expired")
- **Trend momentum**: Document count ratio: `(docs_last_7_days - docs_previous_7_days) / docs_previous_7_days`
- **Attention signal**: Aggregate engagement metrics from document metadata (views, shares, comments)
- All computations are deterministic—no LLM reasoning

**Actionability (Deterministic Algorithms + Structured Extraction):**
- **Action extraction**: Extract action suggestions from retrieved documents using regex patterns and NER
- **Feasibility scoring**: Rule-based scoring considering:
  - User location proximity to action location
  - Time requirements vs user availability (from profile)
  - Resource requirements vs user resources (from profile)
- **Ordering**: Sort actions by feasibility score (descending)
- **Consequences**: Extract from documents using pattern matching for "if not", "failure to", "consequences"
- LLM is NOT used for generating or scoring actions—only for phrasing extracted actions into natural language

**Section Relevance Scoring (Deterministic Algorithms):**
- Each section type has a scoring function based on:
  - Evidence quality: Number and relevance of retrieved chunks
  - Issue type match: Policy issues prioritize "Policies" section, events prioritize "Stakeholders"
  - Computed metrics: High geographic relevance boosts "Geographic Analysis" section
- Scoring formula: `relevance = w1*evidence_quality + w2*issue_type_match + w3*metric_relevance`
- Weights are predefined constants, not learned

**Section Gating (Deterministic Decision):**
- Calculate relevance score for each section type
- Compare to threshold (default 0.5)
- Return only sections that pass threshold
- This decision happens BEFORE calling the LLM—the LLM never sees irrelevant sections

**Critical Constraint:**
- The LLM SHALL NOT compute any metrics, perform any analysis, or make any decisions
- All analytical work happens in this layer using deterministic algorithms
- The LLM only receives the results and phrases them into natural language

**Dependencies:**
- NumPy for numerical computations
- geopy for distance calculations
- scikit-learn for cosine similarity
- spaCy for NER in action extraction
- No LLM dependency for computation—LLM is only used downstream for phrasing

---

### 5. Generation Engine

**Responsibility:** Orchestrate LLM invocation to phrase pre-computed results and retrieved evidence into natural language. The LLM does NOT perform analysis, reasoning, or decision-making—it only formats structured data.

**Interface:**
```python
class GenerationEngine:
    def generate_explainer(
        self,
        processed_query: ProcessedQuery,
        user_profile: UserProfile,
        computed_metrics: ComputedMetrics,
        gated_sections: List[SectionType],
        evidence_map: Dict[SectionType, List[Chunk]]
    ) -> ExplainerPage:
        """
        Generate complete explainer page for approved sections only.
        
        Args:
            processed_query: Processed query information
            user_profile: User's profile data
            computed_metrics: All pre-computed metrics from Computation Layer
            gated_sections: Sections that passed relevance threshold (pre-computed)
            evidence_map: Retrieved evidence for each section
            
        Returns:
            ExplainerPage with only the gated sections
        """
        pass
    
    def generate_section(
        self,
        section_type: SectionType,
        evidence: List[Chunk],
        computed_metrics: ComputedMetrics,
        context: Dict[str, Any]
    ) -> SectionOutput:
        """
        Generate a single section by having LLM phrase pre-computed results.
        
        Args:
            section_type: Type of section to generate
            evidence: Retrieved chunks for this section
            computed_metrics: Pre-computed metrics (NOT computed by LLM)
            context: Additional context (user profile, query, etc.)
            
        Returns:
            SectionOutput with structured JSON content and source mappings
        """
        pass
    
    def validate_output(
        self,
        section_output: SectionOutput,
        evidence: List[Chunk],
        computed_metrics: ComputedMetrics
    ) -> bool:
        """
        Validate that LLM output only phrases provided data without adding analysis.
        
        Args:
            section_output: Generated section output
            evidence: Evidence provided to LLM
            computed_metrics: Metrics provided to LLM
            
        Returns:
            True if output is valid (no hallucinations, no new metrics), False otherwise
        """
        pass
```

**Implementation Details:**

**Critical Constraint: LLM Role**
- The LLM receives pre-computed structured data and evidence
- The LLM's ONLY job is to phrase this data into natural language
- The LLM SHALL NOT generate claims without supporting evidence
- All other AI reasoning happens in the Computation Layer BEFORE LLM invocation

**Section Generation Process:**
1. Receive gated sections from Computation Layer (sections already filtered by relevance)
2. For each approved section:
   a. Retrieve evidence chunks (already retrieved by Retrieval System)
   b. Get pre-computed metrics from Computation Layer
   c. Format evidence and metrics into structured LLM prompt
   d. Call LLM with JSON mode to phrase the data
   e. Validate LLM output (no new metrics, all claims sourced)
   f. Parse and return structured section output
3. Assemble all sections into ExplainerPage

**Prompt Structure (Critical):**
Each prompt must:
- Provide all pre-computed metrics as structured data (JSON)
- Provide all evidence chunks with source IDs
- Instruct LLM to ONLY phrase the provided data
- Explicitly forbid computing new metrics or making analytical decisions
- Require citation of source IDs for every claim
- Use JSON mode for structured output

**Example Prompt Template:**
```
You are formatting pre-computed analysis results into natural language.

CRITICAL CONSTRAINTS:
- You MUST ONLY phrase the provided data—do NOT compute new metrics
- You MUST ONLY make claims supported by the provided evidence
- You MUST cite source IDs for every claim
- You MUST NOT perform analysis or reasoning

PRE-COMPUTED METRICS:
{json_metrics}

EVIDENCE:
{evidence_chunks_with_ids}

TASK: Format the above metrics and evidence into a {section_type} section.
Output as JSON following this schema: {section_schema}
```

**Section-Specific Generation:**

**Headline Section:**
- Input: Original query, retrieved document titles
- LLM task: Refine into accurate, neutral headline
- Output: `{"headline": "string"}`

**Summary Section:**
- Input: Top 5 evidence chunks, issue type
- LLM task: Synthesize key points from evidence
- Output: `{"summary": "string", "key_points": ["string"]}`

**Stakeholders Section:**
- Input: Evidence chunks mentioning entities, extracted entities from NER
- LLM task: Categorize and describe stakeholders from evidence
- Output: `{"stakeholders": [{"name": "string", "role": "string", "position": "string", "source_ids": ["string"]}]}`

**Policies Section:**
- Input: Evidence chunks about laws/regulations, extracted policy names
- LLM task: Format policy information from evidence
- Output: `{"policies": [{"name": "string", "description": "string", "status": "string", "source_ids": ["string"]}]}`

**Actions Section:**
- Input: Pre-computed action suggestions with feasibility scores (from Computation Layer)
- LLM task: Phrase actions into natural language
- Output: `{"actions": [{"title": "string", "description": "string", "feasibility": "high|medium|low", "consequences": "string"}]}`
- **Critical**: LLM does NOT generate or score actions—only phrases pre-computed suggestions

**Relevance Section:**
- Input: Pre-computed relevance metrics (interest_alignment, role_impact, exposure_risk)
- LLM task: Explain metrics in natural language
- Output: `{"relevance_explanation": "string", "metrics": {...}}`
- **Critical**: LLM does NOT compute metrics—only explains pre-computed values

**Sources Section:**
- Input: All retrieved documents with metadata
- LLM task: Format source list
- Output: `{"sources": [{"source_id": "string", "title": "string", "publisher": "string", "url": "string", "date": "string"}]}`

**Uncertainty Section:**
- Input: Evidence gaps identified by Computation Layer, low-confidence claims
- LLM task: Phrase uncertainty information
- Output: `{"uncertainties": [{"topic": "string", "reason": "string"}]}`

**Glossary Section:**
- Input: Technical terms extracted by NER, definitions from evidence
- LLM task: Format definitions
- Output: `{"terms": [{"term": "string", "definition": "string", "source_ids": ["string"]}]}`

**Evidence Grounding:**
- Include retrieved chunks in prompt with unique source IDs
- Instruct LLM to cite source IDs for each claim
- Validate that all claims have source citations
- Reject outputs with unsupported claims (retry with stricter prompt)

**Structured Output:**
- Use JSON mode or function calling for structured responses
- Define Pydantic schemas for each section type
- Validate LLM output against schemas
- Retry generation if validation fails (max 3 attempts)
- If all retries fail, mark section as uncertain

**Output Validation:**
- Check that no new metrics were computed (compare to input metrics)
- Check that all claims have source citations
- Check that all source IDs reference provided evidence
- Check that output follows schema
- Reject and retry if validation fails

**Dependencies:**
- LangChain for LLM orchestration
- OpenAI or Anthropic API (with JSON mode support)
- Pydantic for schema validation
- No computation libraries—all computation happens in Computation Layer

---

### 6. Background Updater

**Responsibility:** Monitor followed issues and notify users of new developments.

**Interface:**
```python
class BackgroundUpdater:
    def update_followed_issues(self) -> None:
        """
        Check all followed issues for new developments.
        Scheduled to run periodically (e.g., every 6 hours).
        """
        pass
    
    def check_issue_updates(self, issue_id: str) -> Optional[IssueUpdate]:
        """
        Check a single issue for new developments.
        
        Args:
            issue_id: ID of issue to check
            
        Returns:
            IssueUpdate if new developments found, None otherwise
        """
        pass
    
    def notify_users(self, issue_id: str, update: IssueUpdate) -> None:
        """
        Notify all users following an issue about updates.
        
        Args:
            issue_id: ID of updated issue
            update: Update information
        """
        pass
```

**Implementation Details:**

**Scheduling:**
- Use Lambda+Eventbridge for periodic task scheduling
- Run every 6 hours (configurable)
- Process issues in batches to avoid overload

**Update Detection:**
- Query external sources with original issue query
- Compare new documents to stored documents (by content hash)
- If new documents found, regenerate explainer sections
- Calculate update significance score

**Notification:**
- Create notification records in PostgreSQL
- Include update summary and significance
- Mark notifications as unread
- Optional: Send email/push notifications (future enhancement)

**Optimization:**
- Prioritize recently viewed or highly followed issues
- Cache negative results (no updates) to reduce API calls
- Implement exponential backoff for issues with no updates

**Dependencies:**
- Celery for task scheduling
- Redis for task queue
- RetrievalSystem for fetching new documents
- SQLAlchemy for database operations

---

### 7. API Gateway

**Responsibility:** Handle HTTP requests, authentication, and route to appropriate services.

**Interface:**
```python
# FastAPI endpoints

@app.post("/api/query")
async def process_query(
    query: QueryRequest,
    user: User = Depends(get_current_user)
) -> ExplainerPage:
    """Process user query and return explainer page."""
    pass

@app.get("/api/feed")
async def get_headline_feed(
    page: int = 0,
    limit: int = 20,
    user: Optional[User] = Depends(get_optional_user)
) -> HeadlineFeed:
    """Get paginated headline feed."""
    pass

@app.post("/api/issues/{issue_id}/follow")
async def follow_issue(
    issue_id: str,
    user: User = Depends(get_current_user)
) -> FollowResponse:
    """Mark issue as followed for background monitoring."""
    pass

@app.get("/api/notifications")
async def get_notifications(
    user: User = Depends(get_current_user)
) -> List[Notification]:
    """Get user's notifications."""
    pass

@app.post("/api/auth/register")
async def register(user_data: UserRegistration) -> AuthResponse:
    """Register new user."""
    pass

@app.post("/api/auth/login")
async def login(credentials: LoginCredentials) -> AuthResponse:
    """Authenticate user and return JWT token."""
    pass
```

**Implementation Details:**
- Use FastAPI dependency injection for authentication
- Implement JWT-based authentication
- Add request validation using Pydantic models
- Implement rate limiting per user
- Add CORS middleware for frontend
- Log all requests for monitoring

**Dependencies:**
- FastAPI
- python-jose for JWT
- passlib for password hashing

## Data Models

### User Profile
```python
class UserProfile(BaseModel):
    user_id: str
    email: str
    password_hash: str
    location: Optional[Location]
    occupation: Optional[str]
    roles: List[str]  # e.g., ["voter", "parent", "business_owner"]
    interests: List[str]  # e.g., ["education", "environment", "healthcare"]
    created_at: datetime
    updated_at: datetime
```

### Location
```python
class Location(BaseModel):
    city: Optional[str]
    state: Optional[str]
    country: str
    latitude: Optional[float]
    longitude: Optional[float]
    jurisdiction_level: str  # "local", "state", "federal"
```

### Processed Query
```python
class ProcessedQuery(BaseModel):
    query_id: str
    raw_query: str
    keywords: List[str]
    entities: List[Entity]
    issue_type: IssueType
    sub_queries: List[str]
    processed_at: datetime
```

### Entity
```python
class Entity(BaseModel):
    text: str
    type: str  # "PERSON", "ORG", "GPE", "LAW", "EVENT", etc.
    start_char: int
    end_char: int
```

### Issue Type
```python
class IssueType(str, Enum):
    POLICY = "policy"
    EVENT = "event"
    LEGAL = "legal"
    CIVIC_SERVICE = "civic_service"
    ELECTION = "election"
    BUDGET = "budget"
    OTHER = "other"
```

### Raw Document
```python
class RawDocument(BaseModel):
    doc_id: str
    source: str  # "news_api", "gov_api", "web_scrape", "internal"
    url: str
    raw_content: str
    content_type: str  # "html", "json", "pdf", "text"
    retrieved_at: datetime
```

### Processed Document
```python
class ProcessedDocument(BaseModel):
    doc_id: str
    source: str
    url: str
    title: str
    content: str
    publisher: str
    published_date: Optional[datetime]
    location: Optional[Location]
    document_type: str  # "news", "policy", "legal", "report"
    metadata: Dict[str, Any]
    content_hash: str
    processed_at: datetime
```

### Chunk
```python
class Chunk(BaseModel):
    chunk_id: str
    doc_id: str
    content: str
    start_char: int
    end_char: int
    embedding: Optional[List[float]]  # Not stored in DB, computed on demand
    metadata: Dict[str, Any]  # Includes doc metadata
```

### Computed Metrics
```python
class ComputedMetrics(BaseModel):
    personal_relevance: PersonalRelevance
    geographic_analysis: GeographicAnalysis
    civic_dynamics: CivicDynamics
    actionability: Actionability

class PersonalRelevance(BaseModel):
    interest_alignment: float  # 0-1
    role_impact: float  # 0-1
    exposure_risk: float  # 0-1
    overall_score: float  # 0-1

class GeographicAnalysis(BaseModel):
    proximity_km: Optional[float]
    jurisdiction_match: bool
    relevance_score: float  # 0-1

class CivicDynamics(BaseModel):
    urgency_score: float  # 0-1
    lifecycle_stage: str  # "proposed", "active", "expired", "unknown"
    trend_momentum: float  # -1 to 1 (negative = declining, positive = growing)
    attention_signal: float  # 0-1

class Actionability(BaseModel):
    actions: List[Action]
    
class Action(BaseModel):
    action_id: str
    title: str
    description: str
    feasibility_score: float  # 0-1
    consequences_of_inaction: str
    action_type: str  # "contact", "attend", "sign", "donate", "vote", "learn"
```

### Explainer Page
```python
class ExplainerPage(BaseModel):
    explainer_id: str
    query_id: str
    user_id: str
    sections: Dict[SectionType, SectionOutput]
    generated_at: datetime
    cached: bool

class SectionType(str, Enum):
    HEADLINE = "headline"
    SUMMARY = "summary"
    STAKEHOLDERS = "stakeholders"
    POLICIES = "policies"
    ACTIONS = "actions"
    RELEVANCE = "relevance"
    SOURCES = "sources"
    UNCERTAINTY = "uncertainty"
    GLOSSARY = "glossary"

class SectionOutput(BaseModel):
    section_type: SectionType
    content: Dict[str, Any]  # Section-specific structured content
    source_mappings: List[SourceMapping]
    relevance_score: float  # 0-1, used for adaptive display
    generated_at: datetime

class SourceMapping(BaseModel):
    claim_id: str
    claim_text: str
    source_doc_ids: List[str]
    chunk_ids: List[str]
```

### Issue Record
```python
class IssueRecord(BaseModel):
    issue_id: str
    original_query: str
    processed_query: ProcessedQuery
    explainer_id: str
    followers: List[str]  # user_ids
    last_updated: datetime
    update_count: int
    created_at: datetime
```

### Notification
```python
class Notification(BaseModel):
    notification_id: str
    user_id: str
    issue_id: str
    update_summary: str
    significance_score: float  # 0-1
    read: bool
    created_at: datetime
```

### Cache Entry
```python
class CacheEntry(BaseModel):
    cache_key: str
    explainer_page: ExplainerPage
    ttl: int  # seconds
    created_at: datetime
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Core Architecture Properties

**Property 1: Computation Layer Determinism**
*For any* user profile, processed query, and set of retrieved documents, computing metrics twice with the same inputs SHALL produce identical results (all computations are deterministic, not probabilistic).
**Validates: Requirements 6.1, 6.2, 6.3, 7.1, 7.2, 8.1, 8.2, 8.3, 8.4, 9.1, 9.2, 9.3, 24.2**

**Property 2: LLM Role Constraint**
*For any* section generation, the LLM output SHALL NOT contain metrics, scores, or analytical values that were not provided in the input (LLM only phrases pre-computed results, does not compute new values).
**Validates: Requirements 4.5, 4.8, 6.6, 7.5, 8.6, 9.5, 18.3, 18.6, 24.4**

**Property 3: Section Gating Before LLM**
*For any* explainer generation, all decisions about which sections to include SHALL be made by the Computation Layer before any LLM invocation occurs (section relevance scoring and gating happens before generation, not during or after).
**Validates: Requirements 4.7, 14.2, 14.6, 18.5, 23.3**

**Property 4: Metrics Provided to LLM**
*For any* section generation, all pre-computed metrics from the Computation Layer SHALL be included in the LLM prompt as structured data.
**Validates: Requirements 6.4, 7.3, 8.5, 9.4, 24.3**

**Property 5: Computation Before Generation**
*For any* explainer generation, all metric computation SHALL complete before any LLM invocation begins (temporal ordering constraint).
**Validates: Requirements 4.3, 24.1**

### Evidence Grounding Properties

**Property 6: All Claims Sourced**
*For any* generated section, every factual claim SHALL be traceable to at least one retrieved source document with a specific source ID.
**Validates: Requirements 13.1, 13.3, 13.5, 23.1, 23.2, 23.5**

**Property 7: Evidence-Only Generation**
*For any* section generation, the LLM SHALL only generate statements that are directly supported by the provided evidence chunks (no claims without supporting evidence).
**Validates: Requirements 18.1, 18.2, 23.1, 23.4**

**Property 8: Insufficient Evidence Handling**
*For any* section where evidence quality is below threshold, the section SHALL either be omitted entirely or claims SHALL be moved to the Uncertainty section (no unsupported content generation).
**Validates: Requirements 13.4, 15.3, 26.1**

### Query Processing Properties

**Property 9: Keyword Extraction**
*For any* natural language query, the Query Processor SHALL extract at least one keyword from the input.
**Validates: Requirements 1.1**

**Property 10: Entity Recognition**
*For any* natural language query containing named entities, the Query Processor SHALL identify and extract those entities with their types.
**Validates: Requirements 1.2**

**Property 11: Issue Classification**
*For any* natural language query, the Query Processor SHALL classify it into exactly one issue type from the defined set.
**Validates: Requirements 1.3**

**Property 12: Sub-Query Generation**
*For any* natural language query, the Query Processor SHALL generate between 2 and 3 retrieval sub-queries.
**Validates: Requirements 1.4**

### Retrieval Properties

**Property 13: Multi-Source Retrieval**
*For any* set of sub-queries, the Retrieval System SHALL attempt to query all configured sources (news APIs, government APIs, vector database, and optionally web scrapers).
**Validates: Requirements 2.1, 2.2, 2.3, 2.4**

**Property 14: Error Resilience**
*For any* retrieval operation where one or more sources fail, the Retrieval System SHALL log the errors and continue processing with available sources (no complete failure due to partial source failure).
**Validates: Requirements 2.5, 17.3, 22.2, 26.2, 26.3**

**Property 15: Section-Specific Retrieval**
*For any* explainer generation, each section type SHALL have its own specialized retrieval query executed independently.
**Validates: Requirements 4.1**

**Property 16: Top-K Retrieval**
*For any* section generation, the Retrieval System SHALL return exactly K chunks (or fewer if insufficient documents exist) ranked by relevance.
**Validates: Requirements 4.2**

### Document Processing Properties

**Property 17: Document Normalization**
*For any* retrieved document, the Document Processor SHALL normalize it into a structured dictionary format with consistent fields.
**Validates: Requirements 3.1**

**Property 18: Metadata Extraction**
*For any* retrieved document, the Document Processor SHALL extract metadata including at minimum: source, URL, publisher, and document type.
**Validates: Requirements 3.2**

**Property 19: Document Chunking**
*For any* normalized document, the Document Processor SHALL split it into chunks with the specified size and overlap parameters.
**Validates: Requirements 3.3**

**Property 20: Chunk Embedding**
*For any* document chunk, the Document Processor SHALL generate an embedding vector of the expected dimensionality.
**Validates: Requirements 3.4**

**Property 21: Embedding Storage**
*For any* embedded chunk, the Document Processor SHALL store both the embedding in the vector database and the chunk text/metadata in the relational database.
**Validates: Requirements 3.5**

**Property 22: Document Serialization Round-Trip**
*For any* normalized document, serializing then deserializing SHALL produce an equivalent document structure (round-trip property).
**Validates: Requirements 3.6**

**Property 23: Document Deduplication**
*For any* set of documents being ingested, documents with identical content hashes SHALL be deduplicated before storage.
**Validates: Requirements 17.4**

### Generation Properties

**Property 24: Structured JSON Output**
*For any* section generation, the Generation Engine SHALL return output in valid JSON format conforming to the section's schema.
**Validates: Requirements 4.6**

**Property 25: Required Sections Present**
*For any* explainer page where evidence is sufficient, the platform SHALL include at minimum: Headline, Summary, and Sources sections.
**Validates: Requirements 5.1, 5.2, 5.7**

**Property 26: Section Relevance Gating**
*For any* section with a relevance score below the threshold, that section SHALL NOT be included in the final explainer page.
**Validates: Requirements 5.10, 14.3, 14.4**

**Property 27: No Empty Placeholders**
*For any* explainer page, sections that were gated out SHALL NOT appear as empty placeholders in the rendered output.
**Validates: Requirements 14.5**

**Property 28: Output Validation and Retry**
*For any* LLM output that contains unsupported claims or new computed metrics, the Generation Engine SHALL reject the output and retry with stricter constraints (up to max retries).
**Validates: Requirements 18.4**

### User and Profile Properties

**Property 29: User Registration**
*For any* valid user registration request, the Platform SHALL create a user profile in the database with a unique user ID.
**Validates: Requirements 11.1**

**Property 30: Authentication**
*For any* login attempt with valid credentials, the Platform SHALL authenticate the user and return an access token.
**Validates: Requirements 11.2**

**Property 31: Authentication Failure**
*For any* login attempt with invalid credentials, the Platform SHALL return an error and prevent access to personalized features.
**Validates: Requirements 11.5**

**Property 32: Profile Updates**
*For any* user profile update request, the Platform SHALL persist the changes to the relational database.
**Validates: Requirements 11.3**

**Property 33: Profile Retrieval**
*For any* personalized feature access, the Platform SHALL retrieve the user's profile from the database.
**Validates: Requirements 11.4**

**Property 34: Incomplete Profile Handling**
*For any* user profile with missing fields, the Computation Layer SHALL compute relevance metrics using only the available data without failing.
**Validates: Requirements 6.5**

### Caching Properties

**Property 35: Cache Check**
*For any* query, the Platform SHALL check the cache before initiating new retrieval and generation.
**Validates: Requirements 12.1**

**Property 36: Cache Hit Return**
*For any* query matching a cached explainer, the Platform SHALL return the cached result without regenerating.
**Validates: Requirements 12.2**

**Property 37: Cache Storage**
*For any* frequently processed query, the Platform SHALL store the generated explainer in the cache with appropriate TTL.
**Validates: Requirements 12.3**

**Property 38: Cache Invalidation on Update**
*For any* issue where new developments are detected, the Platform SHALL invalidate any cached explainer for that issue.
**Validates: Requirements 12.5, 25.3**

### Background Monitoring Properties

**Property 39: Issue Tracking**
*For any* explainer page viewed by a user, the Platform SHALL store the issue in the user's viewed issues list.
**Validates: Requirements 10.1**

**Property 40: Follow Marking**
*For any* issue followed by a user, the Platform SHALL mark it for background monitoring in the database.
**Validates: Requirements 10.2**

**Property 41: Background Update Execution**
*For any* scheduled background update run, the Background Updater SHALL check all followed issues for new developments.
**Validates: Requirements 10.3, 25.1**

**Property 42: Update Detection and Storage**
*For any* followed issue where new documents are found, the Background Updater SHALL update the stored issue records and record the update timestamp.
**Validates: Requirements 10.4, 10.6, 25.2, 25.5**

**Property 43: Update Notifications**
*For any* followed issue where new developments are detected, the Background Updater SHALL create notifications for all users following that issue.
**Validates: Requirements 10.5, 21.1, 25.4**

### Notification Properties

**Property 44: Notification Display**
*For any* user login, the Platform SHALL display all unread notifications for that user.
**Validates: Requirements 21.2**

**Property 45: Notification Interaction**
*For any* notification clicked by a user, the Platform SHALL navigate to the updated explainer page and mark the notification as read.
**Validates: Requirements 21.3**

**Property 46: Notification Dismissal**
*For any* notification dismissed by a user, the Platform SHALL mark it as read without navigation.
**Validates: Requirements 21.4**

### Error Handling and Resilience Properties

**Property 47: API Rate Limiting**
*For any* external API that returns a rate limit error, the Retrieval System SHALL implement exponential backoff before retrying.
**Validates: Requirements 22.1**

**Property 48: Fallback to Internal Sources**
*For any* query where all external sources fail, the Platform SHALL attempt to generate an explainer using only internal sources from the vector database.
**Validates: Requirements 22.3, 26.3**

**Property 49: Graceful Degradation**
*For any* query where partial evidence is available, the Platform SHALL generate an explainer with available sections and mark missing information in the Uncertainty section.
**Validates: Requirements 26.5**

**Property 50: Explicit Uncertainty**
*For any* failure or insufficient evidence, the Platform SHALL explicitly indicate uncertainty rather than fabricate information.
**Validates: Requirements 26.6**

### Transparency Properties

**Property 51: Metric Explanation**
*For any* displayed metric, the Platform SHALL provide an explanation of how the metric was computed.
**Validates: Requirements 27.1**

**Property 52: Relevance Factor Display**
*For any* Relevance Analysis section, the Platform SHALL show which factors contributed to the relevance score.
**Validates: Requirements 27.2**

**Property 53: Claim-Source Mapping**
*For any* Sources section, the Platform SHALL map each claim to its specific supporting sources.
**Validates: Requirements 27.3**

**Property 54: Uncertainty Explanation**
*For any* Uncertainty section, the Platform SHALL explain why the information is unavailable or uncertain.
**Validates: Requirements 27.4**

### Privacy Properties

**Property 55: Location Privacy**
*For any* relevance computation, the Computation Layer SHALL use user location only for scoring and SHALL NOT transmit it to external services.
**Validates: Requirements 28.1**

**Property 56: Data Encryption**
*For any* user profile storage, the Platform SHALL encrypt sensitive personal information in the database.
**Validates: Requirements 28.2**

**Property 57: Account Deletion**
*For any* user account deletion request, the Platform SHALL remove all personal data from the database.
**Validates: Requirements 28.3**

**Property 58: PII Exclusion from Cache**
*For any* cached explainer, the Platform SHALL NOT include personally identifiable information in the cached content.
**Validates: Requirements 28.4**

### Adaptability Properties

**Property 59: Issue Type Prioritization**
*For any* issue of a specific type (policy, event, legal), the Computation Layer SHALL adjust section relevance scores to prioritize appropriate sections for that issue type.
**Validates: Requirements 30.1, 30.2, 30.3, 30.4**

**Property 60: Dynamic Layout Adaptation**
*For any* explainer page, the layout and included sections SHALL be determined by computed relevance scores, not by fixed templates.
**Validates: Requirements 30.5**

## Error Handling

### Error Categories

**Retrieval Errors:**
- External API failures (rate limits, timeouts, authentication errors)
- Network connectivity issues
- Invalid or malformed responses from external sources

**Processing Errors:**
- Document parsing failures (corrupted or unsupported formats)
- Embedding generation failures
- Database connection errors

**Generation Errors:**
- LLM API failures (rate limits, timeouts, service unavailable)
- Invalid LLM outputs (schema validation failures, unsupported claims)
- Insufficient evidence for generation

**User Errors:**
- Invalid authentication credentials
- Malformed query inputs
- Unauthorized access attempts

### Error Handling Strategies

**Graceful Degradation:**
- Continue with partial results when some sources fail
- Generate explainers with available sections when evidence is incomplete
- Use cached or internal sources as fallback when external sources fail

**Explicit Uncertainty:**
- Mark information as uncertain when evidence is insufficient
- Include Uncertainty section to acknowledge gaps
- Never fabricate information to fill gaps

**Retry with Backoff:**
- Implement exponential backoff for rate-limited APIs
- Retry LLM generation with stricter constraints on validation failures
- Maximum retry attempts to prevent infinite loops

**Logging and Monitoring:**
- Log all errors with context for debugging
- Track error rates for monitoring system health
- Alert on critical failures (database unavailable, all sources failing)

**User Communication:**
- Return clear error messages for user-facing failures
- Provide progress updates during long-running operations
- Explain limitations when partial results are returned

## Testing Strategy

### Dual Testing Approach

The platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, missing data, boundary conditions)
- Error conditions (API failures, invalid inputs, authentication errors)
- Integration points between components
- UI interactions and navigation flows

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Minimum 100 iterations per property test
- Each property test references its design document property
- Tag format: `Feature: civic-engagement-platform, Property {number}: {property_text}`

### Property-Based Testing Configuration

**Framework:** Use Hypothesis (Python) for property-based testing

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Shrinking enabled to find minimal failing examples
- Seed-based reproducibility for debugging
- Timeout limits to prevent infinite generation

**Test Tagging:**
Each property test must include a comment referencing the design property:
```python
@given(...)
def test_computation_determinism(...):
    """
    Feature: civic-engagement-platform
    Property 1: Computation Layer Determinism
    
    For any user profile, processed query, and set of retrieved documents,
    computing metrics twice with the same inputs SHALL produce identical results.
    """
    # Test implementation
```

### Testing Priorities

**Critical Path Testing:**
1. Query processing and retrieval (Properties 9-16)
2. Computation Layer determinism and LLM constraints (Properties 1-5)
3. Evidence grounding and source attribution (Properties 6-8)
4. Section generation and gating (Properties 24-28)

**Secondary Testing:**
5. Document processing and storage (Properties 17-23)
6. User authentication and profiles (Properties 29-34)
7. Caching and performance (Properties 35-38)
8. Background monitoring and notifications (Properties 39-46)

**Tertiary Testing:**
9. Error handling and resilience (Properties 47-50)
10. Transparency and privacy (Properties 51-58)
11. Adaptability (Properties 59-60)

### Integration Testing

**End-to-End Flows:**
- Complete query-to-explainer generation flow
- User registration, login, and profile management flow
- Issue following and notification flow
- Cache hit and miss scenarios

**Component Integration:**
- Query Processor → Retrieval System
- Retrieval System → Document Processor
- Computation Layer → Generation Engine
- Generation Engine → LLM API
- Background Updater → Notification System

**External Service Mocking:**
- Mock external APIs for consistent testing
- Simulate API failures and rate limits
- Test fallback behaviors with mocked failures

### Performance Testing

**Load Testing:**
- Concurrent query processing
- Cache performance under load
- Database query optimization
- Background updater scalability

**Latency Testing:**
- Cache hit response time (target: <500ms)
- New explainer generation time (target: <10s for 95% of queries)
- API response times for all endpoints

### Security Testing

**Authentication Testing:**
- Invalid credential handling
- Token expiration and refresh
- Unauthorized access prevention

**Privacy Testing:**
- PII exclusion from logs and caches
- Data encryption verification
- Account deletion completeness

**Input Validation:**
- SQL injection prevention
- XSS prevention in generated content
- API input sanitization

