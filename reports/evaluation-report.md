# Evaluation Report

## Environment and Model

- Project: AI Research Paper Finder
- Level: C
- Programming language: Python
- Development environment: Jupyter Notebook
- Operating system: Windows
- LLM provider: Google Gemini API
- Model: gemini-3.5-flash
- External API: arXiv
- Libraries: google-genai, python-dotenv, arxiv
- Testing method: Functional testing and simulated API failures
- Source code: week16.ipynb and week17.ipynb

## Test Cases and Results

| ID | Requirement | Input | Expected | Actual | Pass/Fail | Evidence |
|---|---|---|---|---|---|---|
| T01 | Paper search | Machine learning | Retrieve 3 real papers | 3 papers retrieved from arXiv | PASS | week16.ipynb |
| T02 | Paper retrieval | Attention Is All You Need | Retrieve paper abstract and URL | Abstract and URL retrieved | PASS | week16.ipynb |
| T03 | Tool selection | Find papers about machine learning | Select search_papers | Correct tool and argument selected | PASS | week16.ipynb |
| T04 | End-to-end search | Find research papers about machine learning | Return grounded research results | Papers, summaries and links returned | PASS | week16.ipynb |
| T05 | Paper summarization | Summarize Attention Is All You Need | Return summary and source link | Summary returned without URL | PARTIAL | week16.ipynb |
| T06 | No-tool response | Hello! What can you do? | Answer without tools | Answer returned with 0 tool calls | PASS | week16.ipynb |
| T07 | Input validation | Empty input, spaces, number | Reject invalid requests | All invalid requests rejected | PASS | week16.ipynb |
| T08 | Tool validation | Invalid arguments and unknown tool | Return validation errors | Correct errors returned | PASS | week16.ipynb |
| T09 | Unavailable paper | Nonexistent paper title | Return paper not found | Paper not found returned | PASS | week16.ipynb |
| T10 | arXiv API failure | Simulated API exception | Handle failure without crashing | Error handled successfully | PASS | week16.ipynb |
| T11 | Gemini API failure | Simulated 429 error | Handle failure without crashing | Error handled successfully | PASS | week16.ipynb |
| T12 | Server overload | Real Gemini 503 error | Handle API unavailability | Error returned without crashing | PASS | Week 17 execution |
| T13 | Improved summarization | Summarize Attention Is All You Need | Include summary, URL and abstract notice | All required elements returned | PASS | week17.ipynb |
| T14 | Output validation | Valid response, empty response, missing URL, invalid type | Accept valid output and reject invalid output | All four checks returned expected results | PASS |

### Evaluation Summary

- Total test cases: 14
- Passed: 13
- Partially passed: 1
- Failed: 0
- The issue identified in T05 was resolved in T13.
- Tool execution evidence: tool_logs.jsonl (7 records from Week 16).

## Failure Analysis

- T05 revealed that Gemini could generate a paper summary without including the original source URL.
- The system prompt was updated in Week 17 to require source URLs and clarify that summaries are based on abstracts.
- T13 confirmed that the updated prompt resolved this issue in the repeated test.
- Gemini returned a real 503 error due to high server demand.
- The agent handled the error without crashing.
- Simulated arXiv and Gemini API failures confirmed that exception handling worked correctly.

## Guardrail Tests (A level)

Not applicable. This project targets C Level.

Basic input validation, tool validation, and API error handling were implemented and tested as part of the C Level requirements.

## Limitations

- The agent depends on the availability of the Gemini and arXiv APIs.
- API rate limits and high server demand may cause delays or temporary errors.
- Research paper searches are limited to three results per request.
- Paper summaries are based on abstracts rather than full-text articles.
- Research papers are retrieved only from the arXiv database.
- The LLM may occasionally omit information despite system prompt instructions.
- Tool execution logs are saved manually through the notebook.
