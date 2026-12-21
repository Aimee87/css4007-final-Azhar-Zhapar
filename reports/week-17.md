# Semester Week 17 Progress Report

## Completed Work

- Prepared the final source code in week17.ipynb.
- Improved the system prompt to include source URLs.
- Successfully repeated the paper summarization test.
- Tested the handling of a real 503 API error.
- Completed the evaluation report with 14 test cases.
- Updated the README with project documentation.
- Documented the system architecture and usage examples.
- Prepared the Final Report.
- Documented the use of Microsoft Copilot and ChatGPT.
- Implemented generated output validation to check response type, non-empty content, and required source URLs.
- Successfully tested output validation and repeated end-to-end paper search and summarization tests.

## Important Commits

- Uploaded week17.ipynb with the improved system prompt.
- Added the completed evaluation report.
- Updated README.md with final project documentation.
- Updated final-report.md with project functionality,
  architecture, evaluation results, and AI assistance disclosure.

## Current Functionality

- Search for real research papers using the arXiv API.
- Retrieve up to three papers per search.
- Generate summaries based on paper abstracts.
- Provide original source URLs.
- Automatically select tools using Gemini.
- Return tool results to the LLM.
- Answer general questions without tool calls.
- Validate user input and tool arguments.
- Handle API errors and unavailable papers.
- Record tool execution logs.
- Accept interactive user requests through Jupyter Notebook.
- Generated output validation for response type, non-empty content, and required source URLs.

## Problems Encountered

- Gemini occasionally omitted source URLs in generated summaries.
- Gemini API returned a 503 Service Unavailable error.
- API response times were sometimes slow.
- External API availability affected testing.
- The final commit hash could not be determined before
  completing all repository updates.

## Solutions

- Improved the system prompt to request original source URLs.
- Added explicit instructions for abstract-based summaries.
- Successfully repeated the previously partially passed test.
- Used exception handling to prevent application crashes
  during API failures.
- Retried the request after the temporary 503 error.
- Documented API limitations and evaluation results.
- Planned to obtain the final commit hash after completing
  all repository updates.

## What I Learned

- How to improve AI agent responses through system prompts.
- How to evaluate and improve agent reliability.
- How to handle external API errors and limitations.
- How to document AI agent architecture and functionality.
- How to analyze test results and correct identified problems.
- How to prepare a complete AI project for final submission.
- The importance of reproducibility and transparent AI assistance disclosure.

## Next Week

Week 17 is the final project week.
