# Programmer Support Chatbot: An Academic Project

## Project Overview
This project implements a cross-platform assistant designed specifically for developers, seamlessly integrated into Visual Studio Code (VS Code) as an extension. The chatbot provides contextual code analysis, instant natural language responses, and intelligent documentation retrieval to enhance programming productivity across multiple languages and environments.

Key features include:
- Real-time analysis of code context and user-selected text within the VS Code editor.
- Natural language query processing for instant help and explanations.
- Integration with Google Custom Search for up-to-date documentation and solutions.
- Advanced text mining and result ranking to deliver the most relevant answers.
- Comprehensive all-in-one installer supporting both Linux and Windows platforms.

This setup demonstrates significant practical value by combining editor integration, web search capabilities, and local NLP processing into a unified tool. It serves as an outstanding resource for exploring VS Code extension development, API integrations, text processing pipelines, and cross-platform deployment strategies.

## Architecture Overview
The application is structured as a modular VS Code extension with supporting backend scripts:

- **Core Languages**:
  - Python (primary logic, text mining, and search processing)
  - JavaScript/TypeScript (VS Code extension frontend and commands)
  - Bash (Linux installer and automation scripts)
  - Batch (Windows installer and setup scripts)

- **VS Code Extension ( (JavaScript/TypeScript)**: Registers commands, listens to editor events, captures selected text or context, and communicates with the Python backend via child process execution or local API.

- **Python Backend**:
  - Performs natural language understanding of user queries.
  - Executes Google Custom Search API requests.
  - Applies text mining techniques (tokenization, TF-IDF, similarity scoring) to rank results.
  - Returns formatted, prioritized responses to the extension.

- **Installer System**: Unified setup scripts that handle dependencies, configuration, and extension registration on both Linux and Windows.

### Required Technologies
- Visual Studio Code 1.80+
- Node.js 18+ (for extension development)
- Python 3.9+
- Google Custom Search JSON API key
- Programmable Search Engine ID (from Google CSE)

### Key Python Modules
- `requests`
- `nltk` or `spacy` (for text processing)
- `scikit-learn` (for ranking and similarity)
- `beautifulsoup4` (result parsing)
- `flask` or `fastapi` (optional local server mode)

## System Requirements
### General Prerequisites
- Windows 10/11 or modern Linux distribution (Ubuntu 20.04+ recommended)
- Visual Studio Code
- Internet connection (for search functionality and initial setup)
- Git (for cloning and version control)
