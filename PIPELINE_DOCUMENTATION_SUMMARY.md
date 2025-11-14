# GPT Researcher Pipelines Documentation - Summary

## Document Location
**Main Documentation**: `/home/user/gpt-researcher/PIPELINE_DOCUMENTATION.md`

A comprehensive 1,784-line document covering all agent workflows and pipelines in the GPT Researcher codebase.

---

## Quick Navigation Guide

### Section 1: ARCHITECTURE OVERVIEW
- **Entry Points**: GPTResearcher main class, Backend Server
- **Key Components**: Skills, Orchestration, Configuration
- **File**: `gpt_researcher/agent.py`, `backend/server/app.py`

### Section 2: RESEARCH PIPELINES AND REPORT TYPES (Most Important)

#### 2.1 Report Types Comparison Table
| Type | File | Complexity | Best For |
|------|------|-----------|----------|
| **Basic** | `backend/report_type/basic_report/basic_report.py` | Simple | Quick summaries |
| **Detailed** | `backend/report_type/detailed_report/detailed_report.py` | Complex | Comprehensive analysis |
| **Deep** | `gpt_researcher/skills/deep_research.py` | Very Complex | In-depth research |
| **Subtopic** | (inline in DetailedReport) | Medium | Single subtopic |
| **Resource** | (prompt-based) | Simple | Bibliography |

#### 2.2 Pipeline Flow Diagrams (Full Details in Doc)

**Basic Report Pipeline:**
```
Research Query → Agent Selection → Sub-queries → 
Retrieve+Scrape → Compress Context → 
Report Generation → Output Report
```

**Detailed Report Pipeline:**
```
Main Query → Initial Research → Subtopic Generation →
For Each Subtopic: [Research → Outline → Write Section] →
Assembly: [Intro + TOC + Body + Conclusion]
```

**Deep Research Pipeline:**
```
Initial Planning → Depth Loop[Breadth Loop[Research → Extract Learnings]] →
Context Trimming → Final Report
```

---

### Section 3: CORE COMPONENTS AND WORKFLOWS

#### 3.1 ResearchConductor
**File**: `gpt_researcher/skills/researcher.py`

**Main Methods:**
- `conduct_research()` - Orchestrates research based on source type
- `_get_context_by_web_search()` - Web research with MCP strategy handling
- `_process_sub_query()` - Individual query research with compression
- `_get_mcp_strategy()` - MCP behavior configuration

**Key Responsibilities:**
- Source type routing (Web, Local, Hybrid, Azure, VectorStore)
- Sub-query generation and execution
- MCP strategy enforcement (fast/deep/disabled)
- Context compression and curation coordination

#### 3.2 ReportGenerator
**File**: `gpt_researcher/skills/writer.py`

**Main Methods:**
- `write_report()` - Main report generation with LLM
- `write_report_introduction()` - Opening section
- `write_report_conclusion()` - Closing section
- `get_subtopics()` - Generate subtopic list
- `get_draft_section_titles()` - Generate subtopic outlines

#### 3.3 SourceCurator
**File**: `gpt_researcher/skills/curator.py`

- Ranks sources by relevance, credibility, currency, quantitative value
- Filters and re-ranks sources via LLM
- Preserves original content while improving organization

#### 3.4 ContextManager
**File**: `gpt_researcher/skills/context_manager.py`

**Compression Types:**
1. **ContextCompressor** - Web scraped content (embeddings-based)
2. **WrittenContentCompressor** - Previously written sections
3. **VectorstoreCompressor** - Vector store queries

#### 3.5 BrowserManager
**File**: `gpt_researcher/skills/browser.py`

**Scraping Methods:**
- BeautifulSoup (HTML parsing)
- Browser/Playwright (JavaScript rendering)
- FireCrawl (Advanced extraction)
- Tavily Extract (Content extraction)
- PyMuPDF (PDF)
- ArXiv (Academic papers)
- WebBaseLoader (Generic)

---

### Section 4: DATA FLOW AND CONTEXT MANAGEMENT

**Context Structure:**
- Raw: `["Title\n\nContent...", "Title2\n\nContent2...", ...]`
- Curated: `[{"title": "...", "href": "...", "body": "..."}, ...]`

**Search Results Format:**
```python
{"title": str, "href": str, "body": str}
```

**Scraped Content Format:**
```python
{"url": str, "title": str, "content": str, "html_content": str}
```

---

### Section 5: PROMPTS AND LLM INTERACTIONS

**File**: `gpt_researcher/prompts.py`

**Prompt Methods:**
- `generate_auto_agent_instructions()` - Agent selection
- `generate_search_queries_prompt()` - Sub-query generation
- `generate_report_prompt()` - Main report writing
- `generate_subtopic_report_prompt()` - Subtopic reports
- `generate_report_introduction()` - Opening section
- `generate_report_conclusion()` - Closing section
- `generate_draft_titles_prompt()` - Section outlines
- `curate_sources()` - Source ranking
- `generate_mcp_tool_selection_prompt()` - MCP tool selection
- `generate_mcp_research_prompt()` - MCP research execution

**LLM Call Patterns:**
1. Simple Chat Completion (most common)
2. JSON Response with Repair (fallback handling)
3. Tool-Bound LLM (MCP research)

---

### Section 6: MCP (MODEL CONTEXT PROTOCOL) INTEGRATION

**Files:**
- `gpt_researcher/mcp/research.py` - Research execution
- `gpt_researcher/mcp/tool_selector.py` - Tool selection
- `gpt_researcher/mcp/client.py` - Client management
- `gpt_researcher/retrievers/mcp/retriever.py` - MCP Retriever

**MCP Three-Stage Process:**

1. **Stage 1: Get All Tools**
   - Connect to MCP servers
   - Collect available tools

2. **Stage 2: Tool Selection**
   - LLM selects 2-3 most relevant tools
   - Fallback pattern matching if LLM fails

3. **Stage 3: Research Execution**
   - LLM bound with tools
   - Intelligent tool invocation
   - Results processing to standard format

**MCP Strategies:**
- `"fast"` (default): Run MCP once on original query → Performance optimized
- `"deep"`: Run MCP on all sub-queries → Thorough but expensive
- `"disabled"`: Skip MCP entirely → Fallback option

---

### Section 7: SUBTOPIC RESEARCH AND DETAILED REPORTS

**Subtopic Generation:**
- LLM analyzes initial research context
- Generates N subtopic areas as refinement questions

**Subtopic Report Generation:**
```
For Each Subtopic:
├─ New Researcher with parent_query
├─ Conduct research (reuse global context)
├─ Generate draft section titles
├─ Find similar previously written content
├─ Write subtopic report
├─ Extract headers and sections
└─ Accumulate global state
```

**Draft Section Titles:**
- LLM creates markdown outline for subtopic
- Used to structure written content

**Similar Content Retrieval:**
- Uses WrittenContentCompressor
- Matches draft titles to previously written sections
- Maintains consistency across subtopics

---

### Section 8: RETRIEVER TYPES AND SELECTION

**Available Retrievers:**

Web Search:
- Bing, Google, DuckDuckGo, Tavily, SerpAPI, Serper, SearchAPI, Exa

Academic:
- ArXiv, Semantic Scholar, PubMed Central

Meta Search:
- SearX

MCP:
- MCPRetriever (intelligent tool-based search)

**Retriever Selection:**
- Configured via `cfg.retrievers`
- Can use multiple retrievers simultaneously
- Returns `List[{title, href, body}]`

---

### Section 9: CONFIGURATION AND ENVIRONMENT VARIABLES

**Key Config Properties:**
```python
# LLM Settings
smart_llm_provider/model      # Primary LLM
strategic_llm_provider/model  # Complex reasoning
smart/strategic_token_limit   # Token limits

# Retrieval Settings
retrievers                    # Comma-separated list
max_iterations               # Sub-queries to generate
doc_path                     # Local documents
curate_sources              # Enable curation

# Report Settings
report_format               # APA, MLA, Chicago, etc.
total_words                # Target word count
language                   # Report language

# Deep Research
deep_research_breadth      # Initial query count
deep_research_depth        # Follow-up levels
deep_research_concurrency  # Parallel limit

# MCP Settings
mcp_strategy              # fast, deep, disabled
```

---

### Section 10: COSTS AND RESOURCE TRACKING

**Cost Tracking:**
- `researcher.add_costs(cost)` - Accumulate costs
- `researcher.get_costs()` - Total cost
- Tracked at: Agent selection, sub-query generation, scraping, compression, curation, report writing

**Context Size Tracking:**
- `researcher.get_research_context()` - Research context
- `researcher.get_source_urls()` - Visited URLs
- `researcher.get_research_sources()` - Source metadata

---

### Section 11: ENTRY POINTS AND ORCHESTRATION

**Python Direct Usage:**
```python
researcher = GPTResearcher(
    query="...",
    report_type="detailed_report",  # or deep, research_report
    report_source="web",
    mcp_configs=[...],  # Optional
    mcp_strategy="fast"  # Optional
)

context = await researcher.conduct_research()
report = await researcher.write_report()
```

**Backend Endpoints:**
```
POST /api/research
├─ ResearchRequest (task, report_type, tone, etc.)
├─ Calls handle_start_command()
├─ Streams progress via WebSocket
└─ Generates output files
```

**CLI Interface:**
```bash
gpt-researcher "AI in Healthcare" \
  --report-type detailed_report \
  --report-source web \
  --tone objective \
  --mcp-strategy fast
```

---

### Section 12: COMPLETE FLOW DIAGRAM

```
START
  ↓
[Config Loading]
  ↓
[GPTResearcher Initialization]
  ├─ Initialize skills
  ├─ Load LLM providers
  ├─ Setup retrievers
  └─ Configure MCP
  ↓
[Research Execution]
  ├─ Choose Agent/Role
  ├─ Plan research (sub-queries)
  ├─ Execute retrievers
  ├─ Scrape URLs
  ├─ Compress context
  └─ Curate sources
  ↓
[Report Generation]
  ├─ Call LLM with context
  └─ Stream response
  ↓
[Post-Processing]
  ├─ Write introduction
  ├─ Write conclusion
  ├─ Add references
  └─ Format output
  ↓
[Output & Cleanup]
  ├─ Save files
  ├─ Log costs
  └─ Return report
  ↓
END
```

---

### Section 13: ERROR HANDLING AND FALLBACKS

**JSON Parsing Fallbacks:**
```
json.loads() → json_repair.loads() → regex extraction → default
```

**LLM Provider Fallbacks:**
```
strategic_llm → smart_llm → fallback prompt
```

**Scraping Fallbacks:**
```
BeautifulSoup → Browser → FireCrawl → None
```

**Retriever Fallbacks:**
```
MCP (if enabled) → Web retrievers → Empty results
```

---

### Section 14-20: Additional Coverage

**Section 14**: Logging and debugging setup
**Section 15**: Performance considerations (concurrency, optimization)
**Section 16**: Configuration examples (basic, detailed, deep, MCP, hybrid)
**Section 17**: Extensibility (custom prompts, retrievers, skills)
**Section 18**: Summary table of workflows
**Section 19**: Quick reference of key files and methods
**Section 20**: Special topics

---

## File Location Reference

### Core Research Engine
```
gpt_researcher/
├── agent.py                           # Main GPTResearcher class
├── prompts.py                         # All prompt templates
├── actions/
│   ├── query_processing.py            # Sub-query generation
│   ├── report_generation.py           # Report writing
│   ├── agent_creator.py               # Agent selection
│   ├── retriever.py                   # Retriever abstraction
│   └── web_scraping.py                # URL scraping
├── skills/
│   ├── researcher.py                  # ResearchConductor
│   ├── writer.py                      # ReportGenerator
│   ├── curator.py                     # SourceCurator
│   ├── context_manager.py             # ContextManager
│   ├── browser.py                     # BrowserManager
│   └── deep_research.py               # DeepResearchSkill
├── context/
│   ├── compression.py                 # Context compressors
│   └── retriever.py                   # Context retrieval
├── mcp/
│   ├── research.py                    # MCPResearchSkill
│   ├── tool_selector.py               # MCPToolSelector
│   ├── client.py                      # MCPClientManager
│   └── streaming.py                   # MCP streaming
├── retrievers/
│   ├── mcp/retriever.py               # MCPRetriever
│   ├── bing/bing.py                   # Bing search
│   ├── google/google.py               # Google search
│   ├── tavily/tavily_search.py        # Tavily search
│   └── ... (other retrievers)
└── config/
    └── config.py                       # Configuration management
```

### Backend Server
```
backend/
├── server/
│   ├── app.py                         # FastAPI main app
│   ├── server_utils.py                # Server utilities
│   ├── websocket_manager.py           # WebSocket handling
│   └── logging_config.py              # Logging setup
└── report_type/
    ├── basic_report/basic_report.py   # Basic pipeline
    └── detailed_report/detailed_report.py  # Detailed pipeline
```

---

## Key Data Structures

### ResearchRequest (API)
```python
{
    "task": str,                  # Research query
    "report_type": str,           # research_report, detailed_report, deep
    "report_source": str,         # web, local, hybrid
    "tone": str,                  # Objective, Formal, etc.
    "headers": dict,              # Additional config
    "mcp_configs": List[dict],    # MCP server configs
    "mcp_strategy": str           # fast, deep, disabled
}
```

### Search Result
```python
{
    "title": str,
    "href": str,
    "body": str
}
```

### Scraped Content
```python
{
    "url": str,
    "title": str,
    "content": str,
    "html_content": str
}
```

### MCP Configuration
```python
{
    "name": str,                  # Server name
    "command": str,               # Start command
    "args": List[str],            # Command arguments
    "connection_type": str,       # stdio, websocket, http
    "connection_url": str,        # For remote connections
    "tool_name": str              # Optional: specific tool
}
```

---

## Execution Time Complexity

| Pipeline | Retrievals | Sub-queries | Time | Cost |
|----------|-----------|-------------|------|------|
| Basic | 3-5 | 3-5 | ~2-3 min | Low |
| Detailed | 3-5 × N subtopics | 3-5 × N | ~5-15 min | Medium |
| Deep | 3-5 × breadth × depth | breadth × depth | ~10-30 min | High |

---

## Integration Points

### External Systems
1. **LLM Providers** - OpenAI, Anthropic, etc. (via GenericLLMProvider)
2. **Search APIs** - Bing, Google, Tavily, etc. (via Retrievers)
3. **Vector Stores** - LangChain, custom implementations
4. **Document Loaders** - Local files, Azure, LangChain documents
5. **MCP Servers** - Custom tools and services
6. **Browser Automation** - Playwright for JavaScript-rendered content
7. **Advanced Extraction** - FireCrawl, PyMuPDF

---

## Testing and Debugging

**Log Events:**
```python
await researcher._log_event("research", step="start", details={...})
```

**WebSocket Streaming:**
```python
await stream_output(
    output_type="logs",
    message_type="planning_research",
    message="Message content",
    websocket=websocket
)
```

---

## Best Practices

1. **Use appropriate report type:**
   - Basic: Quick answers
   - Detailed: Comprehensive analysis
   - Deep: In-depth research with follow-ups

2. **Configure MCP strategy:**
   - "fast": Default, good balance
   - "deep": When thoroughness is critical
   - "disabled": For testing or API issues

3. **Source curation:**
   - Enable for quality over quantity
   - Particularly useful for detailed reports

4. **Retriever selection:**
   - Use multiple retrievers for diversity
   - MCP for specialized tools
   - Web search for general queries

5. **Cost management:**
   - Monitor with `researcher.get_costs()`
   - Use appropriate token limits
   - Consider sub-query limits

6. **Performance optimization:**
   - Use compression for large contexts
   - Leverage parallel execution
   - Configure concurrency limits

---

## Documentation Statistics

- **Total Lines**: 1,784
- **Sections**: 20
- **Code Examples**: 50+
- **Tables**: 8
- **Flow Diagrams**: 10+
- **File References**: 40+

---

## How to Use This Documentation

1. **Quick Overview**: Read Executive Summary + Section 2 (Pipelines)
2. **Implementation**: Sections 3-5 (Components and Data Flow)
3. **Integration**: Sections 6, 8, 13 (MCP, Retrievers, Entry Points)
4. **Configuration**: Section 9 (Configuration)
5. **Examples**: Section 16 (Configuration Examples)
6. **Debugging**: Sections 14-15 (Error Handling, Logging)
7. **Reference**: Sections 18-20 (Quick Reference)

---

Generated: November 14, 2024
Repository: https://github.com/assafelovic/gpt-researcher
Branch: claude/document-prompts-pipelines-01Ld65MELbZrMxRhQRvsdFMc

