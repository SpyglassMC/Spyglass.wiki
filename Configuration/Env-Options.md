There are several environment settings provided by DHP for `mcfunction` files,
which are put under the `datapack.env.*` config section.

- [List of Options](#list-of-options)
    - [`cmdVersion`](#cmdversion)
        - [Available options](#available-options)
    - [`dataVersion`](#dataversion)
        - [Available options](#available-options-1)
    - [`dependsOnVanilla`](#dependsonvanilla)
        - [Available options](#available-options-2)
    - [`exclude`](#exclude)
        - [Example](#example)
    - [`include`](#include)
        - [Example](#example-1)
    - [`permissionLevel`](#permissionlevel)
        - [Available Options](#available-options-3)
- [History](#history)

# List of Options

## `cmdVersion`

The command syntax version for this project. 

### Available options

- `"1.16"`: (Default) For the latest [_Minecraft: Java Edition_ 1.16](https://minecraft.gamepedia.com/Java_Edition_1.16) snapshot.
- `"1.15"`: For [_Minecraft: Java Edition_ 1.15.2](https://minecraft.gamepedia.com/Java_Edition_1.15.2).

## `dataVersion`

The completion data version for this project. This option affects completions for namespaced IDs 
(like entity IDs, block IDs, etc), NBT tags, and NBT paths.

### Available options

- `"Latest snapshot"`: (Default) Case-insensitive. Use the latest snapshot.
- `"Latest release"`: Case-insensitive. Use the latest release.
- Any other version identities in [the version manifest](https://launchermeta.mojang.com/mc/game/version_manifest.json) 
  that were released after [_Minecraft: Java Edition_ `19w40a`](https://minecraft.gamepedia.com/Java_Edition_19w40a).

## `dependsOnVanilla`

Whether this datapack depends on the vanilla datapack or not. If this option is enabled,
completions for the corresponding data of the vanilla datapack will be provided.

### Available options

- `true`: (Default) Enable.
- `false`: Disable.

## `exclude`

Files that should be excluded from validation. Each string in this array will be interpreted as a 
[glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)) to test the 
[relative file paths](https://en.wikipedia.org/wiki/Path_(computing)#Absolute_and_relative_paths) 
from the root of the datapack.

### Example

```json
{
    "datapack.env.exclude": [
        "data/spgoding/functions/generated/**/*.mcfunction"
    ]
}
```

This will make the language server not validate any `mcfunction` files under the 
`data/spgoding/functions/generated/` directory.

## `include`

Files that should be included from validation. Each string in this array will be interpreted as a 
[glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)) to test the 
[relative file paths](https://en.wikipedia.org/wiki/Path_(computing)#Absolute_and_relative_paths) 
from the root of the datapack.  

This option takes priority over `exclude`.

### Example

```json
{
    "datapack.env.exclude": [
        "data/spgoding/functions/generated/**/*.mcfunction"
    ],
    "datapack.env.include": [
        "data/spgoding/functions/generated/special.mcfunction"
    ]
}
```

This will make the language server not validate any `mcfunction` files under the 
`data/spgoding/functions/generated/` directory, except 
`data/spgoding/functions/generated/special.mcfunction`.

## `permissionLevel`

The permission level of this projects. 

### Available Options

- `2`: (Default) Use permission level `2`.
- `1`:  Use permission level `1`.
- `3`:  Use permission level `3`.
- `4`:  Use permission level `4`.

# History

| Version                                                                                | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [1.1.0](https://github.com/SPGoding/datapack-language-server/releases/tag/v1.1.0)      | Added `version` and `permissionLevel`.                                                 |
| [1.13.5](https://github.com/SPGoding/datapack-language-server/releases/tag/v1.13.5)    | Added `dataVersion`.                                                                   |
| [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0) | Added `dependsOnVanilla`, `exclude`, and `include`. Renamed `version` to `cmdVersion`. |
