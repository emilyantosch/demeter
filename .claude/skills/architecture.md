# Architecture Overview

## Project: Demeter

A utility command-line interface built with Rust, clap, and ratatui.

## High-Level Design

```
┌─────────────────────────────────────────────────────┐
│                     CLI Layer                        │
│                  (clap parsing)                      │
├─────────────────────────────────────────────────────┤
│                     TUI Layer                        │
│                   (ratatui UI)                       │
├─────────────────────────────────────────────────────┤
│                    Core Layer                        │
│                (business logic)                      │
├─────────────────────────────────────────────────────┤
│                   Utils Layer                        │
│              (shared utilities)                      │
└─────────────────────────────────────────────────────┘
```

## Module Responsibilities

### CLI Layer
- Argument parsing and validation
- Subcommand routing
- Help text and documentation

### TUI Layer
- Terminal UI rendering
- User input handling
- Application state management

### Core Layer
- Business logic implementation
- Feature-specific functionality
- Data processing

### Utils Layer
- Shared helper functions
- Common types and traits
- Configuration management

## Design Principles

1. **Modularity** - Each component has a single responsibility
2. **Testability** - Logic separated from I/O
3. **Extensibility** - Easy to add new commands/features
4. **Clarity** - Code structure mirrors mental model
