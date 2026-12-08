[גרסה בעברית](./README.md)

# `.weva/` — Modular Team Playbooks

This folder contains the role definitions and experience profiles that guide project teams in **Weva** (*It's about people — We are the people, We are the value*).

The workflow follows a **BYOAI (Bring Your Own AI)** approach: each team member uses their preferred AI tool (free web chat tiers or IDE assistants) without paid subscriptions or external server dependencies.

---

## How to Use Your Role

### Option A: Web Chat (Gemini, Claude, ChatGPT — Free or Pro)
1. Open a new session in your preferred AI chat (or use the shared **Weva Gem** link provided by your Team Lead).
2. Upload or paste the relevant role file from `.weva/roles/` at the start of your conversation (optionally paired with your matching profile from `.weva/profiles/`).
3. Paste your task ticket, code snippet, or `git diff` and start working.

### Option B: IDE Agent (Antigravity, VS Code, Cursor, Claude Code)
Reference the files directly in your prompt (e.g., `@.weva/roles/solo-senior.md` alongside `@.weva/profiles/junior.md`) together with your task description.

---

## Core Roles (`.weva/roles/`)

| Role File | Who Uses It | Purpose |
| :--- | :--- | :--- |
| `roles/pm-spec.md` | Team Lead / PM | Turns a feature idea into a thin MVP spec, layered milestones, and conflict-free file ownership. |
| `roles/solo-senior.md` | Developers | Guides implementation via `TODO` skeletons (Practice Mode) or Reverse Engineering (Learning Mode), followed by strict code review. |
| `roles/pr-reviewer.md` | Peer Reviewers | Audits a PR diff, generates a 3-step local verification checklist, and drafts 1 genuine review question for GitHub. |

---

## Skill-Level Profiles (`.weva/profiles/`)

Pair any role in `.weva/roles/` with your matching experience profile in `.weva/profiles/`:
* **`junior.md`:** Defaults to Learning Mode, explains the "why" before syntax, enforces micro-steps, and blocks full copy-paste code dumps.
* **`mid.md`:** Defaults to Practice Mode with focus on clean separation of concerns, error handling, and query efficiency.
* **`senior.md`:** AgentOps orchestrator mode — presents architectural trade-offs and runs adversarial security/performance reviews.

---

## Free & Safe AI Usage (No Paid API Keys Required)

* **Zero Lock-In:** All playbooks work smoothly on free web tiers (Gemini, Claude, ChatGPT) as well as standard IDE assistants.
* **Avoid Pay-As-You-Go API Keys:** Team members should NOT connect personal billed API keys (Anthropic/OpenAI API) into autonomous loop extensions that scan the codebase repeatedly. Use standard chat interfaces or included IDE quotas, and keep each session focused on one file and one micro-task.

---

## Adding Custom Team Roles

Teams can extend their workflow at any time by adding a new Markdown file under `.weva/roles/` (e.g., `security-auditor.md`, `ui-reviewer.md`, or `documap-mapper.md`) and committing it to the repository.