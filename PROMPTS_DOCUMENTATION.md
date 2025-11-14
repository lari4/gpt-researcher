# GPT Researcher - AI Prompts Documentation

This document provides a comprehensive catalog of all AI prompts used in the GPT Researcher application, organized by functional category. Each prompt includes a detailed description of its purpose, use case, and the actual prompt template.

**Location:** Most prompts are centrally managed in `/gpt_researcher/prompts.py` through the `PromptFamily` class system.

---

## Table of Contents

1. [MCP (Model Context Protocol) Prompts](#mcp-model-context-protocol-prompts)
2. [Research & Query Generation Prompts](#research--query-generation-prompts)
3. [Report Generation Prompts](#report-generation-prompts)
4. [Source Management Prompts](#source-management-prompts)
5. [Agent Selection & Role Prompts](#agent-selection--role-prompts)
6. [Deep Research Prompts](#deep-research-prompts)
7. [Specialized Format Prompts](#specialized-format-prompts)

---

## MCP (Model Context Protocol) Prompts

### 1. MCP Tool Selection Prompt

**Purpose:** This prompt enables the AI to intelligently select the most relevant MCP tools for a given research query. It uses LLM-based ranking with relevance scoring to choose 1-3 tools from available options.

**Use Case:** When multiple MCP tools are available, this prompt helps the system decide which tools would be most effective for answering the research question.

**Location:** `prompts.py:40-83` - `generate_mcp_tool_selection_prompt()`

**Parameters:**
- `query` (str): The research query
- `tools_info` (List[Dict]): Available tools with metadata
- `max_tools` (int): Maximum number of tools to select (default: 3)

**Prompt Template:**

```python
"""You are a research assistant helping to select the most relevant tools for a research query.

RESEARCH QUERY: "{query}"

AVAILABLE TOOLS:
{json.dumps(tools_info, indent=2)}

TASK: Analyze the tools and select EXACTLY {max_tools} tools that are most relevant for researching the given query.

SELECTION CRITERIA:
- Choose tools that can provide information, data, or insights related to the query
- Prioritize tools that can search, retrieve, or access relevant content
- Consider tools that complement each other (e.g., different data sources)
- Exclude tools that are clearly unrelated to the research topic

Return a JSON object with this exact format:
{{
  "selected_tools": [
    {{
      "index": 0,
      "name": "tool_name",
      "relevance_score": 9,
      "reason": "Detailed explanation of why this tool is relevant"
    }}
  ],
  "selection_reasoning": "Overall explanation of the selection strategy"
}}

Select exactly {max_tools} tools, ranked by relevance to the research query.
"""
```

---

### 2. MCP Research Execution Prompt

**Purpose:** This prompt guides the AI in conducting research using pre-selected MCP tools. It orchestrates tool calling and result processing to gather comprehensive information.

**Use Case:** After tools are selected, this prompt enables the AI to use those tools effectively to gather research data, handle failures, and synthesize results from multiple sources.

**Location:** `prompts.py:85-118` - `generate_mcp_research_prompt()`

**Parameters:**
- `query` (str): The research query
- `selected_tools` (List): List of selected MCP tools

**Prompt Template:**

```python
"""You are a research assistant with access to specialized tools. Your task is to research the following query and provide comprehensive, accurate information.

RESEARCH QUERY: "{query}"

INSTRUCTIONS:
1. Use the available tools to gather relevant information about the query
2. Call multiple tools if needed to get comprehensive coverage
3. If a tool call fails or returns empty results, try alternative approaches
4. Synthesize information from multiple sources when possible
5. Focus on factual, relevant information that directly addresses the query

AVAILABLE TOOLS: {tool_names}

Please conduct thorough research and provide your findings. Use the tools strategically to gather the most relevant and comprehensive information."""
```

---

## Research & Query Generation Prompts

### 3. Search Queries Generation Prompt

**Purpose:** This prompt generates multiple optimized search queries from a single research question. It helps decompose complex questions into targeted search terms for more comprehensive research coverage.

**Use Case:** Used at the beginning of the research process to create diverse search queries that will be executed against search engines or knowledge bases. Supports both simple and detailed report types with optional real-time context.

**Location:** `prompts.py:121-163` - `generate_search_queries_prompt()`

**Parameters:**
- `question` (str): The question to research
- `parent_query` (str): Main question (for detailed reports)
- `report_type` (str): Type of report being generated
- `max_iterations` (int): Number of queries to generate (default: 3)
- `context` (List[Dict]): Real-time web context for query refinement

**Prompt Template:**

```python
"""Write {max_iterations} google search queries to search online that form an objective opinion from the following task: "{task}"

Assume the current date is {datetime.now(timezone.utc).strftime('%B %d, %Y')} if required.

{context_prompt}
You must respond with a list of strings in the following format: [{dynamic_example}].
The response should contain ONLY the list.
"""

# If context is provided, this additional prompt is prepended:
"""
You are a seasoned research assistant tasked with generating search queries to find relevant information for the following task: "{task}".
Context: {context}

Use this context to inform and refine your search queries. The context provides real-time web information that can help you generate more specific and relevant queries. Consider any current events, recent developments, or specific details mentioned in the context that could enhance the search queries.
"""
```

---

### 4. Content Summary Prompt

**Purpose:** Generates concise summaries of text content based on a specific query or task. Focuses on extracting factual information, statistics, quotes, and key points relevant to the research question.

**Use Case:** Used to condense large amounts of scraped or retrieved content into relevant, digestible summaries. If the query cannot be answered, provides a general summary instead.

**Location:** `prompts.py:422-434` - `generate_summary_prompt()`

**Parameters:**
- `query` (str): The research question or task
- `data` (str): Text content to summarize

**Prompt Template:**

```python
"""{data}
 Using the above text, summarize it based on the following task or query: "{query}".
 If the query cannot be answered using the text, YOU MUST summarize the text in short.
 Include all factual information such as numbers, stats, quotes, etc if available. """
```

---

