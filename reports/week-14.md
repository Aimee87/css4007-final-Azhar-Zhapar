# Semester Week 14 Progress Report

## Completed Work

Completed the tool-calling workflow. Added error handling to the search_papers tool. Added error handling to the summarize_paper tool. Added error handling to the tool selection process. Tested the complete workflow using different user requests. Verified successful tool execution and validation handling. Improved the reliability of the AI Research Paper Finder.

## Important Commits

Added error handling to the search_papers tool. Added error handling to the summarize_paper tool. Added error handling to the tool selection workflow. Tested the complete tool-calling workflow with different user requests.

## Current Functionality

The user can search for research papers on a selected topic. The user can request a summary of a specific research paper. The Gemini model automatically selects the appropriate tool based on the user request. The selected tool is executed automatically. The application includes error handling for tool execution and tool selection. The application validates user input and handles invalid requests safely.

## Problems Encountered

Difficulty implementing reliable tool error handling. Challenges ensuring that the application does not fail when a tool encounters an error. Understanding how to handle invalid or empty user requests within the tool-calling workflow. Ensuring consistent behavior across different user requests and tool executions.

## Solutions

Implemented error handling using try-except blocks in all major tools. Added validation checks for user input before tool execution. Improved the tool-calling workflow by handling unexpected tool selection results. Tested the application with different user requests, including invalid inputs. Verified that the system continues running even when errors occur.

## What I Learned

- I learned how to implement error handling in AI agent tools.
- I learned how to make tool-calling workflows more reliable.
- I improved my understanding of exception handling using try-except blocks.
- I learned how to test AI agents with both valid and invalid user requests.
- I gained more experience building robust LLM-powered applications.

## Next Week

Improve application reliability and validation. Add additional test cases for tool execution. Improve handling of unexpected user requests. Refine the tool-calling workflow. Continue preparing the project for final testing and evaluation.
