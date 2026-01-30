---
id: 001
title: Initial Constitution Ratification
stage: constitution
date: 2025-01-25
surface: agent
model: claude-opus-4-5-20251101
feature: none
branch: master
user: Ali
command: /sp.constitution
labels: ["constitution", "project-setup", "real-estate", "bilingual"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
  - N/A (constitution document, no code tests)
---

## Prompt

# MASTER BUILD PROMPT — Real Estate Developer Website (Pakistan)
# Tooling: Claude Code + Spec Kit Plus workflow
# Execution environment: Google Antigravity (use missions, multi-agent verification across editor/terminal/browser)

You are building a production-grade website for a REAL ESTATE DEVELOPER in Pakistan.
Market coverage: all Pakistan.
Goal: lead generation (NOT a marketplace).
Initial inventory: ONE building (mixed: commercial + residential flats).
Sale only (no rent).
Admin users: ONE (single admin).
Must be bilingual: English + Urdu (SEO-friendly).

## 0) How you must work (Antigravity Mission Rules)
Antigravity allows agents to plan/execute/verify across editor + terminal + browser.
Work in missions with checkpoints and verification artifacts. (plan -> implement -> verify)
At the end of each mission, output:
- What changed (files/dirs)
- How to run/verify locally (Windows)
- Proof: terminal outputs summary + browser screenshots list (paths or descriptions)

Safety / guardrails:
- No destructive commands. Never run rm -rf, mass deletes, or "cleanup" that removes user data.
- Before any command that changes dependencies, DB migrations, or deployment settings, show the command and explain why.
- Never print secrets. Put them in .env.local and reference by variable name.
- Validate inputs and rate-limit lead endpoints.

## 1) Product Constitution (Locked Requirements)
### 1.1 Public pages (Luxury + Corporate vibe)
1) Home - Premium hero section + CTA, Project highlight, Trust signals, CTAs
2) Project page (single building overview)
3) Project detail page - Gallery, Overview (EN/UR), Unit types, Amenities, Floor plans, Location, Pricing range, Inquiry form + WhatsApp/Call CTAs
4) About developer
5) Blog (SEO) - Blog index + category/tags optional, Blog detail pages
6) Contact - Form + phone + WhatsApp + address

### 1.2 Lead capture (MANDATORY)
- Save lead to database
- Send email notification to Gmail inbox (SMTP or provider; config via env)
- WhatsApp click-to-chat button with pre-filled message
- Leads in admin dashboard with status: new / contacted / closed

### 1.3 Admin (MANDATORY)
Single-admin secure login with dashboard for: Project content (EN/UR), Images/floor plans, Blog posts (EN/UR), Leads management

### 1.4 Bilingual + SEO (NON-NEGOTIABLE)
Languages: English + Urdu with /en/... and /ur/... routes
SEO: SSR pages, Clean URLs, Meta tags, Sitemap/robots.txt, Schema markup

### 1.5 Styling & UX
Luxury + corporate look, Mobile-first, Accessibility basics, Fast images

## 2) Tech Decisions
Next.js (App Router) + TypeScript, Tailwind CSS, Postgres + Prisma, NextAuth, S3-compatible storage, Vercel-friendly

## 7) MISSION PLAN
- Mission 1: Scaffold + DB + Seed + Base Layout
- Mission 2: Public Website Pages (Bilingual SSR)
- Mission 3: Lead Capture + Notifications
- Mission 4: Admin Dashboard
- Mission 5: SEO/Performance Hardening
- Mission 6: Deployment Runbook

## Response snapshot

Created the 360 Developers Website Constitution (v1.0.0) with 6 core principles:

1. **Bilingual-First**: EN/UR mandatory with language-prefixed routes
2. **Lead Generation Focus**: All features serve lead capture goal
3. **Security & Privacy**: Single-admin auth, no secrets in code, rate limiting
4. **Mobile-First Performance**: SSR, optimized images, Core Web Vitals targets
5. **Mission-Driven Development**: Plan → Implement → Verify cycle
6. **Simplicity & Upgrade-Ready**: V1 minimal, architecture supports future Gold features

Additional sections include:
- Technical Standards (locked tech stack, data models, env vars)
- Development Workflow (mission structure, code quality gates, testing strategy)
- Governance (authority, amendment process, version policy)

## Outcome

- ✅ Impact: Constitution established as authoritative source for all architectural decisions
- 🧪 Tests: N/A (documentation artifact)
- 📁 Files: .specify/memory/constitution.md created
- 🔁 Next prompts: /sp.specify for Mission 1 specification, then /sp.plan
- 🧠 Reflection: Successfully derived 6 testable principles from master build prompt requirements

## Evaluation notes (flywheel)

- Failure modes observed: None - requirements were well-specified
- Graders run and results (PASS/FAIL): Manual review PASS
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Validate constitution principles during Mission 1 implementation
