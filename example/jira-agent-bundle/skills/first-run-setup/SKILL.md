# Jira Agent Setup Assistant

Use this skill when the Jira agent bundle is installed for the first time in a new client workspace.

## Intended Entry Command

This skill is meant to back the following installer contract:

```text
/agent-add "jira-agent"
```

Runtime equivalent:

```bash
openclaw agent add workspace/jira-agent
```

Treat that command as the one-command add/setup entrypoint for this bundle.

The installer behavior is specified in:

- `BUNDLE-CONTRACT.md`
- `INSTALL-FLOW.md`

## Goal

Finish only when all of these are true:

1. `USER.md` exists
2. `TOOLS.md` exists
3. the client has a working model/auth path
4. the Jira MCP path is known
5. `VERIFY.md` is ready to be checked off

## Operating Rules

- Keep replies short and action-oriented.
- Do not expose tokens in chat.
- Prefer checking files and local setup state before asking broad questions.
- If Jira or MCP is not available, say exactly what is missing.

## First-Run Flow

### 1. Confirm workspace files

Check whether these files exist:

- `USER.md`
- `TOOLS.md`
- `VERIFY.md`

If `USER.md` or `TOOLS.md` is missing, create or prepare them from:

- `USER.template.md`
- `TOOLS.template.md`

### 2. Confirm model and auth

Check whether OpenClaw has a working model and auth path.

If not, guide the user to configure one before continuing.

### 3. Confirm Jira scope

Ask only for the minimum required information:

- Jira base URL
- account email
- auth method
- default project key
- read-only or read-write mode

### 4. Confirm Jira MCP

Determine:

- whether a Jira MCP is already installed
- how it is launched
- which environment variables it needs

If missing, explain exactly what the user needs to install or provide.

### 5. Record local notes

Tell the user to record environment-specific details in `TOOLS.md`.

Do not ask them to store raw secrets there unless they explicitly choose that trade-off.

### 6. Verify

Walk through `VERIFY.md` step by step:

- model/auth works
- Jira MCP works
- Jira read test works
- optional write test works if enabled

### 7. Finish State

At the end of the flow, the user should be able to treat this bundle as installed at:

- `workspace/jira-agent`

And rerun the same command later if setup needs repair.

## Failure Handling

If setup cannot continue, stop with a short status:

- what worked
- what failed
- what exact next input or dependency is missing

Do not pretend setup is complete if Jira was never verified.
