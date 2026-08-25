# Model Context Protocol (MCP) - Research Chatbot & Server

## Overview
This project is a comprehensive implementation of the **Model Context Protocol (MCP)**, an open standard that facilitates interoperable connections between AI applications (Hosts) and external context providers (Servers). 

In this project, we provide a fully functional **MCP Chatbot** (the client/host) capable of interacting with multiple MCP servers simultaneously. The primary server is a custom-built **Research Server** using `FastMCP` that interacts with the `arXiv` API to search, extract, and summarize academic papers. We also integrate two official MCP reference servers: a `fetch` server (for retrieving web content) and a `filesystem` server (for local file operations).

## 🎓 Certification
This project was built following the completion of the Model Context Protocol coursework.
View my certificate here: [MCP: Build Rich-Context AI Apps with Anthropic
](https://www.deeplearning.ai/accomplishments/6010d0e2-bdc6-4884-95d9-c2948a72436a?accomplishmentId=6010d0e2-bdc6-4884-95d9-c2948a72436a&usp=sharing)

## Features

### The MCP Chatbot (Host/Client)
The chatbot (`mcp_chatbot.py`) acts as the central hub. Powered by Anthropic's Claude, it:
*   **Dynamically Discovers Tools, Resources, and Prompts**: Upon connecting to the servers defined in `server_config.json`, the client issues `ListToolsRequest`, `ListResourcesRequest`, and `ListPromptsRequest` to understand the available capabilities.
*   **Manages Multiple Sessions**: Uses Python's `AsyncExitStack` to safely maintain and multiplex concurrent `stdio` connections to multiple MCP servers.
*   **Executes Interactive Commands**:
    *   `@<topic>`: Reads local resource data dynamically (e.g., `@ai_interpretability`).
    *   `@folders`: Lists all available topic folders.
    *   `/prompts`: Lists available prompt templates.
    *   `/prompt <name> <args>`: Kicks off a predefined LLM workflow (e.g., `/prompt generate_search_prompt topic=algebra num_papers=2`).

### The Research Server
Built using the high-level `FastMCP` framework (`research_server.py`), this server exposes:
*   **Tools (Executable actions)**
    *   `search_papers(topic, max_results)`: Queries arXiv for a topic, retrieves metadata, and caches it locally as JSON.
    *   `extract_info(paper_id)`: Looks up specific paper metadata from the local cache.
*   **Resources (Read-only context)**
    *   `papers://folders`: A static resource returning a list of all researched topics.
    *   `papers://{topic}`: A dynamic resource returning detailed metadata for all papers in a specified topic.
*   **Prompts (Reusable workflows)**
    *   `generate_search_prompt`: A structured multi-step prompt that instructs the LLM to search for papers, evaluate themes, and generate a comprehensive literature review.

## Architecture

The project follows the MCP Client-Server architecture:
1.  **Data Layer**: Uses JSON-RPC 2.0. The chatbot requests capabilities (Discovery), lists primitives (Tools, Prompts, Resources), and executes them based on LLM decisions.
2.  **Transport Layer**: 
    *   **STDIO**: Local execution where the client spins up the server as a subprocess (default).
    *   **SSE (Server-Sent Events)**: Remote execution mode where the server runs independently (e.g., in a Docker container) and the client connects over HTTP.

## Setup & Installation

### Prerequisites
*   Python 3.10 or higher
*   `uv` (Python package and environment manager)
*   Node.js & `npx` (Required to run the `@modelcontextprotocol/server-filesystem` reference server)
*   Anthropic API Key

### Installation
1.  **Initialize the Environment**:
    ```bash
    uv init
    uv venv
    source .venv/bin/activate  # Windows: .venv\Scripts\activate
    ```
2.  **Install Dependencies**:
    ```bash
    uv add "mcp>=1.2,<2" arxiv anthropic python-dotenv nest_asyncio
    ```
3.  **Set API Key**:
    Create a `.env` file in the project root:
    ```env
    ANTHROPIC_API_KEY=your-api-key-here
    ```

## Running the Application

### 1. Local Mode (STDIO Transport)
The standard setup connects the Chatbot to the servers locally. `mcp_chatbot.py` reads `server_config.json` and launches the servers automatically.
```bash
uv run mcp_chatbot.py
```

### 2. Remote Mode (SSE Transport / Docker)
You can run the research server independently as a remote server.
1. Update `research_server.py` to use SSE: `mcp.run(transport='sse')`.
2. Start the server:
   ```bash
   uv run research_server.py
   ```
   *Alternatively, build and run via Docker using the provided `Dockerfile`.*
3. Test using the MCP Inspector:
   ```bash
   npx @modelcontextprotocol/inspector
   ```
   Connect to the server URL (e.g., `http://localhost:8001/sse`) using the Inspector UI.

## Project Structure

```text
mcp_project/
├── mcp_chatbot.py         # The MCP host application using Anthropic and mcp.client
├── research_server.py     # The custom MCP server built with FastMCP
├── server_config.json     # Multi-server configuration (Research, Fetch, Filesystem)
├── pyproject.toml         # uv project configuration and dependencies
├── uv.lock                # Locked dependency tree
├── Dockerfile             # Container configuration for SSE deployment
├── .env                   # Environment variables (e.g., ANTHROPIC_API_KEY)
├── README.md              # Project documentation
└── papers/                # Cached research data directories (created at runtime)
    ├── ai_interpretability/
    │   └── papers_info.json
    └── llm_reasoning/
        └── papers_info.json

## ✍️ Contact 

**Anubhav Dogra**

anubhavdogra7@gmail.com

---

## 📄 License

This project is licensed under the **MIT License** — see the LICENSE file for details.
