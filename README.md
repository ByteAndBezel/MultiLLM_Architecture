# MultiLLM-Architecture

Multi-LLM orchestration architecture leveraging **Claude** as the primary orchestrator alongside **Google Gemini**, local inference backends (e.g., Lemonade), and **Model Context Protocol (MCP)** integrations.

## Architecture Overview

- **Orchestrator:** Claude (task decomposition, routing, review, and tool coordination)
- **Cloud Models:** Google Gemini (parallel reasoning, multimodal analysis, synthesis)
- **Local Inference:** Local LLM backend support (e.g., Lemonade / NPU & GPU acceleration)
- **Tooling & Context:** Model Context Protocol (MCP) servers for structured tool execution and shared state

## Project Structure

```text
MultiLLM-Architecture/
├── src/                # Core orchestration and routing logic (app.js, etc.)
├── tests/              # Automated test suite
├── dist/               # Build output (gitignored)
├── .env.example        # Environment variable template
├── .gitignore
├── LICENSE
└── README.md
