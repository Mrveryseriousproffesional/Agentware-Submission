# Agent Architecture: Research & Study Track (Track 3)

## Overview
An autonomous research and study agent called nexus that is built for Agentware 2026. It monitors research topics and academic sources, queries live web sources, extracts key insights, builds structured reading briefs, synthesizes literature reviews, and enforces code-level prompt injection defenses.

## Architecture & Data Flow
1. **Trigger / Ingestion:** Accepts incoming literature, preprints, lecture notes, seminar transcripts, or user input topics via local files or API hooks.
2. **Parsing & Sanitization:** Strips untrusted inputs, detects anomalies, and flags corrupted data structures before ingestion.
3. **Execution Engine:** Powered by Groq (`openai/gpt-oss-20b`) and Keenable API to synthesize literature briefs.
4. **Audit Logging:** Every decision, tool call, and output is securely written to `traces/run_trace.json`.

## Tech Stack & Models
- **Language:** Python 3.13
- **LLM Provider:** Groq (`openai/gpt-oss-20b`)
- **Web Search Tool:** Keenable Search API & Clean Markdown Reader

## Permissions, Scope & Network
- **Read Permissions:** Public web sources, academic preprints, user input topics, local directory files (`tests/`, input documents), and environment variables.
- **Write Permissions:** Local audit logs (`traces/run_trace.json`), output briefs, and evaluation reports (`tests/RESULTS.md`).
- **External Network:** Groq API and Keenable API endpoints only.
- **Restricted / Scope Limits:** No destructive actions, external emails, payments, or file deletions.