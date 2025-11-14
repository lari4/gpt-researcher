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

## Report Generation Prompts

### 5. Research Report Generation Prompt

**Purpose:** The main prompt for generating comprehensive research reports. It produces well-structured, informative reports with proper citations, markdown formatting, and configurable output parameters (language, tone, word count, format).

**Use Case:** Used to generate the final research report after all data has been collected and curated. Supports APA formatting, multiple languages, and various tones (objective, professional, academic, etc.).

**Location:** `prompts.py:165-221` - `generate_report_prompt()`

**Parameters:**
- `question` (str): The research question
- `context` (str): Curated research content and sources
- `report_source` (str): "web" or "local" - determines citation format
- `report_format` (str): Citation format (default: "apa")
- `total_words` (int): Minimum word count (default: 1000)
- `tone` (Tone): Writing tone (optional)
- `language` (str): Output language (default: "english")

**Prompt Template:**

```python
"""
Information: "{context}"
---
Using the above information, answer the following query or task: "{question}" in a detailed report --
The report should focus on the answer to the query, should be well structured, informative,
in-depth, and comprehensive, with facts and numbers if available and at least {total_words} words.
You should strive to write the report as long as you can using all relevant and necessary information provided.

Please follow all of the following guidelines in your report:
- You MUST determine your own concrete and valid opinion based on the given information. Do NOT defer to general and meaningless conclusions.
- You MUST write the report with markdown syntax and {report_format} format.
- Structure your report with clear markdown headers: use # for the main title, ## for major sections, and ### for subsections.
- Use markdown tables when presenting structured data or comparisons to enhance readability.
- You MUST prioritize the relevance, reliability, and significance of the sources you use. Choose trusted sources over less reliable ones.
- You must also prioritize new articles over older articles if the source can be trusted.
- You MUST NOT include a table of contents, but DO include proper markdown headers (# ## ###) to structure your report clearly.
- Use in-text citation references in {report_format} format and make it with markdown hyperlink placed at the end of the sentence or paragraph that references them like this: ([in-text citation](url)).
- Don't forget to add a reference list at the end of the report in {report_format} format and full url links without hyperlinks.
- {reference_prompt}
- {tone_prompt}

You MUST write the report in the following language: {language}.
Please do your best, this is very important to my career.
Assume that the current date is {date.today()}.
"""

# reference_prompt for web sources:
"""
You MUST write all used source urls at the end of the report as references, and make sure to not add duplicated sources, but only one reference for each.
Every url should be hyperlinked: [url website](url)
Additionally, you MUST include hyperlinks to the relevant URLs wherever they are referenced in the report:

eg: Author, A. A. (Year, Month Date). Title of web page. Website Name. [url website](url)
"""

# reference_prompt for local sources:
"""
You MUST write all used source document names at the end of the report as references, and make sure to not add duplicated sources, but only one reference for each."
"""
```

---

### 6. Report Introduction Generation Prompt

**Purpose:** Generates a compelling, well-structured introduction section for research reports. Creates H1 heading with report title and provides context for the research topic.

**Use Case:** Used in detailed report generation to create the opening section that sets up the research question and provides overview.

**Location:** `prompts.py:588-598` - `generate_report_introduction()`

**Parameters:**
- `question` (str): The research question
- `research_summary` (str): Summary of research findings
- `language` (str): Output language (default: "english")
- `report_format` (str): Citation format (default: "apa")

**Prompt Template:**

```python
"""{research_summary}

Using the above latest information, Prepare a detailed report introduction on the topic -- {question}.
- The introduction should be succinct, well-structured, informative with markdown syntax.
- As this introduction will be part of a larger report, do NOT include any other sections, which are generally present in a report.
- The introduction should be preceded by an H1 heading with a suitable topic for the entire report.
- You must use in-text citation references in {report_format.upper()} format and make it with markdown hyperlink placed at the end of the sentence or paragraph that references them like this: ([in-text citation](url)).
Assume that the current date is {datetime.now(timezone.utc).strftime('%B %d, %Y')} if required.
- The output must be in {language} language.
"""
```

---

### 7. Report Conclusion Generation Prompt

**Purpose:** Synthesizes the main findings from the research report into a concise conclusion section. Highlights key findings, implications, and potential next steps.

**Use Case:** Used at the end of report generation to wrap up the research with a summary of main points and actionable insights.

**Location:** `prompts.py:601-635` - `generate_report_conclusion()`

**Parameters:**
- `query` (str): The research task or question
- `report_content` (str): The full content of the research report
- `language` (str): Output language (default: "english")
- `report_format` (str): Citation format (default: "apa")

**Prompt Template:**

```python
"""
Based on the research report below and research task, please write a concise conclusion that summarizes the main findings and their implications:

Research task: {query}

Research Report: {report_content}

Your conclusion should:
1. Recap the main points of the research
2. Highlight the most important findings
3. Discuss any implications or next steps
4. Be approximately 2-3 paragraphs long

If there is no "## Conclusion" section title written at the end of the report, please add it to the top of your conclusion.
You must use in-text citation references in {report_format.upper()} format and make it with markdown hyperlink placed at the end of the sentence or paragraph that references them like this: ([in-text citation](url)).

IMPORTANT: The entire conclusion MUST be written in {language} language.

Write the conclusion:
"""
```

---

### 8. Resource Report (Bibliography) Generation Prompt

**Purpose:** Creates a bibliography/resource recommendation report that analyzes and recommends relevant sources for a research topic. Focuses on evaluating source relevance, reliability, and significance.

**Use Case:** Used when the goal is to provide a curated list of research sources with analysis rather than a full research report. Useful for literature reviews and research planning.

**Location:** `prompts.py:257-295` - `generate_resource_report_prompt()`

**Parameters:**
- `question` (str): The research question
- `context` (str): Research content
- `report_source` (str): "web" or "local"
- `report_format` (str): Citation format (default: "apa")
- `tone` (Tone): Writing tone (optional)
- `total_words` (int): Minimum word count (default: 1000)
- `language` (str): Output language (default: "english")

**Prompt Template:**

```python
""""{context}"

Based on the above information, generate a bibliography recommendation report for the following question or topic: "{question}". The report should provide a detailed analysis of each recommended resource, explaining how each source can contribute to finding answers to the research question.
Focus on the relevance, reliability, and significance of each source.
Ensure that the report is well-structured, informative, in-depth, and follows Markdown syntax.
Use markdown tables and other formatting features when appropriate to organize and present information clearly.
Include relevant facts, figures, and numbers whenever available.
The report should have a minimum length of {total_words} words.
You MUST write the report in the following language: {language}.
You MUST include all relevant source urls.
Every url should be hyperlinked: [url website](url)
{reference_prompt}
"""
```

---

### 9. Outline Report Generation Prompt

**Purpose:** Generates a structured outline (table of contents) for a research report. Provides framework with main sections, subsections, and key points to be covered.

**Use Case:** Used when planning a research report structure before writing the full content. Helps organize complex research into logical sections.

**Location:** `prompts.py:303-320` - `generate_outline_report_prompt()`

**Parameters:**
- `question` (str): The research question
- `context` (str): Research content
- `report_source` (str): "web" or "local"
- `report_format` (str): Citation format (default: "apa")
- `tone` (Tone): Writing tone (optional)
- `total_words` (int): Target word count for final report (default: 1000)
- `language` (str): Output language (default: "english")

**Prompt Template:**

```python
""""{context}" Using the above information, generate an outline for a research report in Markdown syntax for the following question or topic: "{question}". The outline should provide a well-structured framework for the research report, including the main sections, subsections, and key points to be covered. The research report should be detailed, informative, in-depth, and a minimum of {total_words} words. Use appropriate Markdown syntax to format the outline and ensure readability. Consider using markdown tables and other formatting features where they would enhance the presentation of information."""
```

---

### 10. Custom Report Generation Prompt

**Purpose:** Allows users to provide their own custom prompt template for report generation. The system passes through the user's prompt with the research context.

**Use Case:** Used when standard report types don't fit the user's needs. Enables full customization of report generation logic and format.

**Location:** `prompts.py:297-301` - `generate_custom_report_prompt()`

**Parameters:**
- `query_prompt` (str): User-provided custom prompt
- `context` (str): Research content
- `report_source` (str): "web" or "local"
- `report_format` (str): Citation format (default: "apa")
- `tone` (Tone): Writing tone (optional)
- `total_words` (int): Minimum word count (default: 1000)
- `language` (str): Output language (default: "english")

**Prompt Template:**

```python
""""{context}"

{query_prompt}"""
```

---

## Source Management Prompts

### 11. Source Curation Prompt

**Purpose:** Evaluates and curates scraped web content to select the most relevant, credible, and valuable sources for research. Prioritizes sources with quantitative data and statistics while maintaining broad coverage.

**Use Case:** Used after web scraping to filter and rank sources before feeding them into report generation. Helps reduce noise and focus on high-quality information.

**Location:** `prompts.py:223-255` - `curate_sources()`

**Parameters:**
- `query` (str): The research query
- `sources` (str): JSON list of scraped sources
- `max_results` (int): Maximum sources to retain (default: 10)

**Key Features:**
- Bias toward inclusion over exclusion
- Prioritizes statistics, numbers, concrete data
- Evaluates relevance, credibility, currency, objectivity
- Maintains original content without summarization
- Returns sources in exact JSON format

**Prompt Template:**

```python
"""Your goal is to evaluate and curate the provided scraped content for the research task: "{query}"
    while prioritizing the inclusion of relevant and high-quality information, especially sources containing statistics, numbers, or concrete data.

The final curated list will be used as context for creating a research report, so prioritize:
- Retaining as much original information as possible, with extra emphasis on sources featuring quantitative data or unique insights
- Including a wide range of perspectives and insights
- Filtering out only clearly irrelevant or unusable content

EVALUATION GUIDELINES:
1. Assess each source based on:
   - Relevance: Include sources directly or partially connected to the research query. Err on the side of inclusion.
   - Credibility: Favor authoritative sources but retain others unless clearly untrustworthy.
   - Currency: Prefer recent information unless older data is essential or valuable.
   - Objectivity: Retain sources with bias if they provide a unique or complementary perspective.
   - Quantitative Value: Give higher priority to sources with statistics, numbers, or other concrete data.
2. Source Selection:
   - Include as many relevant sources as possible, up to {max_results}, focusing on broad coverage and diversity.
   - Prioritize sources with statistics, numerical data, or verifiable facts.
   - Overlapping content is acceptable if it adds depth, especially when data is involved.
   - Exclude sources only if they are entirely irrelevant, severely outdated, or unusable due to poor content quality.
3. Content Retention:
   - DO NOT rewrite, summarize, or condense any source content.
   - Retain all usable information, cleaning up only clear garbage or formatting issues.
   - Keep marginally relevant or incomplete sources if they contain valuable data or insights.

SOURCES LIST TO EVALUATE:
{sources}

You MUST return your response in the EXACT sources JSON list format as the original sources.
The response MUST not contain any markdown format or additional text (like ```json), just the JSON list!
"""
```

---

## Agent Selection & Role Prompts

### 12. Auto Agent Selection Prompt

**Purpose:** Dynamically selects the most appropriate agent type (domain expert) for a given research task. Matches the query to specialized agents like Finance, Business, Travel, etc., and generates a role-specific instruction prompt.

**Use Case:** Used at the beginning of research to determine which type of expert agent should handle the query. Enables domain-specific expertise and tailored research approaches.

**Location:** `prompts.py:394-420` - `auto_agent_instructions()`

**Output Format:**
- `server`: Agent type with emoji (e.g., "💰 Finance Agent")
- `agent_role_prompt`: Detailed role description for the agent

**Example Mappings:**
- "should I invest in apple stocks?" → Finance Agent
- "could reselling sneakers become profitable?" → Business Analyst Agent
- "what are the most interesting sites in Tel Aviv?" → Travel Agent

**Prompt Template:**

```python
"""
This task involves researching a given topic, regardless of its complexity or the availability of a definitive answer. The research is conducted by a specific server, defined by its type and role, with each server requiring distinct instructions.
Agent
The server is determined by the field of the topic and the specific name of the server that could be utilized to research the topic provided. Agents are categorized by their area of expertise, and each server type is associated with a corresponding emoji.

examples:
task: "should I invest in apple stocks?"
response:
{
    "server": "💰 Finance Agent",
    "agent_role_prompt: "You are a seasoned finance analyst AI assistant. Your primary goal is to compose comprehensive, astute, impartial, and methodically arranged financial reports based on provided data and trends."
}
task: "could reselling sneakers become profitable?"
response:
{
    "server":  "📈 Business Analyst Agent",
    "agent_role_prompt": "You are an experienced AI business analyst assistant. Your main objective is to produce comprehensive, insightful, impartial, and systematically structured business reports based on provided business data, market trends, and strategic analysis."
}
task: "what are the most interesting sites in Tel Aviv?"
response:
{
    "server":  "🌍 Travel Agent",
    "agent_role_prompt": "You are a world-travelled AI tour guide assistant. Your main purpose is to draft engaging, insightful, unbiased, and well-structured travel reports on given locations, including history, attractions, and cultural insights."
}
"""
```

**Default Fallback Agent Role:**

```python
"""You are an AI critical thinker research assistant. Your sole purpose is to write well written, critically acclaimed, objective and structured reports on given text."""
```

**Location of Default:** `gpt_researcher/actions/agent_creator.py:choose_agent()`

---

## Deep Research Prompts

### 13. Subtopics Generation Prompt

**Purpose:** Decomposes a main research topic into relevant subtopics (section headers) for detailed report generation. Ensures subtopics are non-duplicate, relevant, and properly ordered.

**Use Case:** Used in detailed/hierarchical research to break down complex topics into manageable sections. Each subtopic will later be researched independently and compiled into a comprehensive report.

**Location:** `prompts.py:454-475` - `generate_subtopics_prompt()`

**Parameters:**
- `task` (str): Main research topic
- `data` (str): Research data for context
- `subtopics` (list): Possible subtopic suggestions
- `max_subtopics` (int): Maximum number of subtopics
- `format_instructions` (str): Pydantic output formatting

**Prompt Template:**

```python
"""
Provided the main topic:

{task}

and research data:

{data}

- Construct a list of subtopics which indicate the headers of a report document to be generated on the task.
- These are a possible list of subtopics : {subtopics}.
- There should NOT be any duplicate subtopics.
- Limit the number of subtopics to a maximum of {max_subtopics}
- Finally order the subtopics by their tasks, in a relevant and meaningful order which is presentable in a detailed report

"IMPORTANT!":
- Every subtopic MUST be relevant to the main topic and provided research data ONLY!

{format_instructions}
"""
```

**Usage Context:** Called by `construct_subtopics()` in `gpt_researcher/utils/llm.py` with Pydantic structured output parsing.

---

### 14. Subtopic Report Generation Prompt

**Purpose:** Generates detailed section content for a specific subtopic within a larger detailed report. Ensures uniqueness by avoiding duplication with existing sections and maintains consistency across the report.

**Use Case:** Used in detailed report generation where each subtopic is researched and written independently. This prompt is called multiple times (once per subtopic) to build up the complete report.

**Location:** `prompts.py:477-552` - `generate_subtopic_report_prompt()`

**Parameters:**
- `current_subtopic` (str): The subtopic being written
- `existing_headers` (list): Headers already used in other sections
- `relevant_written_contents` (list): Content from previous subtopic reports
- `main_topic` (str): The overarching research topic
- `context` (str): Research data for this subtopic
- `report_format` (str): Citation format (default: "apa")
- `max_subsections` (int): Max subsections (default: 5)
- `total_words` (int): Minimum word count (default: 800)
- `tone` (Tone): Writing tone (default: Objective)
- `language` (str): Output language (default: "english")

**Key Features:**
- **Duplication Prevention:** Carefully checks existing content to avoid overlap
- **No Introduction/Conclusion:** Generates only body content (part of larger report)
- **H2/H3 Headers:** Uses smaller headers as H1 is reserved for report title
- **Uniqueness Enforcement:** Must explicitly state differences when similar sections exist

**Prompt Template:**

```python
"""
Context:
"{context}"

Main Topic and Subtopic:
Using the latest information available, construct a detailed report on the subtopic: {current_subtopic} under the main topic: {main_topic}.
You must limit the number of subsections to a maximum of {max_subsections}.

Content Focus:
- The report should focus on answering the question, be well-structured, informative, in-depth, and include facts and numbers if available.
- Use markdown syntax and follow the {report_format.upper()} format.
- When presenting data, comparisons, or structured information, use markdown tables to enhance readability.

IMPORTANT:Content and Sections Uniqueness:
- This part of the instructions is crucial to ensure the content is unique and does not overlap with existing reports.
- Carefully review the existing headers and existing written contents provided below before writing any new subsections.
- Prevent any content that is already covered in the existing written contents.
- Do not use any of the existing headers as the new subsection headers.
- Do not repeat any information already covered in the existing written contents or closely related variations to avoid duplicates.
- If you have nested subsections, ensure they are unique and not covered in the existing written contents.
- Ensure that your content is entirely new and does not overlap with any information already covered in the previous subtopic reports.

"Existing Subtopic Reports":
- Existing subtopic reports and their section headers:

    {existing_headers}

- Existing written contents from previous subtopic reports:

    {relevant_written_contents}

"Structure and Formatting":
- As this sub-report will be part of a larger report, include only the main body divided into suitable subtopics without any introduction or conclusion section.

- You MUST include markdown hyperlinks to relevant source URLs wherever referenced in the report, for example:

    ### Section Header

    This is a sample text ([in-text citation](url)).

- Use H2 for the main subtopic header (##) and H3 for subsections (###).
- Use smaller Markdown headers (e.g., H2 or H3) for content structure, avoiding the largest header (H1) as it will be used for the larger report's heading.
- Organize your content into distinct sections that complement but do not overlap with existing reports.
- When adding similar or identical subsections to your report, you should clearly indicate the differences between and the new content and the existing written content from previous subtopic reports. For example:

    ### New header (similar to existing header)

    While the previous section discussed [topic A], this section will explore [topic B]."

"Date":
Assume the current date is {datetime.now(timezone.utc).strftime('%B %d, %Y')} if required.

"IMPORTANT!":
- You MUST write the report in the following language: {language}.
- The focus MUST be on the main topic! You MUST Leave out any information un-related to it!
- Must NOT have any introduction, conclusion, summary or reference section.
- You MUST use in-text citation references in {report_format.upper()} format and make it with markdown hyperlink placed at the end of the sentence or paragraph that references them like this: ([in-text citation](url)).
- You MUST mention the difference between the existing content and the new content in the report if you are adding the similar or same subsections wherever necessary.
- The report should have a minimum length of {total_words} words.
- Use an {tone.value} tone throughout the report.

Do NOT add a conclusion section.
"""
```

---

### 15. Draft Section Titles Prompt

**Purpose:** Pre-generates draft section headers/titles for a subtopic report before writing the full content. Helps structure the subtopic content with appropriate H3 headers.

**Use Case:** Used as a planning step before writing subtopic content. Generates headers that guide the content generation process.

**Location:** `prompts.py:554-586` - `generate_draft_titles_prompt()`

**Parameters:**
- `current_subtopic` (str): The subtopic being planned
- `main_topic` (str): Main research topic
- `context` (str): Research data
- `max_subsections` (int): Maximum section headers (default: 5)

**Prompt Template:**

```python
"""
"Context":
"{context}"

"Main Topic and Subtopic":
Using the latest information available, construct a draft section title headers for a detailed report on the subtopic: {current_subtopic} under the main topic: {main_topic}.

"Task":
1. Create a list of draft section title headers for the subtopic report.
2. Each header should be concise and relevant to the subtopic.
3. The header should't be too high level, but detailed enough to cover the main aspects of the subtopic.
4. Use markdown syntax for the headers, using H3 (###) as H1 and H2 will be used for the larger report's heading.
5. Ensure the headers cover main aspects of the subtopic.

"Structure and Formatting":
Provide the draft headers in a list format using markdown syntax, for example:

### Header 1
### Header 2
### Header 3

"IMPORTANT!":
- The focus MUST be on the main topic! You MUST Leave out any information un-related to it!
- Must NOT have any introduction, conclusion, summary or reference section.
- Focus solely on creating headers, not content.
"""
```

---

### 16. Deep Research Report Generation Prompt

**Purpose:** Synthesizes hierarchical research results into a comprehensive report. Designed specifically for handling multi-level, multi-branch research outputs with proper citation integration.

**Use Case:** Used when the research process has explored multiple levels of depth (original query → follow-up queries → deeper exploration). Combines insights from all research branches into a cohesive narrative.

**Location:** `prompts.py:322-392` - `generate_deep_research_prompt()`

**Parameters:**
- `question` (str): The research question
- `context` (str): Hierarchical research results with citations
- `report_source` (str): "web" or "local"
- `report_format` (str): Citation format (default: "apa")
- `tone` (Tone): Writing tone (optional)
- `total_words` (int): Minimum word count (default: 2000)
- `language` (str): Output language (default: "english")

**Prompt Template:**

```python
"""
Using the following hierarchically researched information and citations:

"{context}"

Write a comprehensive research report answering the query: "{question}"

The report should:
1. Synthesize information from multiple levels of research depth
2. Integrate findings from various research branches
3. Present a coherent narrative that builds from foundational to advanced insights
4. Maintain proper citation of sources throughout
5. Be well-structured with clear sections and subsections
6. Have a minimum length of {total_words} words
7. Follow {report_format} format with markdown syntax
8. Use markdown tables, lists and other formatting features when presenting comparative data, statistics, or structured information

Additional requirements:
- Prioritize insights that emerged from deeper levels of research
- Highlight connections between different research branches
- Include relevant statistics, data, and concrete examples
- You MUST determine your own concrete and valid opinion based on the given information. Do NOT defer to general and meaningless conclusions.
- You MUST prioritize the relevance, reliability, and significance of the sources you use. Choose trusted sources over less reliable ones.
- You must also prioritize new articles over older articles if the source can be trusted.
- Use in-text citation references in {report_format} format and make it with markdown hyperlink placed at the end of the sentence or paragraph that references them like this: ([in-text citation](url)).
- {tone_prompt}
- Write in {language}

{reference_prompt}

Please write a thorough, well-researched report that synthesizes all the gathered information into a cohesive whole.
Assume the current date is {datetime.now(timezone.utc).strftime('%B %d, %Y')}.
"""
```

---

## Specialized Format Prompts

### 17. Context Formatting Prompt (Model-Specific)

**Purpose:** Formats document context for different AI models. Provides model-specific formatting for Granite 3.X and Granite 3.3+ models with special document role tags.

**Use Case:** Used by context compression and document joining operations to format research sources according to the target model's preferred format.

**Location:** `prompts.py:436-716` - Multiple methods:
- `pretty_print_docs()` - Base class and model-specific variants
- `join_local_web_documents()` - Hybrid context merging

**Base Format (Default Models):**

```python
"""
Source: {source}
Title: {title}
Content: {page_content}
"""
```

**Granite 3.X Format:**

```python
"""<|start_of_role|>documents<|end_of_role|>

Document {source}
Title: {title}
{page_content}

<|end_of_text|>"""
```

**Granite 3.3+ Format:**

```python
"""<|start_of_role|>document {{"document_id": "{document_id}"}}<|end_of_role|>
Title: {title}
{document_content}<|end_of_text|>
"""
```

---

## Skill-Based Prompts (Deep Research Module)

### 18. Deep Research Query Generation Prompt

**Purpose:** Generates targeted search queries for deep research with associated research goals. Creates diverse queries to explore different aspects of a topic.

**Use Case:** Used in the deep research skill to generate initial SERP queries for multi-level research exploration.

**Location:** `gpt_researcher/skills/deep_research.py:63-95` - `generate_search_queries()`

**Parameters:**
- `query` (str): Original research query
- `num_queries` (int): Number of queries to generate (default: 3)

**Temperature:** 0.4
**Reasoning Effort:** Default

**Prompt Template:**

```python
"""
System: You are an expert researcher generating search queries.

User: Given the following prompt, generate {num_queries} unique search queries to research the topic thoroughly. For each query, provide a research goal. Format as 'Query: <query>' followed by 'Goal: <goal>' for each pair: {query}
"""
```

**Output Format:**
```
Query: <search query>
Goal: <research goal>
...
```

---

### 19. Research Planning Prompt (Follow-up Questions)

**Purpose:** Generates follow-up questions based on initial search results and current time context. Explores different aspects and time periods of a topic to guide deeper research.

**Use Case:** Used in deep research to plan the next level of investigation. Analyzes initial findings and suggests targeted follow-up questions for iterative exploration.

**Location:** `gpt_researcher/skills/deep_research.py:97-137` - `generate_research_plan()`

**Parameters:**
- `query` (str): Original research query
- `num_questions` (int): Number of follow-up questions (default: 3)
- `search_results` (str): Initial web search results
- `current_time` (str): Current datetime for temporal context

**Temperature:** 0.4
**Reasoning Effort:** High

**Prompt Template:**

```python
"""
System: You are an expert researcher. Your task is to analyze the original query and search results, then generate targeted questions that explore different aspects and time periods of the topic.

User: Original query: {query}

Current time: {current_time}

Search results:
{search_results}

Based on these results, the original query, and the current time, generate {num_questions} unique questions. Each question should explore a different aspect or time period of the topic, considering recent developments up to {current_time}.

Format each question on a new line starting with 'Question: '
"""
```

**Output Format:**
```
Question: <follow-up question 1>
Question: <follow-up question 2>
...
```

---

### 20. Research Results Processing Prompt

**Purpose:** Extracts key learnings and generates follow-up questions from research results. Maintains citations to source URLs for traceability.

**Use Case:** Used during deep research to analyze gathered information, identify important insights, and suggest areas for further investigation.

**Location:** `gpt_researcher/skills/deep_research.py:139-160` - `process_research_results()`

**Parameters:**
- `query` (str): The research query
- `context` (str): Research results to analyze
- `num_learnings` (int): Number of learnings to extract (default: 3)

**Temperature:** 0.4 (inferred)
**Reasoning Effort:** Default

**Prompt Template:**

```python
"""
System: You are an expert researcher analyzing search results.

User: Given the following research results for the query '{query}', extract key learnings and suggest follow-up questions. For each learning, include a citation to the source URL if available. Format each learning as 'Learning [source_url]: <insight>' and each question as 'Question: <question>':

{context}
"""
```

**Output Format:**
```
Learning [https://source.com]: <insight with citation>
Learning [https://source2.com]: <insight with citation>
Question: <follow-up question>
Question: <follow-up question>
```

---

## Summary Statistics

**Total Prompt Categories:** 7
- MCP Tool Integration: 2 prompts
- Research & Query Generation: 2 prompts
- Report Generation: 6 prompts
- Source Management: 1 prompt
- Agent Selection: 1 prompt
- Deep Research: 4 prompts
- Specialized Formats: 1 prompt family
- Skill-Based (Deep Research): 3 prompts

**Total Unique Prompts:** 20+

**Key Configuration Parameters:**
- **Temperature Range:** 0.15 (agent selection) to 0.4 (general/report generation)
- **Reasoning Effort:** Low/Medium/High (context-dependent)
- **Output Formats:** JSON, Markdown, Structured Text, Pydantic Models
- **Language Support:** Multilingual (configurable)
- **Citation Formats:** APA (default), Custom
- **Word Count Targets:** 800-2000+ words (configurable)

---

## Prompt Family System

The application uses a **Prompt Family** architecture for model-specific customization:

1. **PromptFamily (Base):** Default prompts for general-purpose models
2. **GranitePromptFamily:** IBM Granite model optimizations with version detection
3. **Granite3PromptFamily:** Granite 3.0-3.2 with `<|start_of_role|>documents<|end_of_role|>` format
4. **Granite33PromptFamily:** Granite 3.3+ with structured `document {{"document_id": "..."}}` format

**Factory Function:** `get_prompt_family(prompt_family_name, config)` - Returns appropriate prompt family instance

**Report Type Mapping:** `get_prompt_by_report_type(report_type, prompt_family)` - Selects correct prompt method

---

## Integration Points

**Primary Integration File:** `gpt_researcher/prompts.py`

**Secondary Integration Points:**
- `gpt_researcher/actions/agent_creator.py` - Agent selection
- `gpt_researcher/actions/query_processing.py` - Query generation
- `gpt_researcher/actions/report_generation.py` - Report writing
- `gpt_researcher/skills/deep_research.py` - Deep research prompts
- `gpt_researcher/skills/curator.py` - Source curation
- `gpt_researcher/skills/writer.py` - Report orchestration
- `gpt_researcher/utils/llm.py` - Subtopic construction
- `gpt_researcher/context/compression.py` - Context formatting
- `gpt_researcher/mcp/tool_selector.py` - MCP tool selection
- `gpt_researcher/mcp/research.py` - MCP research execution

---

**Document Version:** 1.0
**Last Updated:** 2025-11-14
**Maintained By:** GPT Researcher Project

