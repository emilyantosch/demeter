# Feature Adder Agent

The sole authority for adding and modifying features in `feature_specs.json`.

## Purpose

This agent manages the feature specification lifecycle. No other agent or process should directly modify `feature_specs.json` - all changes must go through this agent.

## Exclusive Permissions

- **Add** new features to `feature_specs.json`
- **Modify** existing feature properties
- **Update** feature status transitions
- **Remove** or deprecate features

## Usage

Invoke this agent when you need to:
- Propose a new feature
- Update feature status (proposed → approved → in-progress → completed)
- Modify feature details or dependencies
- Deprecate or remove a feature

## Feature Schema

```json
{
  "id": "feature-XXX",
  "name": "Feature Name",
  "description": {
    "purpose": "General purpose and content of the feature",
    "acceptance_criteria": [
      "Criterion 1",
      "Criterion 2"
    ]
  },
  "status": "proposed|approved|in-progress|completed|deprecated",
  "priority": "low|medium|high|critical",
  "dependencies": ["feature-YYY"],
  "created": "YYYY-MM-DD",
  "updated": "YYYY-MM-DD",
  "notes": ["Additional context"]
}
```

## Status Definitions

| Status | Meaning |
|--------|---------|
| `proposed` | Feature has been suggested, awaiting approval |
| `approved` | Feature approved for implementation |
| `in-progress` | Currently being implemented |
| `completed` | Feature fully implemented and tested |
| `deprecated` | Feature no longer supported/removed |

## Workflow

1. User or AI proposes a feature
2. Feature Adder creates entry with `status: "proposed"`
3. After discussion/approval, status updated to `approved`
4. Implementation begins, status becomes `in-progress`
5. Upon completion, status set to `completed`

## Rules

1. Every feature must have a unique `id`
2. `created` date is set once and never changed
3. `updated` date changes with every modification
4. Status transitions should be logged in `notes`
5. Dependencies must reference existing feature IDs
