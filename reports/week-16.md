# Semester Week 16 Progress Report

## Completed Work

- Integrated the arXiv API to retrieve real research papers.
- Registered two tools with the Gemini API: search_papers and summarize_paper.
- Implemented automatic tool selection by the LLM.
- Added input validation and API error handling.
- Conducted 11 test cases to evaluate the agent.
- Saved 7 tool execution logs in tool_logs.jsonl.
- Added interactive user input.
- Created requirements.txt and updated the API configuration template.

## Important Commits

- Uploaded week16.ipynb with the updated AI agent and test results.
- Uploaded tool_logs.jsonl with tool execution records.
- Added requirements.txt for project dependencies.
- Updated the API configuration template.

## Current Functionality

- Searches for real research papers using the arXiv API.
- Provides paper titles, authors, publication years, and summaries.
- Summarizes specific papers based on their abstracts.
- Automatically selects the appropriate tool using Gemini.
- Answers general questions without calling tools.
- Validates user input and tool arguments.
- Handles API errors and unavailable papers.
- Records tool execution logs.

## Problems Encountered

- Slow response times from the Gemini API.
- API rate limit errors (429).
- Invalid user input and tool arguments.
- Some research summaries did not include source links.
- Difficulties with simulating API failures during testing.

## Solutions

- Added try-except blocks to handle API errors.
- Implemented input and tool argument validation.
- Used the arXiv API to retrieve real research papers.
- Used mock testing to simulate API failures.
- Added tool execution logs to track successful and failed calls.
- Identified missing source links and slow API responses as areas for further improvement.

## What I Learned

- How to integrate external APIs into an AI agent.
- How to register tools and implement LLM-based tool selection.
- How to return tool results to the LLM.
- How to validate inputs and handle API failures.
- How to test an AI agent using real and simulated scenarios.
- How to record tool execution logs and evaluate agent performance.

## Next Week

- Complete the final project report.
- Prepare the evaluation report with test results.
- Improve source link consistency in agent responses.
- Finalize project documentation and setup instructions.
- Prepare for the project demonstration and defense.
- Submit the final C Level project.
