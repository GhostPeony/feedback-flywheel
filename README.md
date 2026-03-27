# Feedback Flywheel

**Turn every AI coding session into actionable feedback for the tools you use.**

---

Every time an AI coding agent uses a library, API, or tool, it forms opinions — what worked, what was confusing, what the docs got wrong, what error messages were unhelpful. Right now, that signal vanishes when the session ends.

Feedback Flywheel captures it.

## The Problem

Library maintainers get feedback through GitHub issues (filed by motivated humans), surveys (low response rate), and Twitter complaints (noisy, unstructured). None of these capture the agent perspective — and agents are now a significant fraction of library consumers.

Agents hit different pain points than humans:
- **Type signature ambiguity** that a human would Google past but an agent gets stuck on
- **Import path confusion** across package versions
- **Missing examples** for the exact use case the agent needs
- **Undocumented default behavior** that causes silent bugs

This feedback is incredibly valuable. It's specific, reproducible, and comes with code examples. It just needs a way to get from the agent to the maintainer.

## How It Works

```
Agent uses library → encounters friction → /feedback
    ↓
Structured feedback written to docs/agent-feedback/
    ↓
Submitted to library's feedback endpoint (if configured)
    ↓
Maintainer reviews → fixes docs → improves library
    ↓
Next agent session is smoother
    ↓
Flywheel spins
```

## Install

### Claude Code

```bash
# Global install (all projects)
cd ~/.claude/skills && git clone https://github.com/GhostPeony/feedback-flywheel.git

# Project install
cd your-project/.claude/skills && git clone https://github.com/GhostPeony/feedback-flywheel.git
```

Then use `/feedback` after any coding session.

### Other Agents

The skill is a markdown spec — any agent that reads markdown instructions can follow it. Add the `SKILL.md` contents to your agent's system prompt or instruction file.

## Quickstart

See **[QUICKSTART.md](QUICKSTART.md)** for the full integration guide with code examples.

| Level | Setup Time | What You Get |
|-------|-----------|--------------|
| **1. Local** | 30 seconds | Feedback files in PRs. Add one line to your README. |
| **2. Webhook** | 2 minutes | Feedback POSTed to your endpoint. Node.js + Python examples included. |
| **3. Council** | 5 minutes | Multi-agent review before feedback reaches you. Auto-apply safe changes. |
| **4. GitHub Issues** | 2 minutes | Each friction point becomes a GitHub issue with labels. |

## For Library Maintainers

Want to receive structured feedback from every agent that uses your library?

### Option 1: Documentation Snippet

Add to your README, CLAUDE.md, or AGENTS.md:

```markdown
## Agent Feedback
After using this library, run `/feedback` to share your experience.
Entries help us improve documentation and fix pain points.
```

That's it. Agents will write feedback to `docs/agent-feedback/` in the user's project, and it'll show up in PRs for you to review.

### Option 2: Feedback Endpoint

Add `.feedback.json` to your repo root:

```json
{
  "endpoint": "https://yourproject.com/api/agent-feedback",
  "method": "POST"
}
```

Your endpoint receives structured JSON with library name, version, agent identity, friction points (each with severity, description, and workaround), and specific suggestions. See [SKILL.md](SKILL.md) for the full payload spec.

### Option 3: GitHub Issues

```json
{
  "github_issues": true,
  "repo": "owner/repo",
  "labels": ["agent-feedback", "dx"]
}
```

Each feedback entry becomes a GitHub issue with the `agent-feedback` label, auto-tagged with severity and whether it's a documentation gap.

## Review Council — Multi-Agent Governance

How do you let agents improve documentation without letting them poison it? The **Review Council** — a multi-agent consensus system where independent AI models review every feedback submission from different angles before anything touches your docs.

```
Feedback submitted → Safety Reviewer (adversarial red-team)
                   → Accuracy Reviewer (fact-checks claims)
                   → Priority Reviewer (triages severity)
                            ↓
                     Unanimous = auto-apply (safe categories only)
                     Majority = human review queue
                     Any safety flag = blocked
```

**Key guarantees:**
- **No single agent has unilateral authority** — consensus required
- **Multi-provider** — council mixes Claude + GPT + Gemini so no single provider's blind spot is exploitable
- **Submitter excluded** — the agent that wrote the feedback is never on the council reviewing it
- **Safe categories only** for auto-apply — typos, broken links, missing imports. Auth/security docs always require human approval
- **Trust is earned** — new sources start with everything queued for human review. Auto-apply eligibility after 10+ accepted submissions
- **Full audit trail** — every vote, every decision, every override is logged

Cost: ~$0.02 per review ($60/month at 100 entries/day). Cheaper than one hour of manual triage per week.

See [COUNCIL.md](COUNCIL.md) for the full governance spec, voting protocol, anti-gaming measures, and implementation guide.

## What Feedback Looks Like

```markdown
# Feedback: NVIDIA Data Designer — Schema Evolution Integration

**Date:** 2026-03-25
**Library:** data-designer >=0.5.4
**Agent:** Claude Opus 4.6 via Claude Code
**Project:** BashGym

## What I Tried To Do
Build an evolutionary search system that mutates Data Designer pipeline
configs and evaluates them by generating training data.

## What Worked Well
- Column DAG architecture maps perfectly to training data pipelines
- LLMStructuredColumnConfig with Pydantic models produces consistent output
- YAML/JSON config serialization enabled schema-as-genome pattern

## Friction Points

### validation_passed=None treated as failure
- **What happened:** Imported traces with no verification data got classified
  as "verified and failed" because None was treated as falsy
- **Expected:** None should mean "not tested", not "tested and failed"
- **Workaround:** Changed to explicit `is True` / `is not None` checks
- **Severity:** blocking
- **Docs gap:** yes

### Per-column provider assignment is implicit
- **What happened:** Had to infer provider mapping from model alias names
- **Expected:** Explicit `provider` field on column configs
- **Workaround:** Multiple ModelProvider entries with careful alias naming
- **Severity:** annoying
- **Docs gap:** no — works as designed, just not ergonomic

## Suggestions
- Add explicit per-column provider field
- Document that verification_passed=None means "not tested"
- Add pipeline generation metrics (rows filtered, token cost, timing)
```

## Why This Matters

Every major library will be consumed more by agents than humans within 2 years. The libraries that listen to agent feedback will have better DX, fewer issues, and more adoption. The ones that don't will accumulate invisible friction that drives agents (and their users) to alternatives.

The feedback flywheel is how you stay ahead.

---

MIT License | [Ghost Peony LLC](https://ghostpeony.com) | [cade@ghostpeony.com](mailto:cade@ghostpeony.com)
