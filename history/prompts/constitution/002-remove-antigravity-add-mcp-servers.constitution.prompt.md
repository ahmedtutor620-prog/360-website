---
id: 002
title: Remove Antigravity Reference and Add MCP Servers
stage: constitution
date: 2026-01-30
surface: agent
model: claude-opus-4-5-20251101
feature: none
branch: master
user: Ali
command: direct-request
labels: ["constitution", "mcp-servers", "workflow"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
  - N/A (documentation update)
---

## Prompt

in the constituion we wont be developing the website using anti gravity so please chnage it accordingly. See any relevant MCP servers that we will need to setup and include that in the constitution

## Response snapshot

Updated the constitution with two changes:

1. **Replaced "Antigravity workflow" with "Spec-driven development"** in Section V (Mission-Driven Development) rationale.

2. **Added new "MCP Servers (Recommended)" section** under Technical Standards with:
   - Table of 5 recommended MCP servers (filesystem, fetch, postgres, github, prisma-mcp)
   - Configuration location guidance
   - Example JSON configuration for Claude Code settings
   - Rationale for using MCP servers

Version bumped from 1.0.0 to 1.1.0.

## Outcome

- Impact: Constitution updated with correct workflow terminology and MCP server guidance
- Tests: N/A (documentation)
- Files: 1 modified (.specify/memory/constitution.md)
- Next prompts: Configure MCP servers in Claude Code settings, set up DATABASE_URL
- Reflection: MCP servers will enhance development workflow by providing type-safe tool access

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
