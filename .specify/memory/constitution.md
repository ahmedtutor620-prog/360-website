<!--
SYNC IMPACT REPORT
==================
Version change: 1.0.0 → 1.1.0 (MCP servers & workflow update)
Modified principles:
  - V. Mission-Driven Development: Changed "Antigravity workflow" to "Spec-driven development"
Added sections:
  - MCP Servers (Recommended) - Tool configuration for Claude Code
Removed sections: N/A
Templates requiring updates:
  - .specify/templates/plan-template.md ✅ (compatible - no changes needed)
  - .specify/templates/spec-template.md ✅ (compatible - no changes needed)
  - .specify/templates/tasks-template.md ✅ (compatible - no changes needed)
Follow-up TODOs:
  - Configure MCP servers in Claude Code settings
  - Set up DATABASE_URL for postgres MCP server
-->

# 360 Developers Website Constitution

## Core Principles

### I. Bilingual-First

All user-facing content MUST be available in both English (EN) and Urdu (UR).

- Routes MUST be language-prefixed: `/en/...` and `/ur/...`
- English is the default language for redirects
- All database content fields MUST have `_en` and `_ur` variants
- SEO metadata (title, description, OG tags) MUST exist in both languages
- Language switcher MUST be accessible from every public page

**Rationale**: Pakistan market requires bilingual support for maximum reach.
SEO-friendly URL structure ensures search engines properly index both language versions.

### II. Lead Generation Focus

The primary goal is lead capture, NOT property transactions.

- Every public page MUST include at least one call-to-action (CTA)
- Lead forms MUST capture: name, phone (required), email (optional), message
- WhatsApp click-to-chat MUST use pre-filled messages with context
- All lead submissions MUST be saved to database AND trigger email notification
- Lead status workflow MUST follow: `new` → `contacted` → `closed`
- Analytics MUST track conversion funnel (page views → form opens → submissions)

**Rationale**: This is a developer marketing site, not a marketplace.
Success is measured by qualified leads generated, not listings managed.

### III. Security & Privacy

Single-admin authentication with no secrets in code.

- Admin login MUST use secure authentication (NextAuth or equivalent)
- All secrets MUST be stored in `.env.local` (never committed)
- Input validation MUST occur on both client and server
- Lead endpoints MUST be rate-limited to prevent abuse
- No destructive commands (rm -rf, mass deletes) in any automation
- Database queries MUST use parameterized statements (Prisma handles this)
- File uploads MUST validate type and size before storage

**Rationale**: Single admin simplifies auth but security cannot be compromised.
Lead data is business-critical and must be protected.

### IV. Mobile-First Performance

Luxury aesthetic with blazing fast performance.

- All pages MUST be server-side rendered (SSR) for SEO
- Images MUST be optimized (WebP/AVIF) and lazy-loaded
- Mobile viewport MUST be the primary design target
- Core Web Vitals targets: LCP < 2.5s, FID < 100ms, CLS < 0.1
- Accessibility basics MUST be implemented: semantic HTML, alt text, keyboard navigation, contrast ratios
- Page weight budget: < 500KB initial load (excluding images)

**Rationale**: Pakistan users often access via mobile on variable networks.
Luxury feel comes from polish and speed, not heavy assets.

### V. Mission-Driven Development

Incremental delivery with verification at each checkpoint.

- Work MUST be organized into Missions with clear acceptance criteria
- Each Mission MUST end with: lint/build pass, browser verification, artifact list
- Before running commands that change dependencies, DB, or deployment: show and explain
- Verification artifacts MUST include: terminal output summary, screenshot descriptions
- No mission is complete without documented proof of functionality

**Rationale**: Spec-driven development requires plan → implement → verify cycle.
Checkpoints ensure no regressions and provide audit trail.

### VI. Simplicity & Upgrade-Ready

Minimal viable implementation that supports future growth.

- V1 supports ONE project (building) only - no multi-project complexity
- V1 supports ONE admin user only - no role/permission complexity
- Architecture MUST allow future addition of: multiple projects, multiple admins, WhatsApp Business API
- No paid APIs required in initial implementation
- Avoid premature abstraction - implement concrete needs first
- Database schema MUST use foreign keys that support future relationships

**Rationale**: Gold features (multi-project, multi-admin) are future scope.
Current implementation must not block future upgrades but must not implement them now.

## Technical Standards

### Technology Stack (Locked)

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Framework | Next.js 14+ (App Router) | SSR, API routes, TypeScript native |
| Language | TypeScript | Type safety, better DX |
| Styling | Tailwind CSS | Utility-first, rapid UI development |
| Database | PostgreSQL | Reliable, Vercel-friendly, Prisma support |
| ORM | Prisma | Type-safe queries, migrations, seeding |
| Auth | NextAuth.js | Single-admin, session-based, secure |
| Storage | S3-compatible (local filesystem for dev) | Abstracted for future cloud migration |
| Deployment | Vercel | Zero-config Next.js hosting |

### MCP Servers (Recommended)

Configure these MCP servers in Claude Code for enhanced development workflow:

| Server | Purpose | Setup Priority |
|--------|---------|----------------|
| `@anthropic/mcp-server-filesystem` | File operations with safety controls | Required |
| `@anthropic/mcp-server-fetch` | Web fetching for API testing | Required |
| `@anthropic/mcp-server-postgres` | Direct PostgreSQL database access | Required |
| `@anthropic/mcp-server-github` | GitHub integration for issues/PRs | Recommended |
| `prisma-mcp` | Prisma schema introspection and migrations | Recommended |

**Configuration Location**: `.claude/settings.local.json` or global Claude Code settings

**Example MCP Configuration**:
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-filesystem", "."]
    },
    "fetch": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-fetch"]
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      }
    }
  }
}
```

**Rationale**: MCP servers provide type-safe, auditable tool access for common development tasks.
They reduce context switching and enable Claude Code to directly interact with project infrastructure.

### Data Models (Minimum Required)

**Project**
- Bilingual fields: title, summary, description, price_range_text, amenities
- Arrays: images (with alt text), floor_plans (with labels)
- Status enum: `available` | `sold_out` | `coming_soon`

**Lead**
- Required: name, phone
- Optional: email, message, project_id
- Source enum: `form` | `whatsapp` | `call`
- Status enum: `new` | `contacted` | `closed`

**BlogPost**
- Bilingual fields: title, excerpt, content, meta_title, meta_desc
- Cover image, published_at timestamp
- Slug for SEO-friendly URLs

### Environment Variables (Required)

```
NEXT_PUBLIC_SITE_URL=
NEXT_PUBLIC_WHATSAPP_NUMBER=
NEXT_PUBLIC_PHONE_NUMBER=
LEAD_NOTIFY_EMAIL_TO=
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
DATABASE_URL=
AUTH_SECRET=
```

## Development Workflow

### Mission Structure

Each mission MUST follow this pattern:

1. **Plan**: Review acceptance criteria, identify files to create/modify
2. **Implement**: Write code, run locally, iterate
3. **Verify**: Lint, build, browser test, document artifacts
4. **Report**: List changed files, local run instructions, proof

### Code Quality Gates

- TypeScript strict mode enabled
- ESLint with Next.js recommended rules
- Prettier for formatting consistency
- All pages must pass build without errors
- No `any` types without explicit justification

### Testing Strategy

- Manual browser verification required for each mission
- Screenshot documentation for visual features
- Console error-free operation
- Mobile responsive verification (Chrome DevTools)

### Git Workflow

- Feature branches for each mission
- Descriptive commit messages
- PR for mission completion (when applicable)

## Governance

### Constitution Authority

This constitution MUST be consulted before any architectural decision. Violations require explicit justification documented in the relevant plan.md or ADR.

### Amendment Process

1. Propose change with rationale
2. Assess impact on existing implementation
3. Update constitution with new version number
4. Document change in Sync Impact Report
5. Update dependent artifacts if needed

### Version Policy

- **MAJOR**: Breaking changes to principles or mandatory requirements
- **MINOR**: New sections, expanded guidance, non-breaking additions
- **PATCH**: Clarifications, typo fixes, formatting improvements

### Compliance Review

- Each mission plan MUST reference applicable constitution principles
- Code reviews MUST verify constitution compliance
- Deviations MUST be documented with justification

**Version**: 1.1.0 | **Ratified**: 2025-01-25 | **Last Amended**: 2026-01-30
