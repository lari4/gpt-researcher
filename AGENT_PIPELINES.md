# GPT Researcher: Agent Workflows and Pipelines Documentation

## Executive Summary

GPT Researcher is a modular research agent framework that conducts multi-stage research and generates comprehensive reports. The system supports multiple research pipelines, each with different orchestration patterns, data flows, and report generation strategies.

**Key Architecture Principles:**
- **Skills-based Design**: Core functionality split into specialized skills (ResearchConductor, ReportGenerator, DeepResearchSkill, SourceCurator, etc.)
- **Pluggable Retrievers**: Multiple retrieval backends (web search, MCP tools, vector stores, local documents)
- **Modular Context Management**: Separate compression and retrieval layers for context optimization
- **Configuration-driven Behavior**: MCP strategy, report types, and source handling all configurable
- **Streaming Output**: Real-time progress tracking via WebSocket

---

## 1. ARCHITECTURE OVERVIEW

### Entry Points and Main Classes

#### 1.1 Main Researcher Class: `GPTResearcher`
**File**: `/home/user/gpt-researcher/gpt_researcher/agent.py`

```python
class GPTResearcher:
    """
    Main orchestrator for the research pipeline.
    Manages all components and coordinates the research workflow.
    
    Core Responsibilities:
    - Initialize research configuration
    - Orchestrate research phase
    - Generate reports
    - Track costs and resources
    """
```

**Key Parameters:**
- `query`: Research topic/question
- `report_type`: Type of report (research_report, detailed_report, deep, subtopic_report, etc.)
- `report_source`: Data source (web, local, hybrid, azure, langchain_vectorstore)
- `tone`: Report tone (Objective, Formal, Analytical, etc.)
- `mcp_configs`: List of MCP server configurations for tool-based research
- `mcp_strategy`: "fast" (default), "deep", or "disabled" for MCP execution

**Core Skills Initialized:**
```python
self.research_conductor = ResearchConductor(self)
self.report_generator = ReportGenerator(self)
self.context_manager = ContextManager(self)
self.scraper_manager = BrowserManager(self)
self.source_curator = SourceCurator(self)
self.deep_researcher = DeepResearchSkill(self)  # Only for deep reports
```

#### 1.2 Backend Orchestration
**File**: `/home/user/gpt-researcher/backend/server/app.py`

The FastAPI server provides HTTP/WebSocket endpoints that:
1. Accept research requests
2. Delegate to report type implementations (BasicReport, DetailedReport)
3. Stream progress via WebSocket
4. Generate output files (PDF, DOCX, Markdown)

---

## 2. RESEARCH PIPELINES AND REPORT TYPES

### 2.1 Report Types and Their Pipelines

| Report Type | Implementation | Pipeline Complexity | Key Features |
|------------|---------------|--------------------|------------|
| `research_report` | BasicReport | Simple | Single-pass research + report |
| `detailed_report` | DetailedReport | Complex | Main research → Subtopics → Assembly |
| `deep` | DeepResearchSkill | Very Complex | Hierarchical research with breadth/depth |
| `subtopic_report` | (inline) | Medium | Single subtopic with context reuse |
| `resource_report` | (via prompt) | Simple | Bibliography/resource focus |
| `outline_report` | (via prompt) | Simple | Structural outline focus |
| `custom_report` | (via prompt) | Simple | Custom prompt-driven |

### 2.2 Basic Report Pipeline

**File**: `/home/user/gpt-researcher/backend/report_type/basic_report/basic_report.py`

```
BasicReport Pipeline:
├─ [1] Initialize GPTResearcher
│   └─ Config loaded, skills initialized
├─ [2] Conduct Research (async)
│   └─ ResearchConductor.conduct_research()
│       ├─ Choose agent/role if not provided
│       ├─ Process based on source type
│       ├─ Generate sub-queries
│       ├─ Execute retrievers (web, MCP, local, hybrid, etc.)
│       ├─ Scrape URLs
│       ├─ Compress context
│       └─ Curate sources (optional)
├─ [3] Write Report (async)
│   └─ ReportGenerator.write_report()
│       ├─ Prepare research context
│       ├─ Call LLM with agent role prompt
│       └─ Stream report via websocket
└─ [4] Post-processing
    ├─ Add references
    ├─ Format output (markdown/pdf/docx)
    └─ Return report content
```

**Code Example:**
```python
class BasicReport:
    async def run(self):
        await self.gpt_researcher.conduct_research()
        report = await self.gpt_researcher.write_report()
        return report
```

**Data Flow:**
```
Research Query
    ↓
[Agent Selection] → Agent: "Tech Analyst", Role: "..."
    ↓
[Sub-query Generation] → ["Query 1", "Query 2", "Query 3"]
    ↓
[Parallel Retrieval]
    ├─ Web Search → [{title, href, body}, ...]
    ├─ MCP Tools → [{title, href, body}, ...]
    └─ ...
    ↓
[URL Scraping] → [{content, url, title}, ...]
    ↓
[Context Compression] → Relevant chunks using embeddings
    ↓
[Source Curation] → Top N ranked sources
    ↓
[Report Generation with LLM] → Markdown report
    ↓
Report Output
```

### 2.3 Detailed Report Pipeline

**File**: `/home/user/gpt-researcher/backend/report_type/detailed_report/detailed_report.py`

```
DetailedReport Pipeline:
├─ [1] Initialize GPTResearcher
├─ [2] Initial Research (async)
│   └─ ResearchConductor.conduct_research() with main query
├─ [3] Generate Subtopics (async)
│   └─ ReportGenerator.get_subtopics()
│       ├─ Send context + main query to LLM
│       └─ Extract subtopic list from response
├─ [4] For Each Subtopic (parallel where possible):
│   ├─ [4a] Initialize Subtopic Researcher
│   │   └─ New GPTResearcher with parent_query set
│   ├─ [4b] Conduct Subtopic Research
│   │   └─ Reuse main context + search for subtopic-specific info
│   ├─ [4c] Generate Draft Section Titles
│   │   └─ LLM generates outline for subtopic
│   ├─ [4d] Get Similar Written Contents
│   │   └─ Find existing sections matching draft titles
│   ├─ [4e] Write Subtopic Report
│   │   └─ LLM writes subtopic section with context
│   ├─ [4f] Extract Headers and Sections
│   │   └─ Parse markdown structure
│   └─ [4g] Accumulate Global Context
│       └─ Merge all subtopic research into global context
├─ [5] Write Introduction (async)
│   └─ LLM generates intro based on main query + global context
├─ [6] Generate Table of Contents
│   └─ Parse report structure
├─ [7] Write Conclusion (async)
│   └─ LLM generates conclusion from full report body
└─ [8] Assemble Final Report
    └─ [Intro] + [TOC] + [Body] + [Conclusion with References]
```

**Code Example:**
```python
class DetailedReport:
    async def run(self) -> str:
        await self._initial_research()
        subtopics = await self._get_all_subtopics()
        report_introduction = await self.gpt_researcher.write_introduction()
        _, report_body = await self._generate_subtopic_reports(subtopics)
        report = await self._construct_detailed_report(
            report_introduction, report_body
        )
        return report
```

**Data Flow:**
```
Main Query
    ↓
[Main Research] → Global Context
    ↓
[Subtopic Generation] → ["Subtopic 1", "Subtopic 2", ...]
    ↓
For Each Subtopic (Parallel):
    ├─ [Subtopic Research] 
    ├─ [Draft Titles]
    ├─ [Similar Content Matching]
    └─ [Subtopic Report]
    ↓
[Global Context Aggregation]
    ↓
[Introduction Generation]
    ↓
[TOC Generation]
    ↓
[Body Assembly] (subtopic reports)
    ↓
[Conclusion Generation]
    ↓
[Final Report Assembly] + [References]
```

### 2.4 Deep Research Pipeline

**File**: `/home/user/gpt-researcher/gpt_researcher/skills/deep_research.py`

```
DeepResearchSkill Pipeline:
├─ Configuration:
│   ├─ breadth: Number of initial search queries (default: 4)
│   ├─ depth: How many levels of follow-up research (default: 2)
│   └─ concurrency_limit: Parallel research limit (default: 2)
│
├─ [1] Generate Initial Research Plan
│   └─ LLM generates N initial questions from main query
│
├─ [2] Depth Loop (for each depth level):
│   ├─ [2a] Breadth Loop (parallel with concurrency limit):
│   │   ├─ [2a.i] Select Query (from planned questions or learnings)
│   │   ├─ [2a.ii] Execute Research
│   │   │   ├─ Get search results
│   │   │   └─ Retrieve + scrape content
│   │   ├─ [2a.iii] Process Results
│   │   │   ├─ Extract learnings via LLM
│   │   │   ├─ Generate follow-up questions
│   │   │   └─ Extract citations
│   │   └─ [2a.iv] Accumulate Context
│   │       ├─ Store learnings
│   │       ├─ Store follow-up questions (for next depth)
│   │       └─ Merge sources
│   │
│   └─ [2b] Prepare Next Depth Level
│       └─ Use follow-up questions as input for next iteration
│
├─ [3] Progress Tracking
│   ├─ current_depth: increments from 1 to total_depth
│   ├─ current_breadth: counts completed queries
│   └─ total_queries: N × depth
│
├─ [4] Context Trimming
│   └─ Keep context under MAX_CONTEXT_WORDS (25k words)
│       └─ Process in reverse to maintain recent items
│
└─ [5] Final Report Generation
    └─ Use accumulated context to generate final report
```

**Pseudocode for Deep Research:**
```python
async def deep_research(query, breadth=4, depth=2):
    context = []
    search_queries = await generate_research_plan(query, breadth)
    
    for current_depth in range(1, depth + 1):
        tasks = []
        for i, q in enumerate(search_queries, 1):
            # Control concurrency
            task = research_query(q, current_depth, i)
            tasks.append(task)
        
        results = await asyncio.gather(*tasks, 
                                      limit=concurrency_limit)
        
        # Process results
        for result in results:
            learnings = await extract_learnings(result)
            context.extend(learnings)
            follow_ups = await generate_followups(result)
            search_queries = follow_ups  # Input for next depth
    
    return context
```

---

## 3. CORE COMPONENTS AND THEIR WORKFLOWS

### 3.1 ResearchConductor - Research Orchestration

**File**: `/home/user/gpt-researcher/gpt_researcher/skills/researcher.py`

**Responsibilities:**
- Coordinate research based on source type
- Handle MCP strategy decisions
- Execute sub-query research
- Manage context compression and curation

**Main Methods:**

#### `conduct_research()` - Main Research Orchestration
```
Inputs: researcher.query, researcher.report_source, researcher.retrievers
Process:
1. Clear visited URLs from previous research
2. Determine research path based on source:
   a. source_urls provided → _get_context_by_urls()
   b. ReportSource.Web → _get_context_by_web_search()
   c. ReportSource.Local → Load local docs + search
   d. ReportSource.Hybrid → Load docs + web search + combine
   e. ReportSource.Azure → Load from Azure Blob + search
   f. ReportSource.LangChainDocuments → Load docs + search
   g. ReportSource.LangChainVectorStore → _get_context_by_vectorstore()
3. Optionally curate sources via SourceCurator
4. Return context

Output: context = [string_1, string_2, ...]
```

#### `_get_context_by_web_search(query, scraped_data, query_domains)` - Web Search Path
```
1. Check for MCP retrievers
2. Apply MCP Strategy:
   ├─ "disabled": Skip MCP entirely
   ├─ "fast": Run MCP once with original query
   └─ "deep": Run MCP for all sub-queries
3. Generate sub-queries
4. For each sub-query:
   ├─ _process_sub_query(sub_query, scraped_data, query_domains)
   │  ├─ Call get_search_results(sub_query, retriever)
   │  ├─ Scrape URLs with BrowserManager
   │  ├─ Compress context via ContextManager
   │  └─ Return compressed context
   └─ Accumulate results
5. Combine all context
6. Return combined context

Output: Full research context string
```

#### `_process_sub_query(sub_query, scraped_data, query_domains)`
```
1. get_search_results()
   → Calls appropriate retriever (web, MCP, etc.)
   → Returns List[{title, href, body}]

2. Scrape URLs
   → BrowserManager.browse_urls()
   → Returns List[{url, title, content, html_content}]

3. Compress Context
   → ContextManager.get_similar_content_by_query()
   → Uses embedding-based compression
   → Filters relevance

4. Return compressed context
```

#### `_get_mcp_strategy()` - MCP Behavior Configuration
```
Priority Resolution:
1. self.researcher.mcp_strategy (instance-level) - highest priority
2. self.researcher.cfg.mcp_strategy (config file)
3. Default "fast"

Strategies:
- "disabled": Skip MCP completely
- "fast": Run MCP once on original query (best performance)
- "deep": Run MCP on all sub-queries (thorough)
```

### 3.2 ReportGenerator - Report Writing

**File**: `/home/user/gpt-researcher/gpt_researcher/skills/writer.py`

**Responsibilities:**
- Generate reports from context
- Write introductions, conclusions
- Handle different report types
- Generate subtopic outlines

**Main Methods:**

#### `write_report(existing_headers, relevant_written_contents, ext_context, custom_prompt)`
```
Inputs:
  - context: Research context
  - agent_role_prompt: Role instructions for LLM
  - report_type: Type of report
  - tone: Tone for report
  - query: Research question

Process:
1. Prepare report params
2. Get prompt based on report_type:
   ├─ "subtopic_report" → generate_subtopic_report_prompt()
   ├─ custom_prompt provided → use custom_prompt
   └─ default → generate_report_prompt()
3. Call LLM with:
   ├─ system: agent_role_prompt
   ├─ user: report_prompt
   ├─ model: cfg.smart_llm_model
   ├─ temperature: 0.35
   ├─ stream: True (via websocket)
   └─ max_tokens: cfg.smart_token_limit
4. Stream response via websocket
5. Return report

Output: Markdown report with proper formatting
```

#### `write_report_introduction()`
```
Prompt: generate_report_introduction()
  ├─ Question: research query
  ├─ Research Summary: context
  └─ Language: cfg.language

LLM generates:
  - Overview of research topic
  - Scope and approach
  - Key questions addressed
```

#### `write_report_conclusion(report_body)`
```
Prompt: generate_report_conclusion()
  ├─ Query: research question
  ├─ Report Content: report body
  └─ Language: cfg.language

LLM generates:
  - Summary of findings
  - Key insights
  - Future research directions
```

#### `get_subtopics()`
```
Prompt: generate_subtopic_prompt()
  ├─ Main Query: research question
  └─ Context: initial research results

LLM extracts:
  - N subtopic areas
  - Each formatted as task

Output: SubtopicsModel with subtopic list
```

### 3.3 SourceCurator - Source Ranking and Curation

**File**: `/home/user/gpt-researcher/gpt_researcher/skills/curator.py`

**Responsibility**: Rank and filter sources by relevance and credibility

```
Process:
1. Input: List of source objects with title, body, url
2. Prompt LLM to evaluate sources:
   ├─ Relevance: Does it address the query?
   ├─ Credibility: Is the source reliable?
   ├─ Currency: Is information recent?
   ├─ Quantitative Value: Does it include statistics?
   └─ Objectivity: Is there useful perspective?
3. LLM returns ranked JSON list
4. Keep top N sources (preserves original content)
5. Return curated sources

Output: Filtered, ranked source list
```

### 3.4 ContextManager - Context Optimization

**File**: `/home/user/gpt-researcher/gpt_researcher/skills/context_manager.py`

**Responsibility**: Compress and retrieve relevant context

**Three Compression Types:**

#### ContextCompressor
```
For: Web scraped content
Process:
1. Split documents into chunks (1000 chars, 100 overlap)
2. Use embeddings-based relevance filter
3. Similarity threshold: 0.35 (configurable)
4. Return top K relevant chunks
```

#### WrittenContentCompressor
```
For: Previously written sections (in detailed reports)
Process:
1. Similar to ContextCompressor
2. Extracts section title + content
3. Filters by similarity to current query
4. Used for reusing content across subtopics
```

#### VectorstoreCompressor
```
For: Vector store queries
Process:
1. Perform similarity search in vector store
2. Apply optional filter
3. Return top K similar documents
```

### 3.5 BrowserManager - Web Scraping

**File**: `/home/user/gpt-researcher/gpt_researcher/skills/browser.py`

**Responsibility**: Scrape and extract content from URLs

**Scraping Methods:**
1. **BeautifulSoup** - Fast HTML parsing
2. **Browser/Playwright** - JavaScript rendering for dynamic sites
3. **FireCrawl** - Advanced extraction API
4. **Tavily Extract** - Content extraction service
5. **PyMuPDF** - PDF extraction
6. **ArXiv** - Academic paper extraction
7. **WebBaseLoader** - Generic loader

```
Process:
1. Receive URL list
2. For each URL:
   ├─ Try primary scraper (BeautifulSoup)
   ├─ On failure, try browser-based scraper
   ├─ Extract title, content, metadata
   └─ Return {url, title, content, html_content}
3. Accumulate results
4. Return scraped_content list
```

---

## 4. DATA FLOW AND CONTEXT MANAGEMENT

### 4.1 Research Context Structure

Throughout the research pipeline, context is accumulated as:
```python
context = [
    "Source 1 Title\n\nSource 1 content excerpt...",
    "Source 2 Title\n\nSource 2 content excerpt...",
    ...
]
```

Or as compressed JSON after curation:
```python
context = [
    {
        "title": "Source Title",
        "href": "https://example.com",
        "body": "Content text"
    },
    ...
]
```

### 4.2 Search Results Structure

```python
search_result = {
    "title": str,          # Page title
    "href": str,           # URL
    "body": str            # Brief excerpt or description
}
```

### 4.3 Scraped Content Structure

```python
scraped_content = {
    "url": str,            # URL
    "title": str,          # Page title
    "content": str,        # Full page content
    "html_content": str    # Raw HTML
}
```

### 4.4 Context Flow in Research Pipeline

```
Research Start
├─ Initialize context = []
│
├─ Research Phase:
│  ├─ get_search_results()
│  │  └─ context += search_results (3-5 results per query)
│  │
│  ├─ scrape_urls()
│  │  └─ context += scraped_content (full page content)
│  │
│  ├─ compress_context()
│  │  └─ Filter context to keep top-K relevant chunks
│  │
│  └─ curate_sources()
│     └─ Re-rank and filter context
│
├─ Storage:
│  ├─ researcher.context = final_context
│  ├─ researcher.visited_urls = {url_1, url_2, ...}
│  └─ researcher.research_sources = [{title, content, images}]
│
└─ Report Phase:
   └─ Use researcher.context in LLM prompts
```

### 4.5 Visited URLs Tracking

```python
researcher.visited_urls: Set[str]
  ├─ Populated during research
  ├─ Passed to subtopic researchers
  ├─ Used for reference generation
  └─ Deduplication across subtopics
```

---

## 5. PROMPTS AND LLM INTERACTIONS

### 5.1 Prompt Architecture

**File**: `/home/user/gpt-researcher/gpt_researcher/prompts.py`

Prompts are organized by method in `PromptFamily` class:

#### Agent Selection Prompt
```
generate_auto_agent_instructions()
  → Returns system prompt for agent selection
  
Input: task description
LLM Output:
{
  "server": "Agent Name",
  "agent_role_prompt": "Role description..."
}
```

#### Search Queries Prompt
```
generate_search_queries_prompt(question, parent_query, report_type, context)
  → Generates N search queries to research the question
  
Output Format: ["query1", "query2", "query3"]
```

#### Report Generation Prompts
```
generate_report_prompt(question, context, report_source, report_format, tone, language)
  ├─ Formats context for report writing
  ├─ Includes reference instructions
  ├─ Sets tone and language
  └─ Specifies markdown format

generate_subtopic_report_prompt(current_subtopic, main_topic, existing_headers, context)
  ├─ For detailed/subtopic reports
  ├─ Reuses existing headers
  ├─ Incorporates relevant written contents
  └─ Maintains consistency with previous sections

generate_resource_report_prompt(question, context, report_source, language)
  └─ For bibliography/resource recommendations

generate_custom_report_prompt(query_prompt, context, report_source, language)
  └─ For custom user prompts
```

#### Introduction & Conclusion Prompts
```
generate_report_introduction(question, research_summary, language)
  └─ Opens report with overview

generate_report_conclusion(query, report_content, language)
  └─ Closes report with summary
```

#### Draft Titles Prompt
```
generate_draft_titles_prompt(current_subtopic, main_query, context)
  → Generates outline of sections for subtopic
  
Output: Markdown-formatted section outline
```

#### Source Curation Prompt
```
curate_sources(query, sources, max_results)
  ├─ Evaluates source relevance
  ├─ Prioritizes credibility, quantitative data
  └─ Returns ranked JSON list
```

#### MCP Tool Prompts
```
generate_mcp_tool_selection_prompt(query, tools_info, max_tools)
  → LLM selects most relevant tools for research
  
generate_mcp_research_prompt(query, selected_tools)
  → Instructs LLM to use selected tools for research
```

### 5.2 LLM Call Patterns

#### Pattern 1: Simple Chat Completion
```python
response = await create_chat_completion(
    model=cfg.smart_llm_model,  # or strategic_llm_model for complex tasks
    messages=[
        {"role": "system", "content": agent_role_prompt},
        {"role": "user", "content": prompt_content}
    ],
    temperature=0.25,           # Lower for factual tasks
    llm_provider=cfg.smart_llm_provider,
    stream=True,               # Enable streaming
    websocket=websocket,       # For real-time updates
    max_tokens=cfg.smart_token_limit,
    llm_kwargs=cfg.llm_kwargs,
    cost_callback=researcher.add_costs,  # Track costs
    **kwargs
)
```

#### Pattern 2: JSON Response with Repair
```python
try:
    response = await create_chat_completion(...)
    data = json.loads(response)
except:
    # Repair malformed JSON
    data = json_repair.loads(response)
    if not data:
        data = extract_json_with_regex(response)
```

#### Pattern 3: Tool-Bound LLM (MCP)
```python
llm_provider = GenericLLMProvider.from_provider(
    cfg.strategic_llm_provider,
    model=cfg.strategic_llm_model
)
llm_with_tools = llm_provider.llm.bind_tools(selected_tools)
response = await llm_with_tools.ainvoke(messages)
# Response includes tool_calls: List[{name, args}]
```

---

## 6. MCP (MODEL CONTEXT PROTOCOL) INTEGRATION

### 6.1 MCP Architecture

**Files**:
- `/home/user/gpt-researcher/gpt_researcher/mcp/research.py` - Research execution
- `/home/user/gpt-researcher/gpt_researcher/mcp/tool_selector.py` - Tool selection
- `/home/user/gpt-researcher/gpt_researcher/mcp/client.py` - Client management
- `/home/user/gpt-researcher/gpt_researcher/retrievers/mcp/retriever.py` - MCP Retriever

### 6.2 MCP Research Pipeline

```
MCP Configuration (mcp_configs)
├─ List of MCP server configs:
│  └─ {
│      "name": "search",
│      "command": "python",
│      "args": ["my_mcp_server.py"],
│      "connection_type": "stdio",  # or "websocket"
│      "connection_url": "ws://...",
│      "tool_name": "search_tool"  # (optional) specific tool
│    }
│
└─ Stored in GPTResearcher.mcp_configs
```

### 6.3 MCP Retriever Two-Stage Process

**Stage 1: Get All Tools**
```
MCPClientManager.get_all_tools()
├─ Connect to all configured MCP servers
├─ Collect all available tools from each server
├─ Return List[Tool] with name, description, schema
└─ Cache result for efficiency
```

**Stage 2: Tool Selection**
```
MCPToolSelector.select_relevant_tools(query, all_tools, max_tools=3)
├─ Option A: LLM-based Selection
│  ├─ Generate MCPToolSelectionPrompt
│  ├─ LLM analyzes tools vs. query
│  └─ LLM returns JSON with selected tool indices
│
└─ Option B: Fallback Pattern Matching
   ├─ Score tools by keyword match
   ├─ Patterns: 'search', 'get', 'read', 'fetch', etc.
   └─ Return top-scoring tools
```

**Stage 3: Research Execution**
```
MCPResearchSkill.conduct_research_with_tools(query, selected_tools)
├─ Create LLM with bound tools
├─ Generate MCPResearchPrompt
├─ LLM invokes tools intelligently
│  ├─ Analyzes query
│  ├─ Calls most relevant tools
│  ├─ Processes results
│  └─ May call multiple tools
├─ Execute tool calls:
│  └─ For each tool_call: {name, args}
│     ├─ Find matching tool
│     ├─ Call tool with args
│     └─ Get tool_result
└─ Process tool results into search format
   └─ Convert to [{title, href, body}]
```

### 6.4 MCP Strategy Configuration

```python
# Three strategies for MCP execution

"fast" (DEFAULT)
├─ Run MCP once with original query only
├─ Fast execution, good performance
└─ Best for: Speed-critical research

"deep"
├─ Run MCP for every sub-query generated
├─ Thorough but expensive
└─ Best for: Comprehensive research

"disabled"
├─ Skip MCP entirely, use web retrievers only
├─ Fallback option
└─ Best for: Testing, API issues
```

### 6.5 MCP Results Processing

```python
MCPResearchSkill._process_tool_result(tool_name, result)
├─ Handle multiple result formats:
│  ├─ 1. MCP result with structured_content:
│  │    ├─ Parse structured_content
│  │    ├─ Extract results array
│  │    └─ Map to {title, href, body}
│  │
│  ├─ 2. MCP result with content field:
│  │    ├─ Parse text content
│  │    └─ Create single result entry
│  │
│  └─ 3. Raw tool output:
│       └─ Convert to standard format
│
└─ Return List[{title, href, body}]
```

### 6.6 MCP Integration Points

```
GPTResearcher.__init__()
├─ Receives mcp_configs parameter
├─ Calls _process_mcp_configs()
└─ Auto-adds "mcp" to retrievers if not explicitly disabled

ResearchConductor._get_context_by_web_search()
├─ Checks for MCP retrievers
├─ Gets mcp_strategy
├─ Executes based on strategy:
│  ├─ "fast": Run once on original query
│  ├─ "deep": Run for all sub-queries
│  └─ "disabled": Skip entirely
└─ Merges MCP results with other retriever results

MCPRetriever.search()
├─ Stage 1: Get all tools
├─ Stage 2: Select relevant tools
├─ Stage 3: Execute research
└─ Return results in standard format
```

---

## 7. SUBTOPIC RESEARCH AND DETAILED REPORTS

### 7.1 Subtopic Generation

**In DetailedReport or Deep Research Context**

```
Subtopic Generation Process:
├─ Input: Initial research context + main query
├─ Prompt: generate_subtopic_prompt()
├─ LLM Response: List of subtopic areas
│  └─ Each subtopic is a refining question on the main topic
└─ Output: SubtopicsModel
```

**Example**:
```
Main Query: "AI in Healthcare"
Generated Subtopics:
1. "AI Diagnostic Tools and Accuracy"
2. "Ethical Implications of AI in Patient Care"
3. "Cost-Benefit Analysis of AI Implementation"
4. "Current Regulatory Framework"
5. "Future Trends and Challenges"
```

### 7.2 Subtopic Report Generation

**For Each Subtopic in DetailedReport:**

```
_get_subtopic_report(subtopic):
├─ [1] Initialize new GPTResearcher
│      └─ parent_query = main query
│          query = subtopic task
│          report_type = "subtopic_report"
│          Inherit: agent, role, mcp_configs, visited_urls
│
├─ [2] Conduct research
│      └─ Use global context + new subtopic-specific search
│
├─ [3] Generate draft section titles
│      └─ LLM creates outline for this subtopic
│
├─ [4] Get similar written contents
│      └─ ContextManager finds previously written content
│         that matches draft titles
│
├─ [5] Write subtopic report
│      └─ LLM generates report with:
│          ├─ Main topic context
│          ├─ Draft titles structure
│          ├─ Relevant previous sections (for consistency)
│          └─ New research context
│
├─ [6] Parse and extract structure
│      └─ Extract headers + sections for next subtopic
│
└─ [7] Accumulate global state
       ├─ Update global_context
       ├─ Update global_written_sections
       ├─ Update global_urls (visited)
       └─ Update existing_headers
```

### 7.3 Draft Section Titles Generation

```
generate_draft_section_titles(current_subtopic, main_query, context)
├─ Input: Current subtopic, main context
├─ Prompt: What sections should this subtopic cover?
├─ LLM Response: Markdown outline
│  ├─ ## Main Section
│  │  ├─ ### Subsection 1
│  │  └─ ### Subsection 2
│  └─ ## Another Section
└─ Parse: Extract header text at each level
```

### 7.4 Similar Content Retrieval

```
get_similar_written_contents_by_draft_section_titles()
├─ Input: subtopic + draft_titles + all_written_sections
├─ For each draft title:
│  ├─ Search all_written_sections for similar content
│  └─ Use embedding-based similarity (WrittenContentCompressor)
├─ Combine results from all titles
└─ Return top-K matches

Used for:
├─ Maintaining consistency across subtopics
├─ Avoiding redundant content
└─ Building on previous analysis
```

---

## 8. RETRIEVER TYPES AND SELECTION

### 8.1 Available Retrievers

```python
Retriever Types:
├─ Web Search:
│  ├─ Bing (bing.py)
│  ├─ Google (google.py)
│  ├─ DuckDuckGo (duckduckgo.py)
│  ├─ Tavily (tavily_search.py)
│  ├─ SerpAPI (serpapi.py)
│  ├─ Serper (serper.py)
│  ├─ SearchAPI (searchapi.py)
│  └─ Exa (exa.py)
│
├─ Academic:
│  ├─ ArXiv (arxiv.py)
│  ├─ Semantic Scholar (semantic_scholar.py)
│  └─ PubMed Central (pubmed_central.py)
│
├─ Meta Search:
│  └─ SearX (searx.py)
│
└─ MCP:
   └─ MCPRetriever (mcp/retriever.py)
```

### 8.2 Retriever Selection

```python
get_retrievers(headers, cfg)
├─ Check cfg.retrievers configuration
├─ Determine which retriever classes to instantiate
└─ Return List[RetrieverClass]

Used in:
├─ ResearchConductor.conduct_research()
│  └─ Uses retrievers[0] for initial search
└─ get_search_results()
   └─ Calls retriever().search()
```

### 8.3 Search Results Flow

```
get_search_results(query, retriever, query_domains, researcher)
├─ Instantiate retriever:
│  ├─ If MCPRetriever:
│  │  └─ Pass researcher instance (contains cfg, mcp_configs)
│  └─ Else:
│     └─ Standard retriever initialization
├─ Call retriever.search()
└─ Return List[{title, href, body}]
```

---

## 9. CONFIGURATION AND ENVIRONMENT VARIABLES

### 9.1 Key Configuration Files

**File**: `/home/user/gpt-researcher/gpt_researcher/config/config.py`

```python
Config Properties:
├─ LLM Settings:
│  ├─ smart_llm_provider: Primary LLM provider
│  ├─ smart_llm_model: Primary model name
│  ├─ strategic_llm_provider: For complex reasoning tasks
│  ├─ strategic_llm_model: For planning, agent selection
│  ├─ smart_token_limit: Max tokens for smart LLM
│  ├─ strategic_token_limit: Max tokens for strategic LLM
│  └─ temperature: Randomness (0.0-1.0)
│
├─ Retrieval Settings:
│  ├─ retrievers: Comma-separated list (e.g., "bing,google,mcp")
│  ├─ max_iterations: Number of sub-queries to generate
│  ├─ doc_path: Path to local documents
│  └─ curate_sources: Whether to rank/filter sources
│
├─ Report Settings:
│  ├─ report_format: "apa", "mla", "chicago", etc.
│  ├─ total_words: Target word count for report
│  ├─ language: Report language
│  └─ agent_role: Override default agent role
│
├─ Deep Research:
│  ├─ deep_research_breadth: Initial query count
│  ├─ deep_research_depth: Follow-up levels
│  └─ deep_research_concurrency: Parallel limit
│
├─ MCP Settings:
│  └─ mcp_strategy: "fast", "deep", or "disabled"
│
└─ Vector Store:
   ├─ embedding_provider: e.g., "openai"
   ├─ embedding_model: e.g., "text-embedding-3-small"
   └─ embedding_kwargs: Additional parameters
```

### 9.2 Environment Variables

```
LLM Configuration:
OPENAI_API_KEY              # For OpenAI models
TAVILY_API_KEY              # For Tavily search
BING_SEARCH_URL            # For Bing search
GOOGLE_API_KEY             # For Google search
GOOGLE_SEARCH_ENGINE_ID    # Google CSE ID

Report Configuration:
REPORT_TYPE                 # research_report, detailed_report, deep
REPORT_SOURCE              # web, local, hybrid, azure, langchain_vectorstore
REPORT_FORMAT              # apa, mla, chicago, etc.

Retriever Selection:
RETRIEVER                  # Comma-separated: "bing,google,mcp"

MCP Configuration:
MCP_STRATEGY               # fast, deep, disabled
MCP_SERVERS               # (passed via mcp_configs parameter)

Vector Store:
OPENAI_EMBEDDING_MODEL    # Embedding model name
```

---

## 10. COSTS AND RESOURCE TRACKING

### 10.1 Cost Calculation

```python
researcher.add_costs(cost: float)
├─ Accumulates LLM API costs
└─ Tracked throughout research

Total Cost Access:
└─ researcher.get_costs() → float
```

### 10.2 Cost Tracking Points

```
During Research:
├─ Agent selection LLM call
├─ Sub-query generation
├─ Each URL scraping + compression
├─ Source curation
├─ (MCP tool selection and execution)
└─ Deep research queries

During Report:
├─ Report generation
├─ Introduction generation
├─ Draft titles generation
├─ Conclusion generation
└─ (Subtopic reports - for each subtopic)

Callbacks:
└─ Each LLM call includes cost_callback=researcher.add_costs
```

### 10.3 Context Size Tracking

```python
context = researcher.get_research_context()
visited_urls = researcher.get_source_urls()
research_sources = researcher.get_research_sources()
```

---

## 11. ENTRY POINTS AND ORCHESTRATION

### 11.1 Python Direct Usage

**File**: `/home/user/gpt-researcher/main.py`

```python
import asyncio
from gpt_researcher import GPTResearcher

async def main():
    researcher = GPTResearcher(
        query="AI in Healthcare",
        report_type="detailed_report",  # or "deep", "research_report"
        report_source="web",
        tone=Tone.Objective,
        mcp_configs=[{...}],  # Optional
        mcp_strategy="fast"     # Optional
    )
    
    # Research phase
    context = await researcher.conduct_research()
    
    # Report phase
    report = await researcher.write_report()
    
    # Post-processing
    report_with_refs = researcher.add_references(report, researcher.visited_urls)
    
    return report_with_refs

asyncio.run(main())
```

### 11.2 Backend Server Endpoints

**File**: `/home/user/gpt-researcher/backend/server/app.py`

```
POST /api/research
├─ ResearchRequest payload:
│  ├─ task: Research query
│  ├─ report_type: Type of report
│  ├─ report_source: Data source
│  ├─ tone: Report tone
│  ├─ headers: Additional config
│  └─ mcp_configs: MCP settings
│
└─ Calls handle_start_command()
   ├─ Instantiates appropriate Report class
   ├─ Streams progress via WebSocket
   └─ Generates output files
```

### 11.3 Report Type Orchestration

```
From Backend:
├─ report_type = "research_report"
│  └─ → BasicReport.run()
│
├─ report_type = "detailed_report"
│  └─ → DetailedReport.run()
│
├─ report_type = "deep"
│  └─ → GPTResearcher with DeepResearchSkill
│
├─ report_type = "resource_report"
│  └─ → BasicReport with resource prompt
│
└─ report_type = "outline_report"
   └─ → BasicReport with outline prompt
```

### 11.4 CLI Interface

**File**: `/home/user/gpt-researcher/cli.py`

```bash
gpt-researcher "AI in Healthcare"
  ├─ --report-type detailed_report
  ├─ --report-source web
  ├─ --tone objective
  ├─ --query-domains example.com,research.org
  └─ --mcp-strategy fast
```

---

## 12. EXECUTION FLOW DIAGRAMS

### 12.1 Complete Research-to-Report Flow

```
START
  ↓
[Configuration Loading]
  ├─ Load env variables
  ├─ Initialize Config object
  └─ Set up API credentials
  ↓
[GPTResearcher Initialization]
  ├─ Initialize skills
  ├─ Load LLM providers
  ├─ Setup retrievers
  └─ Configure MCP (if enabled)
  ↓
[Research Execution]
  ├─ Choose Agent/Role (LLM)
  ├─ Call ResearchConductor.conduct_research()
  │  ├─ Plan research (generate sub-queries)
  │  ├─ Execute retrievers
  │  ├─ Scrape URLs
  │  ├─ Compress context (embeddings)
  │  └─ Optionally curate sources
  └─ Store in researcher.context
  ↓
[Report Generation]
  ├─ Call ReportGenerator.write_report()
  │  ├─ Prepare report prompt (based on type)
  │  ├─ Call LLM with context
  │  └─ Stream response via WebSocket
  └─ Store report markdown
  ↓
[Post-Processing]
  ├─ Write introduction (optional)
  ├─ Write conclusion (optional)
  ├─ Generate TOC (for detailed reports)
  ├─ Add references
  └─ Format output (PDF/DOCX/MD)
  ↓
[Output and Cleanup]
  ├─ Save files to disk
  ├─ Return report content
  └─ Log costs and metadata
  ↓
END
```

### 12.2 Detailed Report Flow with Subtopics

```
START (DetailedReport)
  ↓
[Initial Research]
  └─ Global context collected
  ↓
[Subtopic Generation]
  └─ LLM generates subtopic list
  ↓
[For Each Subtopic (Parallel or Sequential)]
  ├─ New GPTResearcher initialized
  ├─ Subtopic-specific research
  ├─ Draft titles generated
  ├─ Similar content matched
  ├─ Subtopic report written
  ├─ Structure extracted
  └─ Global state updated
  ↓
[Report Assembly]
  ├─ Introduction generated
  ├─ TOC generated
  ├─ All subtopic reports assembled
  ├─ Conclusion generated
  └─ References added
  ↓
END
```

### 12.3 Deep Research Flow

```
START (DeepResearchSkill)
  ↓
[Initial Planning]
  └─ Generate breadth search queries
  ↓
[Depth Loop (1 to depth)]
  ├─ [Breadth Loop with Concurrency Limit]
  │  ├─ For each query:
  │  │  ├─ Research query
  │  │  ├─ Extract learnings (LLM)
  │  │  ├─ Generate follow-ups (LLM)
  │  │  └─ Accumulate context
  │  └─ Trim context to word limit
  │
  └─ Use follow-ups for next depth level
  ↓
[Report Generation]
  └─ Accumulated context → Final report
  ↓
END
```

---

## 13. INTEGRATION POINTS WITH EXTERNAL SYSTEMS

### 13.1 MCP Server Integration

```
User provides mcp_configs:
  └─ [{name, command, args, connection_type, ...}]

MCPClientManager:
  ├─ Launches MCP servers
  ├─ Maintains connections
  └─ Provides tool interfaces

MCPToolSelector:
  ├─ Analyzes tools
  └─ Selects relevant ones

MCPResearchSkill:
  ├─ Binds tools to LLM
  ├─ Executes research
  └─ Processes results
```

### 13.2 Vector Store Integration

```
User provides:
  └─ vector_store object or langchain_vectorstore report_source

VectorStoreWrapper:
  ├─ Wraps provided vector store
  └─ Provides async search interface

VectorstoreCompressor:
  ├─ Performs similarity search
  └─ Filters by relevance

Used in:
  ├─ Local document indexing
  └─ Hybrid search
```

### 13.3 Document Loaders

```
Supported formats:
├─ Local files (DocumentLoader)
├─ Online documents (OnlineDocumentLoader)
├─ LangChain documents (LangChainDocumentLoader)
├─ Azure Blob Storage (AzureDocumentLoader)
└─ PDFs, HTML, etc.

All return: List[LangChain Document objects]
```

---

## 14. ERROR HANDLING AND FALLBACKS

### 14.1 JSON Parsing Fallbacks

```python
try:
    data = json.loads(response)
except:
    # Attempt 1: json_repair
    try:
        data = json_repair.loads(response)
    except:
        # Attempt 2: Regex extraction
        json_str = extract_json_with_regex(response)
        if json_str:
            data = json.loads(json_str)
        else:
            # Attempt 3: Use default
            data = DEFAULT_VALUE
```

### 14.2 LLM Provider Fallbacks

```python
try:
    # Use strategic LLM (more capable, more expensive)
    response = await create_chat_completion(
        model=cfg.strategic_llm_model,
        ...
    )
except:
    logger.warning("Strategic LLM failed, falling back to smart LLM")
    # Fall back to smart LLM
    response = await create_chat_completion(
        model=cfg.smart_llm_model,
        ...
    )
```

### 14.3 Scraping Fallbacks

```python
try:
    # Try BeautifulSoup (fast)
    content = beautiful_soup_scraper.scrape(url)
except:
    logger.info("BeautifulSoup failed, trying browser-based scraper")
    try:
        # Try Playwright (slower, handles JS)
        content = browser_scraper.scrape(url)
    except:
        logger.warning(f"All scrapers failed for {url}")
        content = None
```

### 14.4 Retriever Fallbacks

```python
if not mcp_configs or mcp_strategy == "disabled":
    # MCP disabled, use web retrievers
    use_web_retrievers()
elif no_relevant_tools_selected:
    # Tool selection failed, continue with web search
    use_web_retrievers()
```

---

## 15. LOGGING AND DEBUGGING

### 15.1 Logging Setup

**File**: `/home/user/gpt-researcher/gpt_researcher/utils/logging_config.py`

```python
Configured Loggers:
├─ "research" - Main research logger
├─ "gpt_researcher" - Module logger
└─ Custom handlers for JSON output
```

### 15.2 Log Events

```python
await researcher._log_event("research", step="start", details={...})
await researcher._log_event("action", action="agent_selected", details={...})
await researcher._log_event("research", step="cost_update", details={...})
```

### 15.3 WebSocket Streaming

```python
await stream_output(
    output_type="logs",          # "logs", "images", "sources", etc.
    message_type="planning_research",
    message="Message content",
    websocket=websocket,
    encodeToJson=False,
    data=optional_data
)
```

---

## 16. PERFORMANCE CONSIDERATIONS

### 16.1 Concurrency and Parallelization

```
Parallel Operations:
├─ Sub-query research (asyncio.gather)
├─ Deep research breadth (with concurrency limit)
├─ Subtopic research (depends on queue)
└─ Multiple retriever calls

Sequential Operations:
├─ Research phase → Report generation
├─ Depth levels (each depends on previous)
└─ Subtopic assembly (order matters for TOC)
```

### 16.2 Context Size Optimization

```
Strategies:
├─ Compression: Embeddings-based filtering
├─ Curation: LLM-based source ranking
├─ Trimming: Word count limits (25k words)
└─ Chunking: Splitting large documents
```

### 16.3 API Rate Limiting

```
Handled by:
├─ Provider-specific rate limit handling
├─ Retry logic with exponential backoff
├─ Token count estimation
└─ Cost tracking for budget management
```

---

## 17. CONFIGURATION EXAMPLES

### 17.1 Basic Research Report

```python
researcher = GPTResearcher(
    query="What is machine learning?",
    report_type="research_report",
    report_source="web",
    tone=Tone.Informative
)

await researcher.conduct_research()
report = await researcher.write_report()
```

### 17.2 Detailed Multi-Subtopic Report

```python
researcher = GPTResearcher(
    query="AI in Healthcare",
    report_type="detailed_report",
    report_source="web",
    tone=Tone.Formal,
    max_subtopics=5,
    mcp_strategy="disabled"  # Use web search only
)

await researcher.conduct_research()
report = await researcher.write_report()
```

### 17.3 Deep Research with Breadth and Depth

```python
from gpt_researcher.config import Config

cfg = Config()
cfg.deep_research_breadth = 4  # 4 initial queries
cfg.deep_research_depth = 2    # 2 levels of follow-ups
cfg.deep_research_concurrency = 2  # 2 parallel tasks

researcher = GPTResearcher(
    query="Climate change mitigation strategies",
    report_type="deep",
    report_source="web",
    config_path="custom_config.ini"
)

await researcher.conduct_research()
report = await researcher.write_report()
```

### 17.4 Research with MCP Tools

```python
researcher = GPTResearcher(
    query="Latest AI breakthroughs",
    report_type="research_report",
    mcp_configs=[{
        "name": "search",
        "command": "python",
        "args": ["my_mcp_server.py"],
        "connection_type": "stdio"
    }],
    mcp_strategy="fast"  # Run MCP once
)

await researcher.conduct_research()
report = await researcher.write_report()
```

### 17.5 Hybrid Research (Local + Web)

```python
researcher = GPTResearcher(
    query="Our company's AI strategy",
    report_type="research_report",
    report_source="hybrid",
    document_urls=["https://example.com/doc1.pdf", "..."],
    source_urls=["https://example.com"],
    complement_source_urls=True  # Add web search to documents
)

await researcher.conduct_research()
report = await researcher.write_report()
```

### 17.6 Custom Report Prompt

```python
custom_prompt = """
Analyze the impact of the given sources on sustainability goals.
Focus on:
1. Environmental impact
2. Social implications
3. Economic viability
"""

researcher = GPTResearcher(
    query="Electric vehicle adoption",
    report_type="research_report"
)

await researcher.conduct_research()
report = await researcher.write_report(custom_prompt=custom_prompt)
```

---

## 18. EXTENSIBILITY AND CUSTOMIZATION

### 18.1 Custom Prompts

**Extend PromptFamily:**
```python
class CustomPromptFamily(PromptFamily):
    @staticmethod
    def generate_report_prompt(question, context, ...):
        # Custom implementation
        return custom_prompt_string
```

### 18.2 Custom Retrievers

**Implement Retriever Interface:**
```python
class CustomRetriever:
    def __init__(self, query, query_domains=None, **kwargs):
        self.query = query
        self.query_domains = query_domains
    
    async def search(self):
        # Return List[{title, href, body}]
        pass
```

### 18.3 Custom Skills

```python
class CustomSkill:
    def __init__(self, researcher):
        self.researcher = researcher
    
    async def custom_action(self):
        # Use researcher.cfg, researcher.context, etc.
        pass

# Register in GPTResearcher.__init__
self.custom_skill = CustomSkill(self)
```

---

## 19. SUMMARY TABLE: WORKFLOWS BY REPORT TYPE

| Aspect | Basic | Detailed | Deep |
|--------|-------|----------|------|
| **File** | `BasicReport` | `DetailedReport` | `DeepResearchSkill` |
| **Initial Research** | 1× | 1× | 1× |
| **Sub-queries** | 3-5 | 3-5 per subtopic | breadth × depth |
| **Subtopics** | None | Auto-generated | N/A |
| **Subtopic Researchers** | 0 | N subtopics | N/A |
| **Report Sections** | Single | Introduction + Subtopics + Conclusion | Single (elaborate) |
| **Time Complexity** | O(n) | O(n × m) | O(n × d) |
| **Cost** | Low | Medium | High |
| **Best For** | Quick summaries | Comprehensive analysis | In-depth research |

---

## 20. QUICK REFERENCE: KEY FILES AND METHODS

```
ORCHESTRATION:
  agent.py → GPTResearcher (main class)
  
RESEARCH PHASE:
  skills/researcher.py → ResearchConductor.conduct_research()
  actions/query_processing.py → generate_sub_queries()
  actions/retriever.py → get_search_results()
  
SCRAPING:
  skills/browser.py → BrowserManager.browse_urls()
  
CONTEXT MANAGEMENT:
  skills/context_manager.py → ContextManager
  context/compression.py → ContextCompressor
  
SOURCE CURATION:
  skills/curator.py → SourceCurator.curate_sources()
  
REPORT GENERATION:
  skills/writer.py → ReportGenerator.write_report()
  actions/report_generation.py → generate_report()
  
SUBTOPIC HANDLING:
  backend/report_type/detailed_report/detailed_report.py → DetailedReport
  
DEEP RESEARCH:
  skills/deep_research.py → DeepResearchSkill.deep_research()
  
MCP INTEGRATION:
  mcp/retriever.py → MCPRetriever
  mcp/tool_selector.py → MCPToolSelector
  mcp/research.py → MCPResearchSkill
  
PROMPTS:
  prompts.py → PromptFamily (all prompt methods)
  
BACKEND:
  backend/server/app.py → FastAPI app + endpoints
  backend/server/server_utils.py → handle_start_command()
```

---

This documentation provides a comprehensive overview of the GPT Researcher codebase's agent workflows and pipelines. Each pipeline is designed for different research needs, from quick summaries (Basic) to comprehensive analysis (Detailed) to thorough exploration (Deep), with flexible configuration for different data sources and strategies.

