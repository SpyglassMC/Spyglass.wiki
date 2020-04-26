# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

Enforce a consistent team naming convention.

- (`"camelCase"`)
- (`"PascalCase"`)
- (`"snake_case"`)
- (`"SCREAMING_SNAKE_CASE"`)
- (`"kebab-case"`)

# Examples

## Default

```json
{
    "nameOfTeams": null
}
```

### 👍 Good
```mcfunction
team add testObjective
team add TestObjective
team add test_objective
team add TEST_OBJECTIVE
team add test-objective
```

## Snake Case

```json
{
    "nameOfTeams": ["warning", "snake_case"]
}
```

### 👍 Good
```mcfunction
team add test_objective
```

### 👎 Bad
```mcfunction
team add testObjective
team add TestObjective
team add TEST_OBJECTIVE
team add test-objective
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
