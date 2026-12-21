# Final Report

## Fork URL and Final Commit Hash

- Repository: https://github.com/Aimee87/css4007-final-Azhar-Zhapar
- Project snapshot commit: 6f8091e2971adb379ecfc1cc4a9bfa13d96b2119
- Final Source Code: week17.ipynb
- Project Level: C

The final submission commit hash will be provided separately
after committing this report.

## Demonstrated Level and Functionality

The project demonstrates Level C (Intermediate).

AI Research Paper Finder is an AI-powered research assistant
designed to help students and researchers find scientific
papers and understand their main ideas.

The implemented functionality includes:

- Integration with the Google Gemini API.
- Retrieval of real scientific papers through the arXiv API.
- Two registered tools: search_papers and summarize_paper.
- Automatic tool selection by the LLM.
- Execution of real tool calls.
- Generation of answers based on retrieved data.
- Direct responses without tool calls when appropriate.
- User input and tool argument validation.
- API error handling.
- Tool execution logging.
- Generated output validation.
- Evaluation using 14 test cases.

## Setup and Execution

The project was developed using Python and Jupyter Notebook.

### Requirements

- Python
- Jupyter Notebook
- google-genai
- python-dotenv
- arxiv
- Gemini API key

### Installation

```bash
pip install -r requirements.txt
pip install notebook
```

### Configuration

Add a valid Gemini API key to the local .env.example file.

The real API key must never be committed to GitHub.

### Execution

1. Launch Jupyter Notebook using `jupyter notebook`.
2. Open week17.ipynb.
3. Run the setup and function definition cells.
4. Run the final user input cell.
5. Enter a research request and receive the agent's response.

The test cells can be executed separately.

## Architecture and Decisions

### System Architecture

```mermaid
flowchart TD
    A[User Request] --> B[Input Validation]
    B --> C[Gemini LLM]
    C --> D{Tool Selection}
    D --> E[search_papers]
    D --> F[summarize_paper]
    D --> G[Direct Answer]
    E --> H[arXiv API]
    F --> H
    H --> I[Tool Results]
    I --> J[Gemini LLM]
    J --> K[Final Answer]
    G --> K
```

### Design Decisions

- Google Gemini was selected for language understanding and tool selection.
- The arXiv API was integrated to retrieve real research papers instead of relying on generated recommendations.
- Two separate tools were implemented for paper search and summarization.
- Search results were limited to three papers to reduce processing time and token usage.
- Input validation and exception handling were implemented to improve reliability.
- Output validation was implemented to check response type, non-empty content, and required source URLs.
- Tool execution logs were added to support evaluation and debugging.
- The tool execution loop was limited to three rounds.
- The system prompt was improved to encourage source links and abstract-based summaries.
- Python and Jupyter Notebook were selected for convenient development and testing.

## Evaluation Results and Limitations

The project was evaluated using 14 test cases covering tool selection, paper retrieval, summarization, input validation, output validation, and error handling.

### Evaluation Results

| Metric | Result |
|---|---|
| Total test cases | 14 |
| Passed | 13 |
| Partially passed | 1 |
| Failed | 0 |
| Recorded tool execution logs in Week 16 | 7 |

The partially passed test identified a missing source URL
in the generated summary. The system prompt was improved,
and the repeated test in Week 17 was successful.

Both real and simulated API errors were tested.

Output validation was tested successfully. All four validation checks returned the expected results. End-to-end paper search and summarization were also successfully retested.

### Limitations

- Dependency on Gemini and arXiv API availability.
- Possible API rate limits and server overload.
- Maximum of three papers per search.
- Summaries are based on abstracts rather than full papers.
- Research papers are retrieved only from arXiv.
- Output validation checks response type, non-empty content, and required URLs, but does not guarantee complete factual accuracy.
- Tool execution logs are saved manually.

### Evaluation Evidence

- [Evaluation Report](evaluation-report.md)
- [Tool Execution Logs](../tool_logs.jsonl)
- [Week 16 Tests](../week16.ipynb)
- [Final Source Code](../week17.ipynb)

## Tool Selection Evidence (C/A)

The agent uses Gemini function calling to select the
appropriate tool based on the user's request.

### Registered Tools

| Tool | Argument | Purpose |
|---|---|---|
| search_papers | topic (string) | Find research papers through arXiv |
| summarize_paper | title (string) | Retrieve a specific paper for summarization |

### Tool Selection Evidence

| User Request | Selected Tool | Result |
|---|---|---|
| Find research papers about machine learning | search_papers | Three real research papers retrieved |
| Summarize the paper Attention Is All You Need | summarize_paper | Abstract-based summary generated |
| Hello! What can you do? | No tool | Direct response generated |

The LLM selects tools and generates their arguments.
The Python application executes the selected tools and
returns their results to Gemini for final answer generation.

Tool selection is not based on hard-coded keywords.

### Supporting Evidence

- [Source Code](../week17.ipynb)
- [Tool Execution Logs](../tool_logs.jsonl)
- [Evaluation Report](evaluation-report.md)

## State, Multi-step Trace, and Guardrails (A)

Not applicable. This project targets Level C.

Level A autonomous workflows, persistent state management,
and advanced guardrails are outside the project scope.

However, basic reliability mechanisms were implemented:

- User input validation.
- Tool argument validation.
- Generated output validation.
- Unknown tool handling.
- API exception handling.
- A maximum of three tool execution rounds.
- Tool execution logging.

## Research Paper and Presentation (A)

Not applicable. This project targets Level C.

The research paper selection and presentation required
for Level A are outside the scope of this project.

## AI Assistance Disclosure

Microsoft Copilot and ChatGPT were used as AI assistants
during project development.

Microsoft Copilot was used during the initial stages of
project development. ChatGPT was used during the
subsequent stages.

AI assistance included:

- Project planning and architecture design.
- Code generation and improvement.
- Gemini and arXiv API integration.
- Debugging and error handling.
- Test case preparation.
- Documentation and report preparation.

I executed the code, tested the implemented functionality,
reviewed the results, and uploaded the project files to GitHub.

The use of both AI assistants is disclosed in accordance
with the course requirements.
