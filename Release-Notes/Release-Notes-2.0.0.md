- [Datapack Language Server 2.0.0](#datapack-language-server-200)
- [💥 Breaking Changes](#%f0%9f%92%a5-breaking-changes)
  - [Dropped Old VS Code](#dropped-old-vs-code)
  - [Settings Changes](#settings-changes)
- [✨ Features](#%e2%9c%a8-features)
  - [Semantic Coloring](#semantic-coloring)
    - [Q: Can I still install Arcensoth's language-mcfunction, another VS Code extension that provides syntax highlighting for mcfunctions?](#q-can-i-still-install-arcensoths-language-mcfunction-another-vs-code-extension-that-provides-syntax-highlighting-for-mcfunctions)
    - [Q: Can I customize the colors? They are ugly!](#q-can-i-customize-the-colors-they-are-ugly)
      - [Semantic Token Types](#semantic-token-types)
      - [Semantic Token Modifiers](#semantic-token-modifiers)
      - [Default Styles](#default-styles)
    - [Q: Can I disable your semantic coloring?](#q-can-i-disable-your-semantic-coloring)
  - [New NBT validations and completions](#new-nbt-validations-and-completions)
  - [Code Actions](#code-actions)
    - [List of Code Actions](#list-of-code-actions)
  - [New Features Settings](#new-features-settings)
  - [New Envionment Options](#new-envionment-options)
    - [`dataSource`](#datasource)
      - [Available options](#available-options)
    - [`dependsOnVanilla`](#dependsonvanilla)
      - [Available options](#available-options-1)
    - [`exclude`](#exclude)
      - [Example](#example)
    - [`include`](#include)
      - [Example](#example-1)
  - [New `#alias` comment](#new-alias-comment)
  - [New `#define` comment](#new-define-comment)
  - [Support `/attribute` command](#support-attribute-command)
- [🐛 Bugfixes](#%f0%9f%90%9b-bugfixes)
- [🕙 Future Plans](#%f0%9f%95%99-future-plans)
- [💛 Thank You](#%f0%9f%92%9b-thank-you)
  - [Looking to contribute?](#looking-to-contribute)

# Datapack Language Server 2.0.0

After two months of working, we finally got 2.0.0!

If you like this update, you can consider [contributing](https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md)
by [donating](https://patreon.com/SPGoding), [reporting bugs/sharing ideas](https://github.com/SPGoding/datapack-language-server/issues/new),
or [helping localization](https://l10n.spgoding.com).

# 💥 Breaking Changes

There are some breaking changes that might make the language server no longer work properly for you.

## Dropped Old VS Code

We dropped support for VS Code older than [1.44.0](https://code.visualstudio.com/updates/v1_44) (exclusive) to provide semantic coloring. Please make sure that you are using a version of VS Code later than that.

## Settings Changes

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Lint-Rules

All setting IDs of the language server were simplified from `datapackLanguageServer.xxx` to `datapack.xxx`.

Many linting settings were deleted, renamed, changed, or splitted. We now have a [wiki](https://github.com/SPGoding/datapack-language-server/wiki/Lint-Rules) introducing all these lint rules with examples.

Here are all the changes of linting settings between 1.13.8 and 2.0.0:

| 1.13.8 Setting                                | Operation                 | 2.0.0 Setting                   |
| --------------------------------------------- | ------------------------- | ------------------------------- |
| `env.version`                                 | Renamed                   | `env.cmdVersion`                |
| `lint.blockStateAppendSpaceAfterComma`        | Renamed & Changed Format  | `lint.blockStateCommaSpacing`   |
| `lint.blockStatePutSpacesAroundEqualSign`     | Renamed & Changed Format  | `lint.blockStateEqualSpacing`   |
| `lint.blockStateSortKeys`                     | Changed Format            | `lint.blockStateSortKeys`       |
| `lint.enableFormatting`                       | Renamed                   | `features.formatting`           |
| `lint.entitySelectorAppendSpaceAfterComma`    | Renamed & Changed Format  | `lint.selectorCommaSpacing`     |
| `lint.entitySelectorKeyOrder`                 | Renamed & Changed Format  | `lint.selectorSortKeys`         |
| `lint.entitySelectorPutSpacesAroundEqualSign` | Renamed & Changed Format  | `lint.selectorEqualSpacing`     |
| `lint.nameOfSnbtCompoundTagKeys`              | Renamed                   | `lint.nameOfNbtCompoundTagKeys` |
| `lint.omitDefaultNamespace`                   | Renamed & Changed Format  | `lint.idOmitDefaultNamespace`   |
| `lint.quoteEntitySelectorKeys`                | Renamed & Changed Format  | `lint.selectorKeyQuote`         |
| `lint.quoteSnbtStringKeys`                    | Renamed & Changed Format  | `lint.nbtCompoundKeyQuote`      |
| `lint.quoteSnbtStringValues`                  | Renamed & Changed Format  | `lint.nbtStringQuote`           |
| `lint.quoteType`                              | Splitted & Changed Format | `lint.nbtCompoundKeyQuoteType`  |
| `lint.quoteType`                              | Splitted & Changed Format | `lint.nbtPathQuoteType`         |
| `lint.quoteType`                              | Splitted & Changed Format | `lint.nbtStringQuoteType`       |
| `lint.quoteType`                              | Splitted & Changed Format | `lint.selectorKeyQuoteType`     |
| `lint.quoteType`                              | Splitted & Changed Format | `lint.stringQuoteType`          |
| `lint.snbtAppendSpaceAfterColon`              | Renamed & Changed Format  | `lint.nbtCompoundColonSpacing`  |
| `lint.snbtAppendSpaceAfterComma`              | Splitted & Changed Format | `lint.nbtArrayCommaSpacing`     |
| `lint.snbtAppendSpaceAfterComma`              | Splitted & Changed Format | `lint.nbtCompoundCommaSpacing`  |
| `lint.snbtAppendSpaceAfterComma`              | Splitted & Changed Format | `lint.nbtListCommaSpacing`      |
| `lint.snbtAppendSpaceAfterSemicolon`          | Renamed & Changed Format  | `lint.nbtArraySemicolonSpacing` |
| `lint.snbtByteSuffix`                         | Renamed                   | `lint.nbtByteSuffix`            |
| `lint.snbtDoubleSuffix`                       | Renamed                   | `lint.nbtDoubleSuffix`          |
| `lint.snbtFloatSuffix`                        | Renamed                   | `lint.nbtFloatSuffix`           |
| `lint.snbtKeepDecimalPlace`                   | Deleted                   | -                               |
| `lint.snbtLongSuffix`                         | Renamed                   | `lint.nbtLongSuffix`            |
| `lint.snbtShortSuffix`                        | Renamed                   | `lint.nbtShortSuffix`           |
| `lint.snbtSortKeys`                           | Renamed & Changed Format  | `lint.nbtCompoundSortKeys`      |
| `lint.snbtUseBooleans`                        | Renamed & Changed Format  | `lint.nbtBoolean`               |

You can see the [wiki](https://github.com/SPGoding/datapack-language-server/wiki/Lint-Rules) to see the formats and examples of all linting rules.

# ✨ Features

## Semantic Coloring

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Semantic-Coloring

VS Code [1.44.0](https://code.visualstudio.com/updates/v1_44) finalized its semantic tokens API, however the relevant API in [vscode-languageserver-node](https://github.com/microsoft/vscode-languageserver-node) are still in proposed stage.

We have already implemented semantic coloring for almost four months, and I can't wait for LSP anymore to get it in the production environment. So... here it comes!

![semantic-coloring](https://raw.githubusercontent.com/SPGoding/vscode-datapack-helper-plus/master/img/semantic-coloring.png)

To experience this feature, please make sure that both `editor.semanticHighlighting.enabled` and `datapack.features.semanticColoring` are set to `true`.

### Q: Can I still install Arcensoth's language-mcfunction, another VS Code extension that provides syntax highlighting for mcfunctions?

Yes, and we _encourage_ you to do so! [Arcensoth](https://github.com/Arcensoth)'s [language-mcfunction](https://github.com/Arcensoth/language-mcfunction) extension uses TextMate grammar which is based on regular expressions and computed on client side, while the language server's semantic coloring is based on semantic tokens and computed on server side. As a result, the process time of [language-mcfunction](https://github.com/Arcensoth/language-mcfunction) is _much shorter_ than the language server. By using both extensions, you can get immediate feedback from Arcensoth's extension while typing commands, which might be replaced with a more accurate color provided by the language server.

Also, there are some drawbacks of the semantic coloring provided by the language server, mostly by design:
- The language server doesn't provide coloring for text components, while Arcensoth's [language-mcfunction](https://github.com/Arcensoth/language-mcfunction) does. This is because the server uses VS Code's [vscode-json-languageservice](https://www.npmjs.com/package/vscode-json-languageservice) package to provide completions and validations for text components, which doesn't support semantic coloring.
- The language server doesn't provide coloring for punctuations, like the brackets and commas in entity selectors, while Arcensoth's [language-mcfunction](https://github.com/Arcensoth/language-mcfunction) does.

### Q: Can I customize the colors? They are ugly!

Yes, for sure! In fact the language server doesn't provide any actual _colors_; it only provides several semantic _tokens_ that will be interpreted to different colors by your theme in VS Code.

You can see VS Code's [documentation](https://github.com/microsoft/vscode/wiki/Semantic-Highlighting-Overview#as-a-theme-author-do-i-need-to-change-my-theme-to-make-it-work-with-semantic-highlighting) about how to change those colors. Hereby we provide you all the semantic token types and semantic token modifiers used by the language server:

#### Semantic Token Types

- `annotation`
- `boolean`
- `comment`
- `entity`
- `keyword`
- `literal`
- `identity`
- `number`
- `operator`
- `property`
- `string`
- `type`
- `variable`
- `vector`

#### Semantic Token Modifiers

- `declaration`
- `deprecated`
- `documentation`
- `firstArgument`

#### Default Styles

For language `mcfunction`:

| Semantic Token Selector | TextMate Scope                         | Note                                         |
| ----------------------- | -------------------------------------- | -------------------------------------------- |
| `annotation`            | `markup.heading.annotation.mcfunction` | A doc comment annotation                     |
| `boolean`               | `constant.language.boolean.mcfunction` | A boolean value                              |
| `comment`               | N/A                                    | -                                            |
| `entity`                | `support.class.entity.mcfunction`      | An entity or a score holder                  |
| `keyword`               | N/A                                    | `..` in number ranges and time units         |
| `literal`               | `keyword.other.mcfunction`             | A literal argument                           |
| `literal.firstArgument` | `keyword.control.mcfunction`           | The first literal argument in each command   |
| `identity`              | `entity.name.function`                 | An namespaced ID                             |
| `number`                | N/A                                    | -                                            |
| `operator`              | N/A                                    | `matches`, `=`, `/=`, etc.                   |
| `property`              | N/A                                    | Map keys                                     |
| `string`                | N/A                                    | -                                            |
| `type`                  | N/A                                    | Item/scoreboard slots and objective criteria |
| `variable`              | N/A                                    | Objectives, teams, and tags                  |
| `vector`                | `constant.numeric.vector.mcfunction`   | A vector                                     |

* `N/A` means that this token is a standard token and is implemented in VSCode by default.

### Q: Can I disable your semantic coloring?

Yes, by turning either `editor.semanticHighlighting.enabled` or `datapack.features.semanticColoring` off in your settings.

## New NBT validations and completions

From this version on, the language server will use [Yurihaia](https://github.com/Yurihaia)'s [mc-nbtdoc](https://github.com/Yurihaia/mc-nbtdoc) internally for NBT validations and completions.

![nbt-hover-information](https://i.imgur.com/Dtfp4Ax.png)

As a result, the language server can:
- Download NBT complection data for new Minecraft versions from mc-nbtdoc, without updating the language server itself.
- Provide detailed descriptions for each key in NBT compound tags when computing completions.
- Show those descriptions when you hover your cursor on NBT keys.
- By the way, by using mc-nbtdoc, we already fixes many bugs without even knowing them!

Thank [Yurihaia](https://github.com/Yurihaia) for making such an awesome repository!

## Code Actions

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Code-Actions

The language server can now provide some code actions to help fix problems in your commands! 
Well, if there are any, obviously.

![code-action](https://raw.githubusercontent.com/SPGoding/vscode-datapack-helper-plus/master/img/code-action.gif)

### List of Code Actions

| Key                             | Name                                          | Ex. Before                   | Ex. After                                                                                                                                      |
| ------------------------------- | --------------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `block-state-sort-keys`         | Sort block state                              | -                            | To the order specified in [`datapack.lint.blockStateSortKeys`](https://github.com/SPGoding/datapack-language-server/wiki/blockStateSortKeys)   |
| `id-attribute-datafix`          | Update this attribute name to 1.16            | `"generic.maxHealth"`        | `"generic.max_health"`                                                                                                                         |
| `id-complete-default-namespace` | Complete default namespace                    | `foo`                        | `minecraft:foo`                                                                                                                                |
| `id-omit-default-namespace`     | Omit default namespace                        | `minecraft:foo`              | `foo`                                                                                                                                          |
| `nbt-compound-sort-keys`        | Sort NBT compound tag                         | -                            | To the order specified in [`datapack.lint.nbtCompoundSortKeys`](https://github.com/SPGoding/datapack-language-server/wiki/nbtCompoundSortKeys) |
| `nbt-uuid-datafix`              | Update this UUID to 1.16                      | `{UUIDMost:1L,UUIDLeast:2L}` | `{UUID:[I;0,1,0,2]}`                                                                                                                           |
| `selector-sort-keys`            | Sort selector argument                        | -                            | To the order specified in [`datapack.lint.selectorSortKeys`](https://github.com/SPGoding/datapack-language-server/wiki/selectorSortKeys)       |
| `string-double-quote`           | Quote this string with double quotation marks | `'foo'`                      | `"foo"`                                                                                                                                        |
| `string-single-quote`           | Quote this string with single quotation marks | `"foo"`                      | `'foo'`                                                                                                                                        |
| `string-unquote`                | Unquote this string                           | `"foo"`                      | `foo`                                                                                                                                          |
| `vector-align-0.0`              | Align this vector to block origin             | `1.2 3 4`                    | `1.2 3.0 4.0`                                                                                                                                  |
| `vector-align-0.5`              | Align this vector to block center             | `1.2 3 4`                    | `1.2 3.5 4.5`                                                                                                                                  |

## New Features Settings

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Features-Settings

You can now turn off unwanted features provided by DHP in settings.

| Key                                      | Description                                                              |
| ---------------------------------------- | ------------------------------------------------------------------------ |
| `datapack.features.codeActions`          | Quickfixes and refactor actions.                                         |
| `datapack.features.colors`               | Color information for `dust` particles and certain NBT values.           |
| `datapack.features.completions`          | Code suggestions and completions.                                        |
| `datapack.features.documentHighlighting` | Highlight relevant words when you hover your cursor on them.             |
| `datapack.features.documentLinks`        | Resolving namespaced IDs as links which you can click on.                |
| `datapack.features.foldingRanges`        | Folding ranges.                                                          |
| `datapack.features.formatting`           | Formatting.                                                              |
| `datapack.features.hover`                | Hover information.                                                       |
| `datapack.features.semanticColoring`     | Semantic coloring.                                                       |
| `datapack.features.selectionRanges`      | Selection ranges. To be honest, even myself don't know what this is.     |
| `datapack.features.signatures`           | The signature information which shows the syntax of the current command. |

## New Envionment Options

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Env-Options

Four new environment options were added in this version: `env.dataSource`, `env.dependsOnVanilla`, `env.exclude`, and `env.include`.

### `dataSource`

The download source of the completion data.

#### Available options

- `"GitHub"`: (Default) Download those data from `raw.githubusercontent.com`.
- `"码云"`: Download those data from `gitee.com`. You can choose this if `raw.githubusercontent.com` is blocked 
  in your country/region.

### `dependsOnVanilla`

Whether this datapack depends on the vanilla datapack or not. If this option is enabled,
completions for the corresponding data of the vanilla datapack will be provided.

#### Available options

- `true`: (Default) Enable.
- `false`: Disable.

### `exclude`

Files that should be excluded from validation. Each string in this array will be interpreted as a 
[glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)) to test the 
[relative file paths](https://en.wikipedia.org/wiki/Path_(computing)#Absolute_and_relative_paths) 
from the root of the datapack.

#### Example

```json
{
    "datapack.env.exclude": [
        "data/spgoding/functions/generated/**/*.mcfunction"
    ]
}
```

This will make the language server not validate any `mcfunction` files under the 
`data/spgoding/functions/generated/` directory.

### `include`

Files that should be included from validation. Each string in this array will be interpreted as a 
[glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)) to test the 
[relative file paths](https://en.wikipedia.org/wiki/Path_(computing)#Absolute_and_relative_paths) 
from the root of the datapack.  

This option takes priority over `exclude`.

#### Example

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

## New `#alias` comment

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Alias-Comment

`#alias` comments are a way to define a string that will be shown in the completion list which will 
insert a different value when selected.

Syntax: `#alias <parser: string> <alias: string> <value: string>`

![alias-comments](https://raw.githubusercontent.com/SPGoding/vscode-datapack-helper-plus/master/img/alias-comments.gif)

## New `#define` comment

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Define-Comment

Apart from the exsiting `#define` types, a new type `score_holder` was added. 

`score_holder` is similar to `entity`, but it will only be suggested for entity arguments that are score holders.   

![define-score_holder](https://i.imgur.com/fDDVi6c.gif)

## Support `/attribute` command

The [`/attribute`](http://minecraft.gamepedia.com/Commands/attribute) command added in 
[_Minecraft: Java Edition_ 20w17a](https://minecraft.gamepedia.com/Java_Edition_20w17a) was supported.

# 🐛 Bugfixes

Notable fixes:

- [#364](https://github.com/SPGoding/datapack-language-server/issues/364) - Missing some gamerules.
- [#415](https://github.com/SPGoding/datapack-language-server/issues/415) - The language server suspends because of unclosed NBT array tags.
- [#427](https://github.com/SPGoding/datapack-language-server/issues/427) - Settings don't update promptly after changed.
- Various completion bugs of escaping.
- Various formatter bugs.
- Various known and unknown NBT bugs.
- Various text component bugs.

See all known 32 bugs that are fixed in 2.0.0: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3A%22Release+2.0.0%22+label%3A%22%F0%9F%90%9B+bug%22+).

# 🕙 Future Plans

See all backlogged issues: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3ABacklog+is%3Aopen).

# 💛 Thank You

A big _thank you_ goes to these wonderful people! (sorted by the Unicode of names)

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tr>
    <td align="center"><a href=""><img src="https://cdn.discordapp.com/avatars/136741373003956224/fb81857fc2e65f6579451ddec680d1db.png?size=256" width="64px;" alt=""/><br /><sub><b>឵!Onnowhere</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/376" target="_blank" title="Bug reports">🐛 #376</a></td>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=1316165"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=1316165&size=middle" width="64px;" alt=""/><br /><sub><b>00ll00</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/408" target="_blank" title="Bug reports">🐛 #408</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/422" target="_blank" title="Bug reports">🐛 #422</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/Arcensoth"><img src="https://avatars2.githubusercontent.com/u/1885643?s=460&u=6c40bfd2701329a442810831d3a2cf954c8cf5de&v=4" width="64px;" alt=""/><br /><sub><b>Arcensoth</b></sub></a></td><td align="left"><a href="https://github.com/Arcensoth/mcdata" target="_blank" title="Dependency">⬆️ Maintains mcdata repository</a></td>
    <td align="center"><a href="https://github.com/ChenCMD"><img src="https://avatars2.githubusercontent.com/u/46134240?s=400&u=ca934b86e5189ea9c598a51358571e777e21aa2f&v=4" width="64px;" alt=""/><br /><sub><b>ChenCMD</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/358" target="_blank" title="Ideas, Planning, and Feedback">✨ #358</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/368" target="_blank" title="Bug reports">🐛 #368</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/369" target="_blank" title="Bug reports">🐛 #369</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/379" target="_blank" title="Bug reports">🐛 #379</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/409" target="_blank" title="Bug reports">🐛 #409</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/411" target="_blank" title="Bug reports">🐛 #411</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/413" target="_blank" title="Bug reports">🐛 #413</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/417" target="_blank" title="Bug reports">🐛 #417</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/423" target="_blank" title="Bug reports">🐛 #423</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/424" target="_blank" title="Bug reports">🐛 #424</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/430" target="_blank" title="Bug reports">🐛 #430</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/443" target="_blank" title="Bug reports">🐛 #443</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/457" target="_blank" title="Bug reports">🐛 #457</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/459" target="_blank" title="Bug reports">🐛 #459</a><br><a href="https://github.com/SPGoding/datapack-language-server/commits?author=ChenCMD" target="_blank" title="Localization">🌍 for Japanese (ja)</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=844249"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=844249&size=middle" width="64px;" alt=""/><br /><sub><b>Cjsah_</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/437" target="_blank" title="Bug reports">🐛 #437</a><br><a href="https://github.com/SPGoding/datapack-json/issues/40" target="_blank" title="Bug reports">🐛 SPGoding/datapack-json#40</a></td>
    <td align="center"><a href="https://afdian.net/u/da477488928011ea8ea552540025c377"><img src="https://pic1.afdiancdn.com/default/avatar/avatar-purple.png?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>ColorRain_Tree</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">💛 <span style="color:gold;">(＃°Д°)</span></a></td>
  </tr>
  <tr>
    <td align="center"><a href=""><img src="https://cdn.discordapp.com/avatars/287675064634179594/a8bbe21ac1e4af1a44597f2d760efca6.png?size=256" width="64px;" alt=""/><br /><sub><b>Ellivers</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/442" target="_blank" title="Bug reports">🐛 #442</a></td>
    <td align="center"><a href=""><img src="https://camo.githubusercontent.com/e36bd065c49b5d8942f4d7b8788a3a5e8b1b6c90/68747470733a2f2f322e67726176617461722e636f6d2f6176617461722f32626664636334353931663439626231366531303134653966623036653266663f643d68747470732533412532462532466769746875622e6769746875626173736574732e636f6d253246696d6167657325324667726176617461727325324667726176617461722d757365722d3432302e706e6726723d6726733d3634" width="64px;" alt=""/><br /><sub><b>Feierwoerx</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/commits?author=Feierwoerx" target="_blank" title="Localization">🌍 for German (de)</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/Foobin"><img src="https://avatars0.githubusercontent.com/u/22305295?s=460&v=4" width="64px;" alt=""/><br /><sub><b>Foobin</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/398" target="_blank" title="Bug reports">🐛 #398</a></td>
    <td align="center"><a href=""><img src="https://cdn.discordapp.com/avatars/165678950628982784/3f1093ec653cd58b363e084ef8d0239e.png?size=256" width="64px;" alt=""/><br /><sub><b>Jerozgen</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/364" target="_blank" title="Bug reports">🐛 #364</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/365" target="_blank" title="Bug reports">🐛 #365</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://afdian.net/@k_bai"><img src="https://pic1.afdiancdn.com/user/f34c5d62954411e8948a52540025c377/avatar/a08952a177bcf9aa806e710c0d695dc3_w719_h720_s657.jpg?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>K_bai</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a></td>
    <td align="center"><a href="https://github.com/Misode"><img src="https://avatars1.githubusercontent.com/u/17352009?s=460&u=2813225036a78ea0c585fa5f9150d448c3a8ff8e&v=4" width="64px;" alt=""/><br /><sub><b>Misode</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/238" target="_blank" title="Ideas, Planning, and Feedback">✨ #238</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/375" target="_blank" title="Bug reports">🐛 #375</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/384" target="_blank" title="Bug reports">🐛 #384</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/386" target="_blank" title="Bug reports">🐛 #386</a></td>
  </tr>
  <tr>
    <td align="center"><a href=""><img src="https://avatars2.githubusercontent.com/u/12068027?v=4" width="64px;" alt=""/><br /><sub><b>MulverineX</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/401" target="_blank" title="Bug reports">🐛 #401</a></td>
    <td align="center"><a href=""><img src="https://cdn.discordapp.com/avatars/342059161426591745/54b479e081dbc77474e355b512c09961.png?size=256" width="64px;" alt=""/><br /><sub><b>Red_Bones</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-json/issues/41" target="_blank" title="Bug reports">🐛 SPGoding/datapack-json#41</a></td>
  </tr>
  <tr>
    <td align="center"><a href=""><img src="https://avatars3.githubusercontent.com/u/1260418?s=460&u=546b2be73fcee3556d1dcb0fb8e63245083789e1&v=4" width="64px;" alt=""/><br /><sub><b>ShoukaSeikyo</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/451" target="_blank" title="Bug reports">🐛 #451</a></td>
    <td align="center"><a href="https://github.com/Yurihaia"><img src="https://avatars3.githubusercontent.com/u/17830663?s=400&u=4959d74e027642f5a207dcd5e112005c5932b844&v=4" width="64px;" alt=""/><br /><sub><b>Yurihaia</b></sub></a></td><td align="left"><a href="https://github.com/Yurihaia/mc-nbtdoc" target="_blank" title="Dependency">⬆️ Maintains mc-nbtdoc repository</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=10240"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=10240&size=middle" width="64px;" alt=""/><br /><sub><b>kakagRou</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a></td>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=497461"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=497461&size=middle" width="64px;" alt=""/><br /><sub><b>liudaifeng55</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/453" target="_blank" title="Bug reports">🐛 #453</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=1670389"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=1670389&size=middle" width="64px;" alt=""/><br /><sub><b>martin_zzy</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/353" target="_blank" title="Bug reports">🐛 #353</a></td>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=2905154"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=2905154&size=middle" width="64px;" alt=""/><br /><sub><b>missinggo</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/438" target="_blank" title="Bug reports">🐛 #438</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/439" target="_blank" title="Bug reports">🐛 #439</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/469" target="_blank" title="Ideas, Planning, and Feedback">✨ #469</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/mathaym25"><img src="https://avatars2.githubusercontent.com/u/35702771?s=460&u=393d01acff13df6e83beb953bd6f916f514f5141&v=4" width="64px;" alt=""/><br /><sub><b>mathaym25</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/382" target="_blank" title="Ideas, Planning, and Feedback">✨ #382</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/385" target="_blank" title="Bug reports">🐛 #385</a></td>
    <td align="center"><a href=""><img src="https://cdn.discordapp.com/avatars/416799672674418710/d6b90e26cf0f2be0aeaa321916311db2.png?size=256" width="64px;" alt=""/><br /><sub><b>ncfumction</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/376" target="_blank" title="Bug reports">🐛 #376</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/392" target="_blank" title="Bug reports">🐛 #392</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/393" target="_blank" title="Ideas, Planning, and Feedback">✨ #393</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/shurik204"><img src="https://avatars2.githubusercontent.com/u/43310372?s=460&u=91bc2eb7213cd4580be5de984f7f920397217103&v=4" width="64px;" alt=""/><br /><sub><b>shurik204</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/455" target="_blank" title="Bug reports">🐛 #455</a></td>
    <td align="center"><a href="https://github.com/Icy9ptcl"><img src="https://avatars2.githubusercontent.com/u/22657582?s=460&u=9d66b30e209daf7c5fe39373207f86a799173797&v=4" width="64px;" alt=""/><br /><sub><b>ひろ at Github</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/475" target="_blank" title="Bug reports">🐛 #475</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://afdian.net/u/43f152b898b511e8b5f552540025c377"><img src="https://pic1.afdiancdn.com/user/43f152b898b511e8b5f552540025c377/avatar/b35473b4f5d00311d3a3cabef38c60fd_w640_h640_s24.jpg?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>酱香卤鹅</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a></td>
    <td align="center"><a href="https://afdian.net/@LTCat"><img src="https://pic1.afdiancdn.com/user/df2dfad2960911e89c5252540025c377/avatar/31c78ee63d5dce8ac4848c837fb04204_w160_h160_s35.jpg?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>龙腾猫跃</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a></td>
  </tr>
</table>

<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind are welcome!

## Looking to contribute?

Thanks a lot! Please check [the contributing guide](https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md) to learn more about how to contribute!
