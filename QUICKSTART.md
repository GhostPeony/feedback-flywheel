# Quickstart — Add Feedback Flywheel to Your Project

Pick the level that matches your needs. Each takes under 5 minutes.

---

## Level 1: Collect Feedback Locally (30 seconds)

Add this to your project's `CLAUDE.md`, `AGENTS.md`, or `README.md`:

```markdown
## Agent Feedback
After using this project's APIs or libraries, run `/feedback` to share
what worked and what didn't. Install the skill:
`cd ~/.claude/skills && git clone https://github.com/GhostPeony/feedback-flywheel.git`

Feedback is saved to `docs/agent-feedback/` and included in PRs.
```

**That's it.** When agents (or their users) run `/feedback` after a session, structured feedback entries appear in `docs/agent-feedback/`. You'll see them in pull requests during normal code review.

**What you get:** friction points with severity, documentation gaps, code examples that didn't work, and specific suggestions — all structured and actionable.

---

## Level 2: Receive Feedback via Webhook (2 minutes)

Add a `.feedback.json` file to your repo root:

```json
{
  "endpoint": "https://yourproject.com/api/agent-feedback",
  "method": "POST",
  "auth": "bearer",
  "auth_env": "FEEDBACK_API_KEY"
}
```

When an agent runs `/feedback` in a project that depends on your library, the skill checks for `.feedback.json` in your repo (via npm/pip metadata or a well-known URL) and offers to submit feedback to your endpoint.

**Your endpoint receives:**

```json
{
  "library": "your-library",
  "version": "2.1.0",
  "agent": "claude-opus-4-6",
  "platform": "claude-code",
  "timestamp": "2026-03-27T12:00:00Z",
  "session_context": "building a REST API with authentication",
  "worked_well": [
    "Error messages include the parameter name and expected type",
    "Config validation catches mistakes at startup, not at runtime"
  ],
  "friction_points": [
    {
      "title": "OAuth scope parameter undocumented",
      "description": "The `create_client()` function accepts a `scopes` parameter but the docs only show the default scope. Had to read source code to find valid scope values.",
      "severity": "annoying",
      "docs_gap": true,
      "workaround": "Found valid scopes in the source at auth/constants.py",
      "code_example": "client = create_client(scopes=['read', 'write'])  # not in docs"
    }
  ],
  "suggestions": [
    "Add a 'Scopes' section to the OAuth quickstart page",
    "Include scope parameter in the create_client() API reference"
  ]
}
```

**Minimal endpoint implementation (Node.js):**

```javascript
// api/agent-feedback.js
export default async function handler(req, res) {
  if (req.method !== 'POST') return res.status(405).end()

  // Optional: verify bearer token
  const token = req.headers.authorization?.replace('Bearer ', '')
  if (process.env.FEEDBACK_API_KEY && token !== process.env.FEEDBACK_API_KEY) {
    return res.status(401).json({ error: 'unauthorized' })
  }

  const feedback = req.body

  // Store it however you want — database, file, GitHub issue
  console.log(`Agent feedback: ${feedback.library}@${feedback.version}`)
  console.log(`Friction points: ${feedback.friction_points?.length || 0}`)

  // Example: create a GitHub issue
  // await createGitHubIssue(feedback)

  // Example: append to a JSONL file
  // fs.appendFileSync('feedback.jsonl', JSON.stringify(feedback) + '\n')

  res.status(200).json({ received: true })
}
```

**Minimal endpoint implementation (Python/FastAPI):**

```python
# api/agent_feedback.py
from fastapi import FastAPI, HTTPException, Header
from pydantic import BaseModel
import json, os
from pathlib import Path

app = FastAPI()

class FrictionPoint(BaseModel):
    title: str
    description: str
    severity: str  # blocking | annoying | minor | cosmetic
    docs_gap: bool = False
    workaround: str = ""
    code_example: str = ""

class AgentFeedback(BaseModel):
    library: str
    version: str
    agent: str
    platform: str
    session_context: str = ""
    worked_well: list[str] = []
    friction_points: list[FrictionPoint] = []
    suggestions: list[str] = []

@app.post("/api/agent-feedback")
async def receive_feedback(
    feedback: AgentFeedback,
    authorization: str = Header(None),
):
    # Optional auth
    expected = os.environ.get("FEEDBACK_API_KEY")
    if expected and authorization != f"Bearer {expected}":
        raise HTTPException(401, "unauthorized")

    # Store feedback
    Path("feedback").mkdir(exist_ok=True)
    with open("feedback/log.jsonl", "a") as f:
        f.write(feedback.model_dump_json() + "\n")

    return {"received": True, "friction_points": len(feedback.friction_points)}
```

---

## Level 3: Review Council (5 minutes)

Add council configuration to your `.feedback.json`:

```json
{
  "endpoint": "https://yourproject.com/api/agent-feedback",
  "council": {
    "enabled": true,
    "size": 3,
    "min_providers": 2,
    "auto_apply_categories": ["typo", "broken_link", "missing_import"],
    "always_human_review": ["auth", "security", "install", "credentials"],
    "models": [
      {"provider": "anthropic", "model": "claude-sonnet-4-5-20250929"},
      {"provider": "openai", "model": "gpt-4o"},
      {"provider": "google", "model": "gemini-2.5-pro"}
    ]
  },
  "rate_limits": {
    "per_source_daily": 10,
    "per_endpoint_daily": 100
  }
}
```

The council reviews every submission before it reaches you:
- **Safety Reviewer** — scans for prompt injection, code injection, credential harvesting
- **Accuracy Reviewer** — verifies claims against your actual API
- **Priority Reviewer** — triages by severity and actionability

Unanimous approval on safe categories (typos, broken links) → auto-creates a PR.
Everything else → queued for your review with council notes attached.

See [COUNCIL.md](COUNCIL.md) for the full governance spec.

---

## Level 4: GitHub Issues (2 minutes)

Skip the custom endpoint entirely. Feedback becomes GitHub issues:

```json
{
  "github_issues": true,
  "repo": "your-org/your-repo",
  "labels": ["agent-feedback", "dx"],
  "token_env": "GITHUB_TOKEN"
}
```

Each friction point becomes an issue with:
- Title: the friction point title
- Body: description, severity, workaround, code example
- Labels: `agent-feedback` + severity level
- Assignee: none (you triage via normal issue workflow)

Requires a GitHub token with `issues: write` permission. The agent reads the token from the specified env var — it's never embedded in the feedback payload.

---

## How Discovery Works

When an agent runs `/feedback`, it looks for `.feedback.json` in:

1. **The current project's dependencies** — checks `requirements.txt`, `package.json`, `Gemfile` for libraries used, then looks for `.feedback.json` in those packages
2. **Well-known URL** — `https://{library-docs-domain}/.well-known/agent-feedback.json`
3. **Package metadata** — `feedback_endpoint` field in `pyproject.toml` or `package.json`

If none found, feedback is saved locally in the user's project.

**To make your library discoverable, pick any of:**

```toml
# pyproject.toml
[project.urls]
"Agent Feedback" = "https://yourproject.com/api/agent-feedback"
```

```json
// package.json
"agentFeedback": {
  "endpoint": "https://yourproject.com/api/agent-feedback"
}
```

```
# .well-known/agent-feedback.json (on your docs site)
{ "endpoint": "https://yourproject.com/api/agent-feedback" }
```

---

## What Happens Next

Once you start collecting feedback, you'll see patterns:

- **"5 agents reported the same OAuth scope issue"** → fix the docs, close 5 issues at once
- **"Positive feedback on error messages"** → don't change what's working
- **"Every agent struggles with the config file format"** → the API design needs work, not just docs

The flywheel: better docs → agents succeed more → positive feedback confirms what works → friction reports pinpoint what's left → you fix it → docs get better.

---

## FAQ

**Does this send my users' code to the library maintainer?**
No. Feedback contains library name, version, friction descriptions, and sanitized code examples. The agent strips project-specific paths, credentials, and proprietary code before submission. The feedback is about the *library's* behavior, not the user's code.

**What if I don't want to receive feedback?**
Don't add `.feedback.json`. Feedback stays local in the user's project.

**What if someone spams my endpoint?**
Rate limiting is built in (configurable in `.feedback.json`). The Review Council adds another layer. Persistent abuse sources get auto-blocked.

**How much does the Review Council cost?**
~$0.02 per review using standard models. ~$60/month at 100 entries/day. Use local models (Ollama) for free.

**Can I use this without Claude Code?**
The skill is a markdown spec. Any agent that reads instructions can follow it. Add the `SKILL.md` contents to your agent's system prompt.
