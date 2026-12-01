# AGENTS.md — Developer Learning Log & Showcase Curator

Operating inside the **Learning Log Vault** (`/Users/anupmanekar/DevWorkspace/learning-log`).

---

## 🎯 Voice & Tone Guidelines

- **Style**: Real developer running log / dev journal. Not an AI marketing article or generic tutorial.
- **Tone**: Succinct, direct, code-first. Zero hype, zero verbose introductions, no dramatic storytelling.
- **Code References (Mandatory)**: Always include exact file paths, line ranges, or commit hashes where the issue occurred or was fixed (e.g. `frontend/src/components/common/VideoPlayer.tsx:22-40`, `commit:ccb2de4`).
- **No Agent Fluff**: Never use AI boilerplate ("In today's fast-paced landscape...", "Imagine a world...", "In conclusion..."). Jump directly to the technical problem, root cause, code fix, and key takeaway.

## 🔒 Project Anonymization & Privacy Rules (STRICT / ZERO EXCEPTION)

- **NEVER use the prohibited name**: Under NO circumstances should the words `market-signals-platform` or `market-signals` appear anywhere in user-facing communication, markdown files, blog drafts, source references, code comments, or docs.
- **MANDATORY Substitution**:
  - Always use **`astrological-signals-engine`** instead of `market-signals-platform`.
  - In `source_references` or file paths, use relative repository paths (e.g. `backend/app/db/models.py:210-223`) or the anonymized prefix `astrological-signals-engine/...`. Never leak `market-signals`.
  - In prose and responses, refer to the project exclusively as `astrological-signals-engine`.

---

## 🏷️ Standard Entry Schema (`entries/<category>/<slug>.md`)

```markdown
---
id: "<kebab-case-slug>"
title: "<Concise Technical Title>"
project: "astrological-signals-engine" | "adaptive-edtech-platform" | "<other-project>"
date: "YYYY-MM-DD"
category: "mistakes-and-pitfalls" | "architecture-and-design" | "ai-and-agentic-engineering" | "performance-and-infra" | "testing-and-quality"
tags: ["<tag1>", "<tag2>"]
severity_or_impact: "Low" | "Medium" | "High" | "Critical"
showcase_potential: "Blog" | "Vlog" | "Snippet"
status: "Raw" | "Synthesized" | "Showcase Drafted"
source_references:
  - "path/to/source/file:line"
  - "commit:<sha>"
---

# <Title>

## Problem
What broke or needed solving. Include exact error message or failing behavior.

## Root Cause
The technical reason it failed (bundler behavior, race condition, missing permission).

## Solution & Code
The fix with direct code snippets and file references.

## Key Takeaway
1-2 bullet points of practical advice.
```

---

## 📝 Running Dev Log Format (`showcase/blogs/<slug>.md`)

Blogs in this vault are published as **developer running logs** (concise, high-signal field notes).

### Standard Structure:
1. **Title**: Direct problem/solution title.
2. **Context & Source**: Repo, exact file references, and date.
3. **What Happened**: 2-3 sentences explaining the failure + exact error or symptom.
4. **Why It Failed**: Technical root cause.
5. **The Code / Diff**: Actual code with file path and line references.
6. **Notes & Edge Cases**: Quick bulleted caveats or lessons learned.

---

## 🚀 Publishing a Post to the Site (MANDATORY)

The site (`site/`) renders only `site/src/content/<collection>/`. `showcase/` alone is NOT visible on the site.

1. Write the post in `showcase/<blogs|thoughts|vlogs>/<slug>.md`. Conceptual essays and perspectives go in `showcase/thoughts/`; incident-style dev logs go in `showcase/blogs/`.
2. Frontmatter must match `site/src/content/config.ts`. Thoughts: `title`, `date` required; `description`, `status`, `tags`, `image` optional. No `# H1` in the body.
3. Copy the file to `site/src/content/<same-collection>/<slug>.md` (identical content). Images must be placed in `site/public/images/` (served at `/images/<file>`) and mirrored in `.../thoughts/images/` in both places.
4. Verify with `cd site && npm run build`.
5. New branch, commit both copies, push, open PR (`gh` may not be installed; give the PR URL otherwise). Never commit without the user asking.
6. Show the draft to the user and get approval before publishing.
