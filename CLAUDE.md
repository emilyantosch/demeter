# Demeter - Claude Code Configuration

**MAXIMUM 200 LINES. This file contains only vital project information. Extended documentation belongs in `dev_docs/` or `.claude/skills/`.**

## Project Overview

Demeter is a utility CLI built with Rust, clap, and ratatui for daily-use functions.

## Agent Permissions

### Feature Specifications - STRICT POLICY

**NO AGENT, UNDER ANY CIRCUMSTANCES, MAY ADD, MODIFY, OR DELETE ENTRIES IN `feature_specs.json` EXCEPT FOR THE `feature_adder` AGENT.**

This rule has NO exceptions. If you need to change `feature_specs.json`:

1. You MUST invoke the feature_adder agent using `@feature_adder`
2. There is NO other authorized method to modify this file
3. Do NOT attempt to edit `feature_specs.json` directly
4. Do NOT delegate feature spec changes to any other agent or process

The `@feature_adder` agent invocation is the ONLY valid way to manage features.

## Directory Structure

```
.claude/
├── agents/          # Agent definitions
│   ├── initializer.md    # Project structure setup
│   └── feature_adder.md  # Feature spec management (exclusive)
├── commands/        # Custom slash commands
├── hooks/           # Event hooks
└── skills/          # Reusable knowledge/skills

dev_docs/            # AI workspace for session tracking
feature_specs.json   # Feature tracking (managed by feature_adder only)
```

## Workflow Guidelines

1. Check `dev_docs/session_log.md` at session start for context
2. Update session log with progress before ending work
3. Invoke `@feature_adder` to propose/modify features (mandatory)
4. Reference `feature_specs.json` for current feature state
