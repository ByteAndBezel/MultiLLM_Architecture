## Summary

<!-- Describe what this PR changes and why. Link any related issue (e.g., Closes #12). -->

## Affected Architecture Layers

- [ ] **Core Routing / Governance** (`core/router.py`, `hitl_gate.py`, `redactor.py`)
- [ ] **Claude Orchestrator Adapter** (`providers/claude.py`)
- [ ] **Gemini Reasoning Adapter** (`providers/gemini.py`)
- [ ] **Proton Lumo Confidential Adapter** (`providers/proton_lumo.py`)
- [ ] **Local Inference Bridge** (`providers/local_openai.py`)
- [ ] **MCP Servers & Tool Adapters** (`mcp_adapters/`, `config/`)
- [ ] **CI / Documentation / Configuration**

## Security, Privacy & HITL Checklist

- [ ] **Zero Secrets Committed:** Verified no API keys, `.env` values, tokens, or personal identifiers appear in code, tests, or commit history.
- [ ] **Config Parity:** Any new environment variables are documented in `.env.example` with safe dummy placeholders.
- [ ] **Privacy Tier Compliance:** Confidential payloads route exclusively to Proton Lumo or Local Inference, or pass `redactor.py` prior to external cloud dispatch.
- [ ] **HITL & Sandbox Enforcement:** Any new or modified MCP tool explicitly declares its read vs. mutating scope, triggers `hitl_gate.py` on state changes, and respects `MCP_WORKSPACE_ROOT` path jailing.

## Verification & Testing

<!-- Describe how you tested these changes (unit tests, mock providers, live API smoke tests). -->

- [ ] Unit / security tests pass locally (`pytest`)
- [ ] Verified fallback behavior when an upstream provider times out or rejects a call
