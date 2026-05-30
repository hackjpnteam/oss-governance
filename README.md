# OSS - AI Team Control Tower for Claude Code

OSS is a Claude Code slash command that helps a team use AI agents safely.

It does not build your app. It watches the work around your app.

In plain words:

> `/oss` is the control tower for your AI team.

If `/dev` builds, `/ad` runs ads, and `/contract` prepares contracts, `/oss` checks whether those actions are safe, need approval, or should be stopped.

---

## What Problem Does This Solve?

When several people use Claude Code, Codex, and custom AI skills at the same time, work gets fast but hard to control.

Common problems:

- Someone deploys to production before review.
- An AI agent changes DNS without enough context.
- Ads are turned on before budget approval.
- Contract text is sent before a human checks the price.
- Customer data is copied into the wrong tool.
- Nobody remembers why a decision was made.

`/oss` creates a simple governance layer so the team can move fast without losing control.

---

## What Can `/oss` Do?

### 1. List Your AI Agents

It creates an inventory of:

- Claude Code agents
- Claude Code skills
- Slash commands such as `/dev`, `/ad`, `/finance`
- Codex skills
- Temporary subagents created during work

Output file:

```text
.ai-os/agent-registry.md
```

### 2. Decide What AI Can Do Automatically

It separates actions into:

- OK to run automatically
- Must ask a human first
- Never allowed

Output file:

```text
.ai-os/authority-matrix.md
```

### 3. Add Approval Gates

It defines approval gates for risky actions:

- Production deploy
- GitHub push
- DNS changes
- Domain purchase
- Ads activation
- Contract sending
- Billing or purchase actions
- Data deletion
- Secret or API key changes
- Customer data transfer

Output file:

```text
.ai-os/review-gates.md
```

### 4. Keep a Decision Log

It records important decisions:

- What was approved
- What was rejected
- Why the decision was made
- Who or what agent was involved
- What should be improved next time

Output file:

```text
.ai-os/decision-ledger.md
```

### 5. Show a Control Tower View

It gives the team a one-page status view:

- Active AI agents
- High-risk agents
- Open approval items
- Recent decisions
- Top risks
- Next actions

Output file:

```text
.ai-os/control-tower.md
```

### 6. Watch for Risky Work

`/oss on` prepares a local watcher script.

The watcher can monitor Git changes and AI logs, then write alerts when risky actions appear.

Output files:

```text
.ai-os/os-daemon.py
.ai-os/watch-rules.json
.ai-os/alerts.md
```

Important: the watcher warns and records. It does not physically stop another terminal by itself.

---

## Install

Clone this repository, then copy the command into your Claude Code commands folder.

```bash
mkdir -p ~/.claude/commands
cp commands/oss.md ~/.claude/commands/oss.md
```

Restart Claude Code if the command does not appear immediately.

---

## Basic Usage

Run this inside the project you want to manage.

```text
/oss
```

This creates the `.ai-os/` folder and the first governance documents.

---

## Command Cheat Sheet

```text
/oss
```

Create or update the AI control tower documents.

```text
/oss on
```

Prepare the watcher files for ongoing monitoring.

```text
/oss off
```

Show how to stop the watcher.

```text
/oss status
```

Show the current AI team status.

```text
/oss gate
```

Check whether the next action needs human approval.

```text
/oss log
```

Record an important decision.

```text
/oss alerts
```

Show risky actions detected by the watcher.

```text
/oss audit
```

Compare the actual AI setup with the governance documents and find gaps.

---

## Recommended Team Workflow

Use `/oss` when the work can affect money, customers, production, or company reputation.

Example flow:

```text
/dev Build the landing page
```

Then before production:

```text
/oss gate
```

After approval:

```text
/oss log
```

For ads:

```text
/ad Create the Meta ad campaign in PAUSED status
/oss gate
```

For contracts:

```text
/contract Create the contract page
/oss gate
```

For ongoing monitoring:

```text
/oss on
```

Then start the watcher in another terminal:

```bash
python3 .ai-os/os-daemon.py
```

---

## Multiple Terminals

If several people or agents are working at the same time:

```text
Terminal 1: Claude Code /dev
Terminal 2: Codex
Terminal 3: Claude Code /qa
Terminal 4: python3 .ai-os/os-daemon.py
Terminal 5: Claude Code /oss alerts
```

`/oss` can collect alerts and status in `.ai-os/`.

It does not force-stop every terminal. For hard blocking, add Git hooks or wrapper scripts around commands such as `git push`, `vercel --prod`, and `firebase deploy`.

---

## When Should You Use `/oss gate`?

Use it before:

- Deploying to production
- Pushing to GitHub
- Changing DNS
- Buying a domain
- Turning ads ACTIVE
- Sending a contract
- Sending customer or financial data to another tool
- Deleting database records
- Changing environment variables or API keys

Simple rule:

> If a mistake could cost money, break production, leak data, or damage trust, run `/oss gate` first.

---

## Files Created in Each Project

```text
.ai-os/
├── agent-registry.md
├── authority-matrix.md
├── decision-ledger.md
├── review-gates.md
├── control-tower.md
├── improvement-queue.md
├── constitution.md
├── watch-rules.json
├── os-daemon.py
└── alerts.md
```

These files are the team's AI governance records.

Commit them if the team should share the rules.

Do not commit them if they contain sensitive project details.

---

## What `/oss` Is Not

`/oss` is not:

- A replacement for human approval
- A security product
- A production access control system
- A guarantee that AI cannot make mistakes

It is a practical control tower for AI-assisted work.

---

## Best First Step

Start with this:

```text
/oss
```

Then use this before risky work:

```text
/oss gate
```

That alone gives the team a clear rule:

> AI can work fast, but risky actions need a human checkpoint.

