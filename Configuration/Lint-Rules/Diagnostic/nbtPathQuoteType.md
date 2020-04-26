# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Enforce the type of NBT path key quotation marks. Because of [MC-175504](https://bugs.mojang.com/browse/MC-175504) you should _never_ use single quotes for NBT path keys.

- (`"always single"`): always uses single quotation marks (`'`).
- (`"always double"`): always uses double quotation marks (`"`).
- (`"prefer single"`): always uses single quotation marks (`'`) unless there are single quotation marks in the string.
- (`"prefer double"`): always uses double quotation marks (`"`) unless there are double quotation marks in the string.

# Examples

## Default

```json
{
    "nbtPathQuoteType": ["warning", "always double"]
}
```

### 👍 Good
```mcfunction
data get entity @s "Inventory"
data get entity @s "crazy\"key"
```

### 👎 Bad
```mcfunction
data get entity @s 'Inventory'
data get entity @s 'crazy"key'
```

## Disabled

```json
{
    "nbtPathQuoteType": null
}
```

### 👍 Good
```mcfunction
data get entity @s "Inventory"
data get entity @s "crazy\"key"
data get entity @s 'Inventory'
data get entity @s 'crazy"key'
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
