- [🔷 Data-pack Language Server 3.1.0](#-data-pack-language-server-310)
- [🔷 Data-pack Language Server 3.0.9](#-data-pack-language-server-309)
- [🔷 Data-pack Language Server 3.0.8](#-data-pack-language-server-308)
- [🔷 Data-pack Language Server 3.0.7](#-data-pack-language-server-307)
- [🔷 Data-pack Language Server 3.0.6](#-data-pack-language-server-306)
- [🔷 Data-pack Language Server 3.0.5](#-data-pack-language-server-305)
- [🔷 Data-pack Language Server 3.0.4](#-data-pack-language-server-304)
- [🔷 Data-pack Language Server 3.0.3](#-data-pack-language-server-303)
- [🔷 Data-pack Language Server 3.0.2](#-data-pack-language-server-302)
- [🔷 Data-pack Language Server 3.0.1](#-data-pack-language-server-301)
- [🔷 Data-pack Language Server 3.0.0](#-data-pack-language-server-300)
- [💥 Breaking Changes in 3.0.0](#-breaking-changes-in-300)
  - [Programming](#programming)
- [✨ Features in 3.0.0](#-features-in-300)
  - [Renaming](#renaming)
  - [Programming](#programming-1)
    - [Initialization Options](#initialization-options)
    - [Plugin System](#plugin-system)
  - [JSON Support](#json-support)
  - [Declaration Support](#declaration-support)
  - [IMP-Doc Support](#imp-doc-support)
    - [Basic](#basic)
    - [DHP's Implementation](#dhps-implementation)
      - [Annotations](#annotations)
      - [IMP-Doc for Commands](#imp-doc-for-commands)
    - [Further Reading](#further-reading)
    - [References](#references)
  - [Access Modifiers Support](#access-modifiers-support)
    - [`@within`](#within)
      - [Syntax](#syntax)
        - [File Type](#file-type)
        - [Namespaced ID Pattern](#namespaced-id-pattern)
      - [Examples](#examples)
    - [`@private`](#private)
      - [Syntax](#syntax-1)
      - [Examples](#examples-1)
    - [`@internal`](#internal)
      - [Syntax](#syntax-2)
      - [Examples](#examples-2)
    - [`@public` and `@api`](#public-and-api)
      - [Syntax](#syntax-3)
      - [Examples](#examples-3)
    - [Default Visibility Config](#default-visibility-config)
      - [Available options](#available-options)
    - [Strict Check Configs](#strict-check-configs)
  - [Nested Data Pack Detection](#nested-data-pack-detection)
  - [Creating Non-existent Files Quickly](#creating-non-existent-files-quickly)
  - [NBT Array Length Check](#nbt-array-length-check)
    - [Examples](#examples-4)
      - [Default](#default)
      - [Disabled](#disabled)
  - [NBT List Length Check](#nbt-list-length-check)
    - [Examples](#examples-5)
      - [Default](#default-1)
      - [Enabled](#enabled)
  - [Diagnostics](#diagnostics)
- [🌐 Localizations in 3.0.0](#-localizations-in-300)
- [⚡ Performance in 3.0.0](#-performance-in-300)
- [🐛 Bugfixes in 3.0.0](#-bugfixes-in-300)
- [♻ Refactors in 3.0.0](#-refactors-in-300)
- [🕙 Future Plans](#-future-plans)
- [💛 Thank You](#-thank-you)
  - [Looking to contribute?](#looking-to-contribute)

# 🔷 Data-pack Language Server 3.1.0

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.1.0).

# 🔷 Data-pack Language Server 3.0.9

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.9).

# 🔷 Data-pack Language Server 3.0.8

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.8).

# 🔷 Data-pack Language Server 3.0.7

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.7).

# 🔷 Data-pack Language Server 3.0.6

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.6).

# 🔷 Data-pack Language Server 3.0.5

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.5).

# 🔷 Data-pack Language Server 3.0.4

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.4).

# 🔷 Data-pack Language Server 3.0.3

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.3).

# 🔷 Data-pack Language Server 3.0.2

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.2).

# 🔷 Data-pack Language Server 3.0.1

See the [auto-generated changelog](https://github.com/SPGoding/datapack-language-server/releases/tag/v3.0.1).

# 🔷 Data-pack Language Server 3.0.0

This is the largest update to the language server throughout the history. Tons of handy features have been added.
You should really [sponsor](https://github.com/sponsors/SPGoding) me to support this project. Well, perhaps.

# 💥 Breaking Changes in 3.0.0

## Programming

The underlying API structure has been completely re-designed. Now the `DatapackLanguageService` class is considered
as the public API of this package, _any_ other exported classes/variables/functions are _not_ considered as stable
API and are subject to change in _any_ versions.

# ✨ Features in 3.0.0

## Renaming

The brand name of the extension family has been changed from "Datapack Helper Plus" to "Data-pack Helper Plus".
I also changed all references of "datapack" in error messages to "data pack".

## Programming

There are some features/changes that might sound interesting to people who'd like to extend the language server or
make the language server a dependency of their project.

### Initialization Options

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Language-Server-Details

- Both the `storagePath` and `globalStoragePath` initialization options are no longer required.
- Added a new optional `localeCode` option which defaults to `en`. It should be a locale code that the server could 
  use when `datapack.env.language` is set to `Default` in the config.
- Added a new optional `customCapabilities` option to indicate which `spgoding/datapack/*` messages are supported by 
  the client.

### Plugin System

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Plugins

The language server now has support for its own plugins. The language features for commands and IMP-Doc are now 
provided by [built-in plugins](https://github.com/SPGoding/datapack-language-server/tree/master/plugins). Note 
that these built-in plugins are using a lot of non-APIs which cannot be accessed by external plugins. We will 
expose those part of functions slowly.

We are planning to collaborate with [MulverineX](https://github.com/MulverineX) to bring [Trident Language](https://github.com/Energyxxer/Trident-Language)
support to the language server by using the new plugin system. There _is_ a really long way before that, however.

## JSON Support

The language server can now provide language features for data pack JSON files, including advancements, dimensions, 
dimension types, functions, loot tables, predicates, recipes, all kinds of tags, and all kinds of worldgen files.

The legacy [Datapack Helper Plus (JSON)](https://marketplace.visualstudio.com/items?itemName=SPGoding.datapack-json) 
VS Code extension has been abandoned. Please uninstall it if you were using it.

By using the language server's JSON support, you can enjoy completions **within** string values, which is a huge plus
to your quality of life.

![image](https://user-images.githubusercontent.com/15277496/90090798-8d577b00-dcea-11ea-9ab6-c7ae2669498a.png)

You can now also use almost all of the features that you can use in `mcfunction` files in JSONs, e.g. finding referenes, 
semantic coloring, etc.

The JSON support is a quite complicated feature, and there might be a lot of issues. Please report _any_ of them
in [GitHub Issues](https://github.com/SPGoding/datapack-language-server/issues); they will get fixed!

## Declaration Support

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Declare-Comment

The old `#define` comment is renamed to `#declare`. But don't worry, `#define` is still an alias of it 😅.

Resources declared by the `#declare` comment are now considered as **declarations** instead of **definitions**. You
can use the new "Goto Declaration" feature to navigate to these comments.

The game will treat declaration comments as normal comments and simply ignore them.

Syntax: `#declare|#define <type: string> <value: string>`

![declaration-comments](https://raw.githubusercontent.com/SPGoding/vscode-datapack-helper-plus/master/img/declaration-comments.png)

Here's a table showing how to declare or define each type of resource:

| Type                         | Declaration                                           | Definition                           |
| ---------------------------- | ----------------------------------------------------- | ------------------------------------ |
| Advancement                  | `#declare advancement <ID>`                           | An advancement file.                 |
| Biome                        | `#declare worldgen/biome <ID>`                        | A biome file.                        |
| Block Tag                    | `#declare tag/block <ID>`                             | A block tag file.                    |
| Bossbar                      | `#declare bossbar <ID>`                               | `bossbar add <ID>`                   |
| Configured Carver            | `#declare worldgen/configured_carver <ID>`            | A configured carver file.            |
| Configured Feature           | `#declare worldgen/configured_feature <ID>`           | A configured feature file.           |
| Configured Structure Feature | `#declare worldgen/configured_structure_feature <ID>` | A configured structure feature file. |
| Configured Surface Builder   | `#declare worldgen/configured_surface_builder <ID>`   | A configured surface builder file.   |
| Dimension                    | `#declare dimension <ID>`                             | A dimension file.                    |
| Dimension Type               | `#declare dimension_type <ID>`                        | A dimension type file.               |
| Entity                       | `#declare entity <ID>`                                | N/A                                  |
| Entity Type Tag              | `#declare tag/entity_type <ID>`                       | An entity type tag file.             |
| Fluid Tag                    | `#declare tag/fluid <ID>`                             | A fluid tag file.                    |
| Function                     | `#declare function <ID>`                              | A function file.                     |
| Function Tag                 | `#declare tag/function <ID>`                          | A function tag file.                 |
| Item Tag                     | `#declare tag/item <ID>`                              | An item tag file.                    |
| Loot Table                   | `#declare loot_table <ID>`                            | A loot table file.                   |
| Objective                    | `#declare objective <ID>`                             | `scoreboard objectives add <ID>`     |
| Predicate                    | `#declare predicate <ID>`                             | A predicate file.                    |
| Processor List               | `#declare worldgen/processor_list <ID>`               | A processor list file.               |
| Recipe                       | `#declare recipe <ID>`                                | A recipe file.                       |
| Score Holder                 | `#declare score_holder <ID>`                          | N/A                                  |
| Storage                      | `#declare storage <ID>`                               | N/A                                  |
| Tag                          | `#declare tag <ID>`                                   | N/A                                  |
| Team                         | `#declare team <ID>`                                  | `team add <ID>`                      |
| Template Pool                | `#declare worldgen/template_pool <ID>`                | A template pool file.                |

## IMP-Doc Support

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/IMP-Doc

IMP-Doc is a special type of comment that can increase the readability of your mcfunctions and make it easier for you
to write data packs.

### Basic

The IMP-Doc support provided by DHP is based on the [Interoperable Module Protocol Documentation Format](https://github.com/Arcensoth/imp-spec/blob/master/docs/imp_doc.md)
proposed by [Arcensoth](https://github.com/Arcensoth), please take a look at the specification first. We will then
cover the things that you should know when using IMP-Doc in DHP.

### DHP's Implementation

#### Annotations

Most of the annotations in IMP-Doc haven't gotten a special meaning in DHP yet. We will provide support for them 
gradually.

Exceptions are `@api`, `@public`, and `@within`. They are used to change the visibility of resources in DHP; see
[Access Modifiers](Access-Modifiers) for more information.

Certain annotations proposed by IMP-Doc require some parameters, e.g. the
`@input score <name> <objective> [description]` annotation that can lists all the score inputs of the function.
In DHP's implementation, you can break at any spaces that separate different parameters of an annotation and 
turn into a new line with indentation (>= 2 spaces). For example, all the following comments are legal and 
have the same meaning in DHP:

```mcfunction
#> example:foo
# @input score $bar mypack.baz Description for the first score.
# @input score $bar mypack.qux Description for the second score.

#> example:foo
# @input
#   score $bar mypack.baz Description for the first score.
#   score $bar mypack.qux Description for the second score.

#> example:foo
# @input
#   score $bar mypack.baz
#       Description for the first score.
#   score $bar mypack.qux
#       Description for the second score.

#> example:foo
# @input score $bar
#   mypack.baz
#       Description for the first score.
#   mypack.qux
#       Description for the second score.

#> example:foo
# @input
#   score
#       $bar
#           mypack.baz
#               Description for the first score.
#           mypack.qux
#               Description for the second score.
```

#### IMP-Doc for Commands

Apart from writing IMP-Doc in the first line of a mcfunction to describe the whole file, you can also write
IMP-Doc in front of certain commands to describe the resources defined/declared by them. The key difference
is that you do not write the function ID after the `#>` characters in the first line of the comment. Here are
some examples:

```mcfunction
#>
# A bossbar that is for xxx.
# - Max: 100.
# - Value: should be the amount of xxx.
# @internal
bossbar add spgoding:foo ""

#> This tag is used by xxx.
#declare tag qux
```

For a complete list of commands/comments that can define/declare resources, see [Declare Comment](Declare-Comment).

You can add an indentation (>= 2 spaces) before the commands after the IMP-Doc to make a single doc comment affect
multiple definitions/declarations at the same time. e.g.

```mcfunction
#> A set of teams with colors.
    team add example.red
    team add example.blue

#> 
# Score holders for xxx calculation.
# @within spgoding:calc/**
    #declare score_holder a
    #declare score_holder b
    #declare score_holder c
```

### Further Reading

See [Access Modifiers](Access-Modifiers) to learn about how to use access modifier annotations to limit the 
visual scope of resources.

### References

- [IMP Documentation Format (IMP-Doc)](https://github.com/Arcensoth/imp-spec/blob/master/docs/imp_doc.md)

## Access Modifiers Support

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Access-Modifiers

### `@within`

Restrict the visibility of this resource to certain files that match the namespaced ID pattern.

#### Syntax
- `within <id: namespaced ID pattern>`
- `within * <id: namespaced ID pattern>`
- `within <type: file type> <id: namespaced ID pattern>`

##### File Type

You can see a full list of file types in [this page](Cache-Type#file-types). Only the specified type of files that 
match the namespaced ID pattern can access to the resource.

Specifying `*` or not specifying file type at all results in allowing any types of files that match the pattern to
access the resource.

##### Namespaced ID Pattern

A namespaced ID pattern is really similar to a namespaced ID. The difference is that you can use certain wildcards in
it:

- `?`: Represents an arbitrary character that matches `[a-z0-9_\-\.]`.
- `*`: Represents 1 or more characters that matches `[a-z0-9_\-\.]`.
- `**`: Represents any amount (including 0) of any characters (including `:` and `/`).

Some examples of the namespaced ID pattern:

- `spgoding:foo`: Matches `spgoding:foo`.
- `spgoding:ba?`: Matches `spgoding:bar` and `spgoding:baz`, but not `spgoding:foo`.
- `spgoding:*/qux`: Matches `spgoding:foo/qux` and `spgoding:bar/qux`, but not `spgoding:abc` nor `spgoding:qux`.
- `spgoding:**/foo`: Matches `spgoding:foo`, `spgoding:bar/foo`, and `spgoding:bar/qux/foo`.
- `spgoding:**`: Matches any files that is under the `spgoding` namespace.
- `**`: Matches everything.

#### Examples

```mcfunction
#> spgoding:foo
# This function can be accessed from any files under the `example` namespace.
# @within example:**

#> spgoding:foo
# This function can be accessed from any files under the `example` namespace.
# @within * example:**

#> spgoding:foo
# This function can only be accessed from functions under the `example` namespace.
# @within function example:**

#> spgoding:foo
# This function can be accessed from both functions and function tags under the `example` namespace.
# @within 
#   function example:**
#   tag/function example:**
```

### `@private`

Restrict the visibility of this resource to the current file.

#### Syntax

- `@private`

#### Examples

```mcfunction
#>
# This objective can be accessed from the current file.
# @private
scoreboard objectives add foo dummy

#>
# The effect of @private can actually be implemented with @within:
# @within <The ID of the current function file>
```

### `@internal`

Restrict the visibility of this resource to the same namespace as the current file and the default
namespace (`minecraft`).

#### Syntax

- `@internal`

#### Examples

```mcfunction
#> spgoding:foo
# This function can be accessed from any files under the `spgoding` namespace and the `minecraft` namespace.
# @internal

#> spgoding:foo
# The effect of @internal can actually be implemented with @within:
# @within
#   spgoding:**
#   minecraft:**
```

### `@public` and `@api`

No restrictions to the visibility of this resource.

#### Syntax

- `@public`
- `@api`

#### Examples

```mcfunction
#> spgoding:foo
# This function can be accessed from everywhere.
# @public

#> spgoding:foo
# The effect of @public can actually be implemented with @within:
# @within **
```

### Default Visibility Config

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Env-Options#defaultvisibility

Specify the default access modifier for resources. See also [Access Modifiers](Access-Modifiers).

#### Available options

- `"public"`: (Default) Public.
- `"internal"`: Internal.
- `"private"`: Private.
- (Object) Simulates a `@within` modifier.
    - `type`: The type of files that can access this resource. Can be one of the [file types](Cache-Type#file-types) 
        or `"*"`.
    - `pattern`: A namespaced ID pattern. See [Access Modifiers](Access-Modifiers) for more information.
- (Array) Simulates a series of `@within` modifiers.
    - (Object) Using the same format as the above object.

### Strict Check Configs

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Lint-Rules

You can enable several strict check configs to show diagnostics for undefined resources. 
See [Lint Rules](Lint-Rules) for more information.

## Nested Data Pack Detection

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Env-Options#detectiondepth

Added a new config called `datapack.env.detectionDepth` which defaults to `1`. Instead of seeing all workspace roots
as data packs, the language server now actually detects recursively to see if there is a `pack.mcmeta` file and a
`data` folder. By changing the value of this config, you can alter the data pack detection depth of the language 
server. Note that higher values require more time to check and might reduce the performance.

By setting a value greater than or equal to `1`, you can open the `.minecraft/saves/<save name>/datapacks` folder
directly in your editor and enjoy editing all data packs within it instead of having all data packs added to the
workspace manually.

## Creating Non-existent Files Quickly

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Code-Actions

Added a new quick fix (`id-create-file`) to create non-existent resources in the current data pack.

| Key              | Name                             | Ex. Before                 | Ex. After            |
| ---------------- | -------------------------------- | -------------------------- | -------------------- |
| `id-create-file` | Create %0% in the same data pack | A file that doesn't exist. | The file is created. |

## NBT Array Length Check

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/nbtArrayLengthCheck

Added a new config called `datapack.lint.nbtArrayLengthCheck` to decide whether to show diagnostics for NBT arrays
that don't have the required amount of tags in it.

### Examples

#### Default

```json
{
    "nbtArrayLengthCheck": ["warning", true]
}
```

#### Disabled

```json
{
    "nbtArrayLengthCheck": null
}
```

## NBT List Length Check

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/nbtListLengthCheck

Added a new config called `datapack.lint.nbtListLengthCheck` to decide whether to show diagnostics for NBT lists
that don't have the required amount of tags in it.

### Examples

#### Default

```json
{
    "nbtListLengthCheck": null
}
```

#### Enabled

```json
{
    "nbtListLengthCheck": ["warning", true]
}
```

## Diagnostics

- The language server now provides warnings when there are too many blocks affected by the `/clone` or `/fill` command.

# 🌐 Localizations in 3.0.0

![](https://l10n.spgoding.com/widgets/datapack-helper-plus/-/language-server/multi-auto.svg)

- Add Chinese (Traditional).
- Translations for German, Japanese, and Chinese (Simplified) are updated to 100%.
- Translations for Italian are updated to 90%.

# ⚡ Performance in 3.0.0

- The initialization process of the language server is now 100% asynchrouns and no longer blocks the requests from 
the client, which means you can use all the features right after you launch the server. No more "Loading..." prompts!
- The initialization time in general has been reduced by approximately 81%\*.
- The command syntax tree navigation mechanism has been improved from a time complexity of O(n) to O(1), which reduces
  the cost by approximately 39%\*.
  - This change only applies to Java Edition 1.16 as syntax trees for older versions aren't maintained.

\* The data isn't accurate as I only tested it once.

# 🐛 Bugfixes in 3.0.0

Notable fixes:

- [#434](https://github.com/SPGoding/datapack-language-server/issues/434) - No completions for commands in text components
- [#435](https://github.com/SPGoding/datapack-language-server/issues/435) - Wrong completion range for special characters
- [#606](https://github.com/SPGoding/datapack-language-server/issues/606) - Missing `minecraft:empty` loot table
- Not supporting Sublime Text 3 because of how it handles URIs.

See all known 21 bugs that were fixed in 3.0.0: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3A%22Release+3.0.0%22+label%3A%22%F0%9F%90%9B+bug%22+).

# ♻ Refactors in 3.0.0

- Changed completion logic from using `insertText` to using `textEdit`.
- Moved all `./utils/handlers` to `./services`.
- Wrapped a lot of messy logic into the `DatapackLanguageService` class. 
- Changed the implementation of function parser to be based on `plugins.SyntaxComponent`.
- Changed `LineNode` to `CommandComponent` which implements the `plugins.SyntaxComponent` interface.
- Migrated the function command parser logic to the `McfunctionPlugin`.
- Changed to use string URIs internally.
- Moved the language detection logic out of the server.

# 🕙 Future Plans

See all backlogged issues: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3ABacklog+is%3Aopen).

# 💛 Thank You

A big _thank you_ goes to these wonderful people! (sorted by the Unicode of names)

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tr>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=2113976"><img src="https://www.mcbbs.net/uc_server/data/avatar/002/11/39/76_avatar_big.jpg" width="64px;" alt=""/><br /><sub><b>AOOAcat</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/724" target="_blank" title="Bug reports">🐛 #724</a></td>
    <td align="center"><a href="https://github.com/Arcensoth"><img src="https://avatars2.githubusercontent.com/u/1885643?s=460&u=6c40bfd2701329a442810831d3a2cf954c8cf5de&v=4" width="64px;" alt=""/><br /><sub><b>Arcensoth</b></sub></a></td><td align="left"><a href="https://github.com/Arcensoth/mcdata" target="_blank" title="Dependency">⬆️ Maintains mcdata repository</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/ChenCMD"><img src="https://avatars2.githubusercontent.com/u/46134240?s=460&u=ca934b86e5189ea9c598a51358571e777e21aa2f&v=4" width="64px;" alt=""/><br /><sub><b>ChenCMD</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues?q=author%3AChenCMD" target="_blank" title="Collaborator of the Project">💎 Collaborator</a></td>
    <td align="center"><a href="https://github.com/Ghoulboy78"><img src="https://avatars1.githubusercontent.com/u/53367549?s=460&v=4" width="64px;" alt=""/><br /><sub><b>Ghoulboy</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/commits?author=Ghoulboy78" target="_blank" title="Localization">🌐 Italian (it)</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://afdian.net/@k_bai"><img src="https://pic1.afdiancdn.com/user/f34c5d62954411e8948a52540025c377/avatar/a08952a177bcf9aa806e710c0d695dc3_w719_h720_s657.jpg?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>K_bai</b></sub></a></td><td align="left"><a href="https://github.com/sponsors/SPGoding" target="_blank" title="Financial support">☕ Coffee</a></td>
    <td align="center"><a href="https://github.com/misode"><img src="https://avatars1.githubusercontent.com/u/17352009?s=460&u=2813225036a78ea0c585fa5f9150d448c3a8ff8e&v=4" width="64px;" alt=""/><br /><sub><b>Misode</b></sub></a></td><td align="left"><a href="https://github.com/misode/minecraft-schemas" target="_blank" title="Dependency">⬆️ Maintains minecraft-schemas repository</a><br><a href="https://github.com/SPGoding/datapack-language-server/pull/711" target="_blank" title="Code">💻 #711</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/445" target="_blank" title="Ideas, Planning, and Feedback">✨ #445</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/592" target="_blank" title="Bug reports">🐛 #592</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/593" target="_blank" title="Bug reports">🐛 #593</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/NeunEinser"><img src="https://avatars3.githubusercontent.com/u/12124394?s=460&v=4" width="64px;" alt=""/><br /><sub><b>NeunEinser</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/commits?author=NeunEinser" target="_blank" title="Localization">🌐 German (de)</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/652" target="_blank" title="Bug reports">🐛 #652</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/653" target="_blank" title="Bug reports">🐛 #653</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/654" target="_blank" title="Bug reports">🐛 #654</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/661" target="_blank" title="Bug reports">🐛 #661</a></td>
    <td align="center"><a href="https://github.com/Yurihaia"><img src="https://avatars3.githubusercontent.com/u/17830663?s=400&u=4959d74e027642f5a207dcd5e112005c5932b844&v=4" width="64px;" alt=""/><br /><sub><b>Yurihaia</b></sub></a></td><td align="left"><a href="https://github.com/Yurihaia/mc-nbtdoc" target="_blank" title="Dependency">⬆️ Maintains mc-nbtdoc repository</a></td>
  </tr>
  <tr>
    <td align="center"><a href=""><img src="https://cdn.discordapp.com/avatars/485428324638916608/c10510b1dfa7a8174f3a1001618cafa9.webp?size=256" width="64px;" alt=""/><br /><sub><b>boon4681</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/681" target="_blank" title="Bug reports">🐛 #681</a></td>
    <td align="center"><a href="https://github.com/eke0909"><img src="https://avatars0.githubusercontent.com/u/50884607?s=400&v=4" width="64px;" alt=""/><br /><sub><b>eke0909</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/700" target="_blank" title="Bug reports">🐛 #700</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=10240"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=10240&size=middle" width="64px;" alt=""/><br /><sub><b>kakagRou</b></sub></a></td><td align="left"><a href="https://github.com/sponsors/SPGoding" target="_blank" title="Financial support">☕ Coffee</a></td>
    <td align="center"><a href="https://github.com/lakejason0"><img src="https://avatars1.githubusercontent.com/u/36039861?s=460&v=4" width="64px;" alt=""/><br /><sub><b>lakejason0</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/commits?author=lakejason0" target="_blank" title="Localization">🌐 Chinese (Traditional) (zh-tw)</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/655" target="_blank" title="Bug reports">🐛 #655</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/mathaym25"><img src="https://avatars2.githubusercontent.com/u/35702771?s=460&u=393d01acff13df6e83beb953bd6f916f514f5141&v=4" width="64px;" alt=""/><br /><sub><b>mathaym25</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/434" target="_blank" title="Bug reports">🐛 #434</a></td>
    <td align="center"><a href="https://github.com/pca006132"><img src="https://avatars3.githubusercontent.com/u/12198657?s=460&v=4" width="64px;" alt=""/><br /><sub><b>pca006132</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/605" target="_blank" title="Ideas, Planning, and Feedback">✨ #605</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/shurik204"><img src="https://avatars2.githubusercontent.com/u/43310372?s=460&u=91bc2eb7213cd4580be5de984f7f920397217103&v=4" width="64px;" alt=""/><br /><sub><b>shurik204</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/678" target="_blank" title="Bug reports">🐛 #678</a></td>
    <td align="center"><a href="https://github.com/zyjking"><img src="https://avatars2.githubusercontent.com/u/37742023?s=400&v=4" width="64px;" alt=""/><br /><sub><b>zyjking</b></sub></a></td><td align="left"><a href="https://github.com/sponsors/SPGoding" target="_blank" title="Financial support">☕ Coffee</a></td>
  </tr>
  <tr>
    <td align="center"><a href=""><img src="https://cdn.discordapp.com/avatars/107952648312860672/c168fcedcbfebe58bf14034920945d7a.webp?size=256" width="64px;" alt=""/><br /><sub><b>Ξи</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/660" target="_blank" title="Bug reports">🐛 #660</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/660" target="_blank" title="Bug reports">🐛 #671</a></td>
  </tr>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind are welcome!

## Looking to contribute?

Thanks a lot! You can consider [contributing](https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md)
by [sponsoring](https://github.com/sponsors/SPGoding), [reporting bugs/sharing ideas](https://github.com/SPGoding/datapack-language-server/issues/new),
or [helping localization](https://l10n.spgoding.com)!
