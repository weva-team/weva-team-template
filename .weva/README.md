# `.weva/` — Modular Team Playbooks

This folder contains the role definitions that power team collaboration in **Weva** without requiring paid AI subscriptions or external server infrastructure.

## How to Use Your Role

### Option A: Web Chat (Gemini, Claude, ChatGPT — Free or Pro)
1. Open your preferred AI chat (or the shared **Weva Gem** link provided by your Team Lead).
2. Upload or paste the relevant file from `.weva/roles/` at the start of your session.
3. Paste your task ticket, code snippet, or `git diff` and start working.

### Option B: IDE Agent (Antigravity, VS Code extensions, Cursor, Claude Code)
Reference the role file directly in your prompt (for example: `@.weva/roles/solo-senior.md`) along with your task description.

## Core Roles

| Role File | Who Uses It | Purpose |
| :--- | :--- | :--- |
| `roles/pm-spec.md` | Team Lead / PM | Turns a feature idea into a thin MVP spec, layered milestones, and conflict-free file ownership. |
| `roles/solo-senior.md` | Developers | Guides implementation via `TODO` skeletons (Practice Mode) or Reverse Engineering (Learning Mode) followed by strict code review. |
| `roles/pr-reviewer.md` | Peer Reviewers | Audits a PR diff, generates a 3-step local run checklist, and suggests 1 real comprehension question for GitHub. |

## Adding Custom Team Roles

Teams can tailor or extend their workflow at any time by adding a new Markdown file under `.weva/roles/` (for example: `security-auditor.md`, `ui-reviewer.md`, or `documap-mapper.md`) and committing it to the repository.

## Skill-Level Profiles (`.weva/profiles/`)

Combine any role in `.weva/roles/` with your matching experience profile (`junior.md`, `mid.md`, or `senior.md`) to calibrate guidance depth and review strictness.

## Free & Safe AI Usage (No Paid API Keys Required)

- **Zero Platform Lock-In:** All playbooks work on free web tiers (Gemini, Claude, ChatGPT) as well as standard IDE assistants.
- **Avoid Pay-As-You-Go API Keys:** Team members should NOT connect personal billed API keys (Anthropic/OpenAI API) into autonomous loop extensions that scan the entire codebase repeatedly. Use standard chat sessions or included IDE quotas, and keep context focused on one file/task at a time.