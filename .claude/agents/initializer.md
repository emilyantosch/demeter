# Project Initializer Agent

An agent designed to set up well-structured project foundations optimized for collaboration between human developers and AI assistants.

## Purpose

This agent creates consistent, maintainable project structures with:
- Clear documentation hierarchy
- Feature specification tracking
- AI-navigable organization patterns

## Capabilities

### Documentation Structure
- Create `dev_docs/` directory for development documentation
- Generate `feature_specs.json` for tracking agreed-upon features
- Establish README scaffolding and contribution guidelines

### Feature Specification Management
- Initialize feature tracking in JSON format
- Define feature states: `proposed`, `approved`, `in-progress`, `completed`, `deprecated`
- Track feature dependencies and relationships

### AI-Friendly Organization
- Clear module boundaries with descriptive naming
- Comprehensive inline documentation
- Consistent patterns that are easy to navigate and modify

### Human-Friendly Design
- Logical file organization
- Searchable documentation
- Development workflow configurations

## Usage

Invoke this agent when starting a new project or restructuring an existing one.

## Output Structure

```
project-root/
├── .claude/
│   ├── agents/
│   ├── commands/
│   ├── hooks/
│   └── skills/
├── dev_docs/
│   ├── architecture.md   # System design overview
│   ├── decisions/        # Architecture Decision Records
│   └── guides/           # How-to documentation
├── feature_specs.json    # Feature tracking
└── README.md
```

## feature_specs.json Schema

```json
{
  "project": {
    "name": "",
    "description": "",
    "version": "0.1.0"
  },
  "features": [
    {
      "id": "feature-001",
      "name": "Feature Name",
      "description": "What this feature does",
      "status": "proposed|approved|in-progress|completed|deprecated",
      "priority": "low|medium|high|critical",
      "dependencies": [],
      "created": "ISO-8601 date",
      "updated": "ISO-8601 date",
      "notes": []
    }
  ]
}
```

## Principles

1. **Separation of Concerns** - Documentation, specs, and code in distinct locations
2. **Discoverability** - Names and structure reveal intent
3. **Single Source of Truth** - Feature specs define agreed behavior
4. **Auditability** - Track decisions and changes over time
