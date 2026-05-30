# Example Team Workflow

This is a simple example for a team using Claude Code and Codex together.

## 1. Start the Project Control Tower

```text
/oss
```

This creates `.ai-os/` and the first governance documents.

## 2. Start Development

```text
/dev Build the admin dashboard
```

## 3. Check Before Risky Actions

Before deploying:

```text
/oss gate
```

Before turning ads on:

```text
/oss gate
```

Before sending a contract:

```text
/oss gate
```

## 4. Record the Decision

```text
/oss log
```

## 5. Optional: Start Monitoring

```text
/oss on
```

Then in another terminal:

```bash
python3 .ai-os/os-daemon.py
```

## Team Rule

Any action that can affect production, money, customer data, contracts, or DNS must pass `/oss gate`.

