# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

Enforce a consistent scoreboard objective naming convention.

- (`"camelCase"`)
- (`"PascalCase"`)
- (`"snake_case"`)
- (`"SCREAMING_SNAKE_CASE"`)
- (`"kebab-case"`)

# Examples

## Default

```json
{
    "nameOfObjectives": null
}
```

### 👍 Good
```mcfunction
scoreboard objectives add testObjective dummy
scoreboard objectives add TestObjective dummy
scoreboard objectives add test_objective dummy
scoreboard objectives add TEST_OBJECTIVE dummy
scoreboard objectives add test-objective dummy
```

## Camel Case

```json
{
    "nameOfObjectives": ["warning", "camelCase"]
}
```

### 👍 Good
```mcfunction
scoreboard objectives add testObjective dummy
```

### 👎 Bad
```mcfunction
scoreboard objectives add TestObjective dummy
scoreboard objectives add test_objexctive dummy
scoreboard objectives add TEST_OBJECTIVE dummy
scoreboard objectives add test-objective dummy
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
