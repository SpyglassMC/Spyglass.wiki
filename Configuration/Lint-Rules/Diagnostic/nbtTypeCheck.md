# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Check the types of the NBT values.

- (`"strictly"`): the type of your NBT values should match _exactly_ what they should be.
- (`"loosely"`): bytes, shorts, longs, floats, and doubles can be written as integers as long as they are not in an NBT predicate.

# Examples

## Default

```json
{
    "nbtTypeCheck": ["warning", "loosely"]
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1}
execute if entity @e[type=minecraft:armor_stand,nbt={Invisible: 1b}]
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: "haha"}
execute if entity @e[type=minecraft:armor_stand,nbt={Invisible: 1}]
```

## Strictly

```json
{
    "nbtTypeCheck": ["warning", "strictly"]
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
execute if entity @e[type=minecraft:armor_stand,nbt={Invisible: 1b}]
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: "haha"}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1}
execute if entity @e[type=minecraft:armor_stand,nbt={Invisible: 1}]
```

## Disabled

```json
{
    "nbtTypeCheck": null
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: "haha"}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1}
execute if entity @e[type=minecraft:armor_stand,nbt={Invisible: 1b}]
execute if entity @e[type=minecraft:armor_stand,nbt={Invisible: 1}]
```

# History

| Version                                                                                | Description                   |
| -------------------------------------------------------------------------------------- | ----------------------------- |
| [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0) | Firstly introduced this rule. |
| [2.0.1](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.1) | Change the default setting to `loosely` from `strictly`. |

