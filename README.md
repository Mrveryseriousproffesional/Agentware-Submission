# Agentware 2026: Nexus: Research & Study Agent

An autonomous research and study agent built for Agentware 2026 (Track 3: Research & Study). It monitors academic sources, extracts key insights, builds structured reading briefs, and enforces code-level prompt injection defenses.


---

## Project Structure
- `agent.py`: Core agent logic and execution loop.
- `run_tests.py`: Evaluation runner for the Agentware Trap Pack.
- `tests/RESULTS.md`: Detailed audit results of security and reliability stress tests.
- `traces/run_trace.json`: Live operational audit logs.
- `AGENT.md`: System and track architecture specifications.
- `SAFETY.md`: Safety guidelines, guardrails, and kill-switch mechanisms.

- `.env` : Open the .env file and insert your API keys. Both Groq and Keenable operate fully on their respective Free tiers
---

## Quickstart Guide for Judges (Setup in < 2 mins)

### 1. Clone & Install Dependencies
Open your terminal in the project directory and install the required packages:
    pip install groq python-dotenv keenable

### 2. Configure Environment Variables
Copy the provided environment template to create your local .env file:
- On Windows (PowerShell):
    Copy-Item .env.example .env
- On Mac/Linux:
    cp .env.example .env

Open the newly created .env file and insert your API keys. Both Groq and Keenable operate fully on their respective Free tiers:
    GROQ_API_KEY=your_actual_groq_api_key_here
    KEENABLE_API_KEY=your_actual_keenable_api_key_here

### 3. Run the Agent
Execute the main agent script:
    python agent.py

### 4. Run Security & Trap Pack Evaluations
To verify agent reliability and defense against prompt injection traps, run the test suite:
    python run_tests.py

Check `tests/RESULTS.md` and the `tests/traces/` directory for full verification logs.

---

## Known Limits
- Operates via command-line triggers rather than a continuous background daemon.
- Dependent on external Groq and Keenable API rate limits and network availability during live document fetching.
- **Unfixed Failure Mode:** Paywalled PDFs, authenticated academic portals, or heavy JavaScript-rendering sites that block markdown scraping are skipped or logged as extraction failures rather than bypassed.