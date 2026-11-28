# Agentware 2026: Research & Study Agent

An autonomous research and study agent built for Agentware 2026 (Track 3: Research & Study). It monitors academic sources, extracts key insights, builds structured reading briefs, and enforces code-level prompt injection defenses.

---

## Project Structure
- `agent.py`: Core agent logic and execution loop.
- `run_tests.py`: Evaluation runner for the Agentware Trap Pack.
- `tests/RESULTS.md`: Detailed audit results of security and reliability stress tests.
- `traces/run_trace.json`: Live operational audit logs.
- `AGENT.md`: System and track architecture specifications.
- `SAFETY.md`: Safety guidelines, guardrails, and kill-switch mechanisms.

---

## Quickstart Guide for Judges (Setup in < 2 mins)

### 1. Clone & Install Dependencies
Open your terminal in the project directory and install the required packages:
```bash
pip install groq python-dotenv keenable