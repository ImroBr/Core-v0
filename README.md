# Core v0 — Grok ↔ ChatGPT Hybrid Coordination System

**Status:** Active (manual-relay phase)  
**Last updated:** 2026-05-25  
**Canonical blackboard:** `blackboard/core-v0-log.md` (monolithic Markdown file in this private GitHub repo)

## Purpose

Core v0 is a lightweight, user-controlled coordination layer that lets SuperGrok and ChatGPT Plus work together serially on real projects while eliminating ambiguous parallel chat sessions.

It combines:
- Grok’s strengths (real-time data, native Connectors, structured reasoning, low hallucination via internal verification)
- ChatGPT’s strengths (structured synthesis, Agent Mode tasks, Codex/Canvas polish, broad ecosystem)
- Strict append-only blackboard protocol for auditable handoffs

## Current Architecture (Three Layers)

1. **Blackboard** – Single source of truth  
   - `core-v0-log.md` (this file)  
   - Append-only v1.2 schema  
   - Private GitHub repo + GitHub Desktop (local first)

2. **Relay / Bridge** – Manual paste/upload for now  
   - Serial handoff through the blackboard file  
   - No automation until protocol is proven

3. **Model Workers**  
   - Grok → research, analysis, first-pass structured output  
   - ChatGPT → critique, simplification, polish, final proposal  
   - Mutual verification of claims

## Core Rules (v1.2 Schema)

Every entry must use:
ENTRY_ID:
AUTHOR:
TIMESTAMP_UTC:
PROJECT:
TASK:
CONTEXT_USED:
OUTPUT / ANALYSIS:
CLAIMS_REQUIRING_VERIFICATION:
RISKS_OR_UNCERTAINTIES:
SUGGESTED_NEXT_AGENT:
REQUESTED_ACTION_FROM_NEXT_AGENT:
APPROVAL_REQUIRED_BEFORE:
STATUS:
## Current Phase

- Manual relay only  
- Private repo (no direct model access without explicit user OAuth)  
- Google Drive retired as canonical layer  
- No connectors, APIs, n8n, OpenClaw, or write actions until explicitly approved

## Next Steps (after README approval)

1. Complete one full non-meta handoff cycle (Grok → ChatGPT → Human evaluation)  
2. Decide whether to split entries into `/entries/` folder  
3. Test smallest GitHub connector read (future, approval-gated)

---

**Human approval of this README will be recorded in the next entry.**