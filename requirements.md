# Requirements Document

## Introduction

The Civic Engagement Platform is an AI-assisted civic explainer system that transforms natural language queries about civic issues, incidents, or headlines into structured, evidence-grounded explainer pages. The platform helps users understand complex civic matters, evaluate personal relevance, learn legal and policy context, identify stakeholders, and take meaningful action.

### System Architecture Philosophy

**This is NOT a chatbot or conversational AI system.** The platform does not engage in dialogue or answer follow-up questions. Instead, it generates a single, comprehensive, structured explainer page for each user query.

**This is NOT a simple question-answering RAG system.** The AI component is used exclusively for phrasing and formatting results into natural language. All reasoning, scoring, decision logic, and section gating happens in the backend using:
- Retrieved evidence from authoritative sources
- Computed signals (relevance scores, geographic proximity, urgency metrics, etc.)
- Deterministic algorithms for section selection and content structuring

The LLM receives pre-computed structured data and evidence, then formats this information into coherent, readable sections. The LLM performs language reasoning and explanation grounded strictly on verified evidence and computed civic signals.

### Core System Behavior

When a user enters a query, the system:
1. Understands the issue using NLP (classification + entity extraction)
2. Retrieves supporting documents from trusted sources
3. Computes civic relevance and impact metrics using deterministic algorithms
4. Decides which explainer sections apply based on scoring logic
5. Generates a structured explainer by having the LLM phrase pre-computed results

The system must not produce unsupported claims or hallucinated information. All factual content originates from retrieved evidence, and all analytical insights come from backend computation.

## Glossary

- **Platform**: The Civic Engagement Platform system
- **Query_Processor**: Component that processes natural language user input
- **Retrieval_System**: RAG pipeline that fetches information from external and internal sources
- **Document_Processor**: Component that normalizes and embeds retrieved documents
- **Computation_Layer**: Component that calculates structured signals (relevance, geography, dynamics, actionability)
- **Generation_Engine**: LLM-based component that phrases pre-computed results and produces structured JSON output (does not perform reasoning or analysis)
- **Background_Updater**: Scheduler that monitors followed issues for new developments
- **Vector_Database**: FAISS-based storage for embedded document chunks
- **Relational_Database**: PostgreSQL storage for user data and issue metadata
- **Explainer_Page**: Structured output page containing multiple sections about an issue
- **Section**: Individual component of an explainer page (e.g., Summary, Stakeholders, Actions)
- **Chunk**: Segmented portion of a retrieved document
- **Evidence**: Retrieved content used to ground LLM generation
- **User**: Person interacting with the platform
- **Issue**: A civic matter, incident, or headline being analyzed

## Requirements

### Requirement 1: Natural Language Query Processing

**User Story:** As a user, I want to enter civic issues in natural language, so that I can get information without needing to format my query precisely.

#### Acceptance Criteria

1. WHEN a user submits a natural language query, THE Query_Processor SHALL extract keywords from the input
2. WHEN a user submits a natural language query, THE Query_Processor SHALL perform Named Entity Recognition to identify entities
3. WHEN a user submits a natural language query, THE Query_Processor SHALL classify the issue type (policy, event, legal, civic service)
4. WHEN a user submits a natural language query, THE Query_Processor SHALL generate 2-3 retrieval sub-queries for the Retrieval_System
5. WHEN the query contains ambiguous terms, THE Query_Processor SHALL use context to disambiguate entities

### Requirement 2: Information Retrieval from Multiple Sources

**User Story:** As a user, I want the platform to gather information from authoritative sources, so that I receive accurate and comprehensive information.

#### Acceptance Criteria

1. WHEN the Retrieval_System receives sub-queries, THE Retrieval_System SHALL query public news APIs for relevant articles
2. WHEN the Retrieval_System receives sub-queries, THE Retrieval_System SHALL query public policy and government APIs for official documents
3. WHERE web scraping is configured, WHEN the Retrieval_System receives sub-queries, THE Retrieval_System SHALL scrape relevant web sources
4. WHEN the Retrieval_System receives sub-queries, THE Retrieval_System SHALL query the Vector_Database for previously ingested documents
5. WHEN retrieval from any source fails, THE Retrieval_System SHALL log the error and continue with available sources

### Requirement 3: Document Normalization and Storage

**User Story:** As a system administrator, I want retrieved documents to be processed consistently, so that the system can efficiently search and retrieve information.

#### Acceptance Criteria

1. WHEN a document is retrieved, THE Document_Processor SHALL normalize it into a structured dictionary format
2. WHEN a document is retrieved, THE Document_Processor SHALL extract metadata including location, date, publisher, and type
3. WHEN a document is normalized, THE Document_Processor SHALL split it into chunks for embedding
4. WHEN a document is split into chunks, THE Document_Processor SHALL embed each chunk using an embedding model
5. WHEN chunks are embedded, THE Document_Processor SHALL store them in the Vector_Database with associated metadata
6. FOR ALL normalized documents, serializing then deserializing SHALL produce an equivalent document structure

### Requirement 4: Section-Wise Content Generation

**User Story:** As a user, I want each section of the explainer page to be based on relevant evidence and pre-computed analysis, so that I can trust the information provided.

#### Acceptance Criteria

1. WHEN generating an Explainer_Page, THE Generation_Engine SHALL create separate retrieval queries for each Section
2. WHEN generating a Section, THE Retrieval_System SHALL retrieve the top K relevant chunks for that Section
3. WHEN generating a Section, THE Computation_Layer SHALL compute all necessary metrics and scores before LLM invocation
4. WHEN generating a Section, THE Generation_Engine SHALL provide the LLM with retrieved evidence and pre-computed metrics as structured input
5. WHEN generating a Section, THE Generation_Engine SHALL use the LLM only to phrase the pre-computed results into natural language
6. WHEN generating a Section, THE Generation_Engine SHALL return structured JSON output, not free text
7. WHEN insufficient evidence exists for a Section, THE Computation_Layer SHALL mark that Section for removal before LLM invocation
8. FOR ALL Sections, the LLM SHALL NOT compute metrics, perform analysis, or make decisions—it SHALL only format provided data

### Requirement 5: Structured Explainer Page Output

**User Story:** As a user, I want to see a well-organized explainer page, so that I can quickly find the information I need.

#### Acceptance Criteria

1. WHEN an Explainer_Page is generated, THE Platform SHALL include a Refined Accurate Headline section
2. WHEN an Explainer_Page is generated, THE Platform SHALL include a Summary/Description section
3. WHEN an Explainer_Page is generated, THE Platform SHALL include a Stakeholders section
4. WHEN an Explainer_Page is generated, THE Platform SHALL include a Policies and Legalities section
5. WHEN an Explainer_Page is generated, THE Platform SHALL include a personalized Actions section
6. WHEN an Explainer_Page is generated, THE Platform SHALL include a Relevance Analysis section
7. WHEN an Explainer_Page is generated, THE Platform SHALL include a Sources section with claim-mapped citations
8. WHEN an Explainer_Page is generated, THE Platform SHALL include a What's Uncertain section
9. WHEN an Explainer_Page is generated, THE Platform SHALL include a Glossary section
10. WHEN a Section scores below the relevance threshold, THE Platform SHALL remove that Section from the Explainer_Page

### Requirement 6: Personal Relevance Computation

**User Story:** As a user, I want to understand how an issue affects me personally, so that I can prioritize my attention and actions.

#### Acceptance Criteria

1. WHEN computing personal relevance, THE Computation_Layer SHALL calculate interest alignment based on user profile using deterministic algorithms
2. WHEN computing personal relevance, THE Computation_Layer SHALL calculate user role impact based on user occupation and roles using deterministic algorithms
3. WHEN computing personal relevance, THE Computation_Layer SHALL calculate personal exposure risk based on user location and demographics using deterministic algorithms
4. WHEN personal relevance is computed, THE Computation_Layer SHALL provide these pre-computed metrics to the Generation_Engine
5. WHEN a user profile is incomplete, THE Computation_Layer SHALL compute relevance using available data only
6. FOR ALL relevance metrics, the LLM SHALL NOT compute or infer values—it SHALL only phrase the pre-computed metrics provided by the Computation_Layer

### Requirement 7: Geographic Analysis

**User Story:** As a user, I want to know if an issue affects my local area, so that I can understand its proximity and jurisdiction.

#### Acceptance Criteria

1. WHEN computing geographic analysis, THE Computation_Layer SHALL calculate local proximity to the event based on user location using deterministic algorithms
2. WHEN computing geographic analysis, THE Computation_Layer SHALL determine jurisdiction match between user location and issue location using deterministic algorithms
3. WHEN geographic analysis is computed, THE Computation_Layer SHALL provide these pre-computed metrics to the Generation_Engine
4. WHEN location data is unavailable, THE Computation_Layer SHALL skip geographic analysis for that issue
5. FOR ALL geographic metrics, the LLM SHALL NOT compute or infer values—it SHALL only phrase the pre-computed metrics provided by the Computation_Layer

### Requirement 8: Civic Dynamics Analysis

**User Story:** As a user, I want to understand the urgency and momentum of an issue, so that I can gauge its importance and trajectory.

#### Acceptance Criteria

1. WHEN computing civic dynamics, THE Computation_Layer SHALL calculate an issue urgency score based on temporal factors using deterministic algorithms
2. WHEN computing civic dynamics, THE Computation_Layer SHALL determine the policy lifecycle stage (proposed, active, expired) using deterministic algorithms
3. WHEN computing civic dynamics, THE Computation_Layer SHALL calculate trend momentum based on recent activity using deterministic algorithms
4. WHEN computing civic dynamics, THE Computation_Layer SHALL calculate a community attention signal based on engagement metrics using deterministic algorithms
5. WHEN civic dynamics are computed, THE Computation_Layer SHALL provide these pre-computed metrics to the Generation_Engine
6. FOR ALL civic dynamics metrics, the LLM SHALL NOT compute or infer values—it SHALL only phrase the pre-computed metrics provided by the Computation_Layer

### Requirement 9: Actionability Computation

**User Story:** As a user, I want personalized action suggestions, so that I can take meaningful steps on issues that matter to me.

#### Acceptance Criteria

1. WHEN computing actionability, THE Computation_Layer SHALL generate personalized action suggestions based on user profile and issue context using deterministic algorithms
2. WHEN computing actionability, THE Computation_Layer SHALL order actions by feasibility for the specific user using deterministic algorithms
3. WHEN computing actionability, THE Computation_Layer SHALL compute consequences of inaction for each suggested action using deterministic algorithms
4. WHEN actionability is computed, THE Computation_Layer SHALL provide these pre-computed suggestions to the Generation_Engine
5. FOR ALL action suggestions, the LLM SHALL NOT generate or infer actions—it SHALL only phrase the pre-computed suggestions provided by the Computation_Layer

### Requirement 10: Background Issue Monitoring

**User Story:** As a user, I want to receive updates on issues I'm following, so that I stay informed about new developments without manually checking.

#### Acceptance Criteria

1. WHEN a user views an Explainer_Page, THE Platform SHALL store the issue in the user's viewed issues list
2. WHEN a user follows an issue, THE Platform SHALL mark it for background monitoring in the Relational_Database
3. WHEN the Background_Updater runs on schedule, THE Background_Updater SHALL fetch new developments for all followed issues
4. WHEN new developments are found, THE Background_Updater SHALL update the stored issue records in the Relational_Database
5. WHEN new developments are found, THE Background_Updater SHALL trigger notifications to users following that issue
6. WHEN the Background_Updater processes an issue, THE Background_Updater SHALL record the last update timestamp

### Requirement 11: User Authentication and Profile Management

**User Story:** As a user, I want to create an account and manage my profile, so that I can receive personalized relevance analysis and follow issues.

#### Acceptance Criteria

1. WHEN a new user registers, THE Platform SHALL create a user profile in the Relational_Database
2. WHEN a user logs in, THE Platform SHALL authenticate the user credentials
3. WHEN a user updates their profile, THE Platform SHALL store location, occupation, roles, and interests in the Relational_Database
4. WHEN a user accesses personalized features, THE Platform SHALL retrieve the user profile from the Relational_Database
5. WHEN authentication fails, THE Platform SHALL return an error message and prevent access to personalized features

### Requirement 12: Caching for Performance

**User Story:** As a user, I want fast response times, so that I can quickly access information without waiting.

#### Acceptance Criteria

1. WHEN a query is processed, THE Platform SHALL check the Cache_Layer for recently generated explainers
2. WHEN a cache hit occurs, THE Platform SHALL return the cached Explainer_Page without regenerating
3. WHEN a query is processed frequently, THE Platform SHALL store the result in the Cache_Layer
4. WHEN cached content exceeds the retention period, THE Platform SHALL invalidate and remove it from the Cache_Layer
5. WHEN new developments are detected for a cached issue, THE Platform SHALL invalidate the cached Explainer_Page

### Requirement 13: Evidence Grounding and Source Attribution

**User Story:** As a user, I want to see sources for claims made in the explainer, so that I can verify information and assess credibility.

#### Acceptance Criteria

1. WHEN generating content, THE Generation_Engine SHALL map each claim to specific source documents
2. WHEN an Explainer_Page is generated, THE Platform SHALL include a Sources section listing all referenced documents
3. WHEN a claim is made, THE Platform SHALL link the claim to its supporting evidence in the Sources section
4. WHEN insufficient evidence exists for a claim, THE Generation_Engine SHALL include the claim in the What's Uncertain section instead
5. FOR ALL claims in an Explainer_Page, each claim SHALL be traceable to at least one source document

### Requirement 14: Adaptive UI Section Display

**User Story:** As a user, I want to see only relevant sections, so that I'm not overwhelmed with irrelevant information.

#### Acceptance Criteria

1. WHEN an Explainer_Page is being prepared, THE Computation_Layer SHALL calculate a relevance score for each Section using deterministic algorithms
2. WHEN a Section's relevance score is below the threshold, THE Computation_Layer SHALL mark that Section for removal before LLM invocation
3. WHEN all Sections are scored, THE Platform SHALL invoke the Generation_Engine only for Sections that passed the relevance threshold
4. WHEN an Explainer_Page is rendered, THE Platform SHALL render only the generated Sections in the UI
5. WHEN a Section is removed, THE Platform SHALL not display empty placeholders or section headers
6. FOR ALL section gating decisions, the LLM SHALL NOT decide which sections to include—the Computation_Layer SHALL make these decisions

### Requirement 15: Uncertainty Acknowledgment

**User Story:** As a user, I want to know what information is uncertain or unavailable, so that I can understand the limitations of the analysis.

#### Acceptance Criteria

1. WHEN generating an Explainer_Page, THE Generation_Engine SHALL identify claims that lack sufficient evidence
2. WHEN generating an Explainer_Page, THE Generation_Engine SHALL identify information gaps in the retrieved evidence
3. WHEN uncertain information is identified, THE Platform SHALL include it in the What's Uncertain section
4. WHEN no uncertainties are identified, THE Platform SHALL omit the What's Uncertain section

### Requirement 16: Glossary Generation

**User Story:** As a user, I want definitions of technical or domain-specific terms, so that I can understand the issue without prior expertise.

#### Acceptance Criteria

1. WHEN generating an Explainer_Page, THE Generation_Engine SHALL identify technical and domain-specific terms
2. WHEN technical terms are identified, THE Generation_Engine SHALL generate definitions for the Glossary section
3. WHEN a term appears in the Explainer_Page, THE Platform SHALL link it to its definition in the Glossary
4. WHEN no technical terms are identified, THE Platform SHALL omit the Glossary section

### Requirement 17: Scalable Document Ingestion

**User Story:** As a system administrator, I want the platform to handle large volumes of documents, so that the system remains responsive as the knowledge base grows.

#### Acceptance Criteria

1. WHEN documents are ingested, THE Document_Processor SHALL process them asynchronously to avoid blocking
2. WHEN the ingestion queue grows large, THE Platform SHALL scale processing resources to maintain throughput
3. WHEN a document fails to process, THE Document_Processor SHALL log the error and continue processing other documents
4. WHEN documents are ingested, THE Platform SHALL deduplicate identical documents before storage

### Requirement 18: Low Hallucination Tolerance

**User Story:** As a user, I want accurate information without fabricated content, so that I can trust the platform for civic decision-making.

#### Acceptance Criteria

1. WHEN generating content, THE Generation_Engine SHALL only use retrieved evidence and pre-computed metrics as input to the LLM
2. WHEN generating content, THE Generation_Engine SHALL not allow the LLM to generate claims without supporting evidence
3. WHEN generating content, THE Generation_Engine SHALL not allow the LLM to compute metrics, perform analysis, or make decisions
4. WHEN the LLM attempts to generate unsupported content, THE Generation_Engine SHALL reject the output and regenerate with stricter constraints
5. WHEN evidence is insufficient, THE Computation_Layer SHALL mark the information as uncertain before LLM invocation
6. FOR ALL generated content, the LLM SHALL only phrase and format pre-computed results and retrieved evidence—it SHALL NOT perform reasoning or analysis

### Requirement 19: Headline Feed Display

**User Story:** As a user, I want to browse recent civic issues, so that I can discover topics of interest.

#### Acceptance Criteria

1. WHEN a user accesses the Platform, THE Platform SHALL display a scrollable feed of recent headlines
2. WHEN a user scrolls the feed, THE Platform SHALL load additional headlines dynamically
3. WHEN a user clicks a headline, THE Platform SHALL navigate to the corresponding Explainer_Page
4. WHEN headlines are displayed, THE Platform SHALL show a brief preview and relevance indicator for each

### Requirement 20: Progress Tracking for Generation

**User Story:** As a user, I want to see progress while my explainer is being generated, so that I know the system is working and understand how long to wait.

#### Acceptance Criteria

1. WHEN an Explainer_Page is being generated, THE Platform SHALL display a progress indicator to the user
2. WHEN each processing stage completes, THE Platform SHALL update the progress indicator with the current stage
3. WHEN generation completes, THE Platform SHALL hide the progress indicator and display the Explainer_Page
4. WHEN generation fails, THE Platform SHALL display an error message with details

### Requirement 21: Notification System

**User Story:** As a user, I want to receive notifications about updates to followed issues, so that I stay informed without constantly checking the platform.

#### Acceptance Criteria

1. WHEN new developments are detected for a followed issue, THE Platform SHALL create a notification for the user
2. WHEN a user logs in, THE Platform SHALL display unread notifications
3. WHEN a user clicks a notification, THE Platform SHALL navigate to the updated Explainer_Page and mark the notification as read
4. WHEN a user dismisses a notification, THE Platform SHALL mark it as read without navigating

### Requirement 22: API Rate Limiting and Error Handling

**User Story:** As a system administrator, I want the platform to handle API failures gracefully, so that temporary outages don't break the entire system.

#### Acceptance Criteria

1. WHEN an external API rate limit is reached, THE Retrieval_System SHALL implement exponential backoff before retrying
2. WHEN an external API returns an error, THE Retrieval_System SHALL log the error and continue with other sources
3. WHEN all external sources fail, THE Platform SHALL generate an Explainer_Page using only internal sources if available
4. WHEN no sources are available, THE Platform SHALL return an error message to the user explaining the issue

### Requirement 23: Evidence Constraint Enforcement

**User Story:** As a user, I want all statements in the explainer to be supported by sources, so that I can verify the information independently.

#### Acceptance Criteria

1. WHEN generating any Section, THE Generation_Engine SHALL only generate statements that are directly supported by retrieved sources
2. WHEN generating any Section, THE Generation_Engine SHALL link each paragraph to its supporting evidence
3. WHEN retrieved evidence is insufficient for a claim, THE Computation_Layer SHALL mark the claim as uncertain before LLM invocation
4. WHEN a claim cannot be supported, THE Generation_Engine SHALL omit the claim rather than generate unsupported content
5. FOR ALL generated statements, each statement SHALL be traceable to specific retrieved evidence

### Requirement 24: Computation Layer Completeness

**User Story:** As a system administrator, I want all analytical computations to happen in the backend, so that the system produces consistent, verifiable results.

#### Acceptance Criteria

1. WHEN processing a query, THE Computation_Layer SHALL compute all required metrics before invoking the LLM
2. WHEN computing metrics, THE Computation_Layer SHALL use only deterministic algorithms and retrieved data
3. WHEN providing input to the LLM, THE Generation_Engine SHALL include all pre-computed metrics as structured data
4. WHEN the LLM generates output, THE Generation_Engine SHALL validate that no new metrics were computed by the LLM
5. FOR ALL metrics displayed in the Explainer_Page, each metric SHALL originate from the Computation_Layer, not the LLM

### Requirement 25: Data Freshness and Update Scheduling

**User Story:** As a user, I want to receive timely updates on followed issues, so that I don't miss important developments.

#### Acceptance Criteria

1. WHEN the Background_Updater runs, THE Background_Updater SHALL check for new developments on all followed issues
2. WHEN new developments are detected, THE Background_Updater SHALL update the stored issue data in the Relational_Database
3. WHEN new developments are detected, THE Background_Updater SHALL invalidate cached Explainer_Pages for that issue
4. WHEN new developments are detected, THE Background_Updater SHALL trigger notifications to all users following that issue
5. WHEN the Background_Updater completes, THE Background_Updater SHALL record the update timestamp for each processed issue
6. FOR ALL followed issues, the Background_Updater SHALL run at configurable intervals (e.g., hourly, daily)

### Requirement 26: Failure Handling and Graceful Degradation

**User Story:** As a user, I want the platform to provide partial results when some data is unavailable, so that I still receive useful information.

#### Acceptance Criteria

1. WHEN evidence is insufficient for a Section, THE Platform SHALL omit that Section rather than generate unsupported content
2. WHEN a computation fails, THE Computation_Layer SHALL log the error and continue with other computations
3. WHEN external APIs fail, THE Retrieval_System SHALL use cached or internal sources as fallback
4. WHEN no evidence is available for a query, THE Platform SHALL return an error message explaining the limitation
5. WHEN partial evidence is available, THE Platform SHALL generate an Explainer_Page with available Sections and mark missing information in the What's Uncertain section
6. FOR ALL failures, the Platform SHALL explicitly indicate uncertainty rather than fabricate answers

### Requirement 27: Explainability and Transparency

**User Story:** As a user, I want to understand how the platform arrived at its analysis, so that I can assess the quality and reliability of the information.

#### Acceptance Criteria

1. WHEN displaying any metric, THE Platform SHALL provide a brief explanation of how the metric was computed
2. WHEN displaying the Relevance Analysis section, THE Platform SHALL show which factors contributed to the relevance score
3. WHEN displaying the Sources section, THE Platform SHALL map each claim to its specific supporting sources
4. WHEN displaying the What's Uncertain section, THE Platform SHALL explain why certain information is unavailable or uncertain
5. FOR ALL analytical outputs, the Platform SHALL provide transparency into the computation methodology

### Requirement 28: Privacy and Data Protection

**User Story:** As a user, I want my personal information to be used only for personalization, so that my privacy is protected.

#### Acceptance Criteria

1. WHEN computing relevance metrics, THE Computation_Layer SHALL use user location only for scoring and SHALL NOT store or transmit it to external services
2. WHEN storing user profiles, THE Platform SHALL encrypt sensitive personal information in the Relational_Database
3. WHEN a user deletes their account, THE Platform SHALL remove all personal data from the Relational_Database
4. WHEN generating Explainer_Pages, THE Platform SHALL not include personally identifiable information in cached results
5. FOR ALL user data, the Platform SHALL comply with applicable privacy regulations (e.g., GDPR, CCPA)

### Requirement 29: Performance and Response Time

**User Story:** As a user, I want fast response times, so that I can quickly access information without long waits.

#### Acceptance Criteria

1. WHEN a query matches a cached Explainer_Page, THE Platform SHALL return the result within 500ms
2. WHEN generating a new Explainer_Page, THE Platform SHALL return the result within 10 seconds for 95% of queries
3. WHEN retrieval takes longer than expected, THE Platform SHALL display progress updates to the user
4. WHEN the system is under high load, THE Platform SHALL queue requests and provide estimated wait times
5. FOR ALL cached issues, the Platform SHALL serve results with minimal latency

### Requirement 30: Adaptability Across Issue Categories

**User Story:** As a user, I want the explainer format to adapt to different types of issues, so that I receive the most relevant information for each issue type.

#### Acceptance Criteria

1. WHEN processing a policy issue, THE Platform SHALL prioritize the Policies and Legalities section
2. WHEN processing a local event, THE Platform SHALL prioritize the Geographic Analysis and Stakeholders sections
3. WHEN processing a legal issue, THE Platform SHALL prioritize the Policies and Legalities and Actions sections
4. WHEN processing any issue, THE Computation_Layer SHALL adjust section relevance scores based on issue type
5. FOR ALL issue types, the Platform SHALL dynamically adapt the Explainer_Page layout based on computed relevance scores
