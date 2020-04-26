Datapack Helper Plus, a VSCode extension, is also an NPM package published at [npmjs.com](https://www.npmjs.com/), served as a [language server](https://langserver.org/) for Minecraft datapacks.

Since it's a language server, you can simply implement the features provided by DHP on any other modern editors. Here are all the technical details you may concern.

- [Integrate](#integrate)
- [Capabilities](#capabilities)
    - [Server Capabilities](#server-capabilities)
    - [Client Requirements](#client-requirements)
- [Configuration](#configuration)
    - [Initialization options](#initialization-options)
    - [Settings](#settings)
- [References](#references)

# Integrate

Check out [this page](https://microsoft.github.io/language-server-protocol/implementors/tools/) to see if there's already an LSP client integration available.

You can also launch the language server as a command and connect to it. For that, install the [datapack-language-server](https://www.npmjs.com/package/datapack-language-server) npm module:

```
npm i -g datapack-language-server
```

Start the language server with the `datapack-language-server` command.

# Capabilities

## Server Capabilities

The language server supports request on documents of language id `mcfunction` and `json`.
- There's no specification for `mcfunction` files. The language server tries it best to imitate how _Minecraft_: Java Edition behaves. All inconsistencies are considerd as bugs of either the language server or _Minecraft_, and should be reported at either [Issues](https://github.com/SPGoding/datapack-language-server/issues) or [Mojira](https://bugs.mojang.com/projects/MC/summary).
- Only JSON files under specific directories can be handled by the language server. The supports come from [`vscode-json-languageservice`](https://github.com/Microsoft/vscode-json-languageservice) package.
    - [Advancements](https://minecraft.gamepedia.com/Advancements): `data/*/advancements/**.json`.
    - [Loot tables](https://minecraft.gamepedia.com/Loot_table): `data/*/loot_tables/**.json`.
    - [Predicates](https://minecraft.gamepedia.com/Predicate): `data/*/predicates/**.json`.
    - [Recipes](https://minecraft.gamepedia.com/Recipe): `data/*/recipes/**.json`.
    - [Tags](https://minecraft.gamepedia.com/Tag): `data/*/tags/{block,entity_types,fluids,functions,items}/**.json`.

The language server protocol consists of a number of capabilities. Here's a list of capabilities that are implemented by the language server.

- ✅ Call hierarchy provider
    - ✅ [`textDocument/prepareCallHierarchy`]()
    - ✅ [`callHierarchy/incomingCalls`]()
    - ✅ [`callHierarchy/outgoingCalls`]()
- ✅ Color provider
    - ✅ [`textDocument/documentColor`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentColor)
    - ✅ [`textDocument/colorPresentation`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_colorPresentation)
- ☑️ Completion provider
    - ✅ [`textDocument/completion`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_completion)
    - ❌ [`completionItem/resolve`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#completionItem_resolve)
- ✅ Definition provider
    - ✅ [`textDocument/definition`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_definition)
- ☑️ Document formatting provider
    - ✅ [`textDocument/formatting`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_formatting)
    - ❌ [`textDocument/rangeFormatting`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_rangeFormatting)
    - ❌ [`textDocument/onTypeFormatting`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_onTypeFormatting)
- ✅ Document highlight provider
    - ✅ [`textDocument/documentHighlight`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentHighlight)
- ✅ Document link provider
    - ✅ [`textDocument/documentLink`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentLink)
- ✅ Execute command provider
    - ✅ [`workspace/executeCommand`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#workspace_executeCommand)
    - ⚠️ Available commands
        - `datapack.regenerateCache`: regenerate the cache file.
- ✅ Folding range provider
    - ✅ [`textDocument/foldingRange`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_foldingRange)
- ❌ Hover provider
    - ❌ [`textDocument/hover`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_hover)
- ✅ Reference provider
    - ✅ [`textDocument/references`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_references)
- ✅ Rename provider
    - ✅ [`textDocument/prepareRename`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_prepareRename)
    - ✅ [`textDocument/rename`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_rename)
- ✅ Selection range provider
    - ✅ [`textDocument/selectionRange`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_selectionRange)
- ☑️ Semantic tokens provider
    - ✅ [`textDocument/semanticTokens`]()
    - ✅ [`textDocument/semanticTokens/edits`]()
    - ❌ [`textDocument/semanticTokens/range`]()
    - ⚠️ Semantic legend: [#308](https://github.com/SPGoding/datapack-language-server/issues/308)
- ✅ Signature help provider
    - ✅ [`textDocument/selectionRange`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_selectionRange)
- ☑️ Text document sync
    - ✅ [`textDocument/didOpen`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_didOpen)
    - ✅ [`textDocument/didChange`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_didChange): Incremental update.
    - ✅ [`textDocument/willSave`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_willSave)
    - ❌ [`textDocument/willSaveWaitUntil`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_willSaveWaitUntil)
    - ❌ [`textDocument/didSave`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_didSave)
    - ✅ [`textDocument/didClose`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_didClose)
- ✅ Watch files
    - ✅ [`workspace/didChangeWatchedFiles`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#workspace_didChangeWatchedFiles)
    - ⚠️ Watched files
        - `data/**/*.{json,mcfunction}`
- ✅ Workspace
    - ✅ Multi-root workspace.
    - ✅ [`workspace/didChangeWorkspaceFolders`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#workspace_didChangeWorkspaceFolders)

## Client Requirements

The language server expects the client to only send requests and notifications for documents of language id `mcfunction` and certain `json`:

```typescript
{
    documentSelector: [
        { language: 'mcfunction' },
        { language: 'json', pattern: 'data/*/advancements/**.json' },
        { language: 'json', pattern: 'data/*/loot_tables/**.json' },
        { language: 'json', pattern: 'data/*/predicates/**.json' },
        { language: 'json', pattern: 'data/*/recipes/**.json' },
        { language: 'json', pattern: 'data/*/tags/{block,entity_types,fluids,functions,items}/**.json' }
    ]
}
```

The client _must_ have following capabilities:

- `datapackLanguageServer/checkVersion` notification: check if the version where the language server was started last time is older than current version. If so, the client _may_ show an information box indicating the user.
    - `currentVersion`: A string. The current version of the language server.
    - `title`: A string. If the client decides to show an information box, this title _should_ be used.
    - `action`: A string. If the client decides to show an information box, this action _should_ be used as the title of the action.
    - `url`: A string. If the client decides to show an information box, clicking the action _should_ open this url.
- [`textDocument/publishDiagnostics`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_publishDiagnostics)
- [`window/showMessage`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#window_showMessage)
- [`window/showMessageRequest`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#window_showMessageRequest)
- [`workspace/configuration`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#workspace_configuration)
- [`workspace/workspaceFolders`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#workspace_workspaceFolders)

Also, the client _should_ somehow provide supports for stuff marked as ⚠️ in the [Server Capabilities section](#server-capabilities) to enjoy full functionalities.

# Configuration

## Initialization options

- `globalStoragePath`: A string. Should be a path to a folder where the language server can store _global_ cache file, like the block definitions, registries, and nbtdocs for _Minecraft_. The folder doesn't need to exist, but the client must ensure that the server has the permission to create, read, and write to that folder.
- `storagePath`: A string. Should be a path to a folder where the language server can store _workspace-specific_ cache file. The folder doesn't need to exist, but the client must ensure that the server has the permission to create, read, and write to that folder.

## Settings

The client's response for the `workspace/configuration` request _must_ match the `Config` interface in [`src/types/Config.ts`](https://github.com/SPGoding/datapack-language-server/blob/master/src/types/Config.ts).

# References

- [vscode-json-languageserver](https://github.com/vscode-langservers/vscode-json-languageserver)
