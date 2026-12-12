# Fintech AI Agents

Multi-agent Python backend and orchestration layer for financial workflows, rule-based automation, and AI-assisted analysis.

## Architecture & Agent Roles

- **Router / Orchestrator Agent:** Classifies incoming requests and routes tasks to specialized financial agents.
- **Domain / Workflow Agents:** Handle scoped tasks (e.g., transaction/invoice follow-ups, risk checks, or market/portfolio workflows) using deterministic tools and structured outputs.
- **Guardrails & Auditability:** Enforces schema validation, read/write boundaries, and logging on every tool call and state transition.

## Project Structure

```text
fintech-ai-agents/
├── app/
│   ├── agents/          # Agent definitions, prompts, and routing logic
│   ├── api/             # FastAPI / web endpoints and schemas
│   ├── core/            # Config, logging, security, and auth
│   ├── db/              # Database models, migrations, and session handling
│   └── tools/           # Deterministic financial/external tool integrations
├── tests/               # Unit and integration tests
├── .env.example         # Environment variable template
└── pyproject.toml       # Dependencies and tooling config
```

## Quickstart

1. **Create and activate a virtual environment (Python 3.12+ recommended)**:
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -e ".[dev]"
   ```

3. **Configure environment variables**:
   ```bash
   cp .env.example .env
   ```
   Fill in your LLM provider keys, database URL, and external API credentials in `.env`.

4. **Run the application**:
   Run commands from the project root so imports resolve cleanly:
   ```bash
   uvicorn app.main:app --reload
   ```

## Testing & Quality Checks

```bash
pytest
ruff check .
mypy app
```

## Safety & Disclaimer

This project is for software development and workflow automation. Nothing here constitutes financial, investment, or legal advice. Never run unreviewed automated trading or fund-movement actions against live production accounts without strict human-in-the-loop approvals and test coverage.
