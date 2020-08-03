As a language server, you can simply implement the features provided by the datapack-language-server on any other modern editors. Here are all the technical details you may concern.

- [Integrate](#integrate)
- [Capabilities](#capabilities)
    - [Server Capabilities](#server-capabilities)
    - [Client Requirements](#client-requirements)
- [Configuration](#configuration)
    - [Initialization options](#initialization-options)
    - [Settings](#settings)
- [References](#references)
- [History](#history)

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
- Only JSON files under specific directories can be handled by the language server. A complete list of glob patterns that match supported JSON files can be found [here](https://github.com/SPGoding/datapack-language-server/blob/master/src/utils/PathPatterns.ts).

The language server protocol consists of a number of capabilities. Here's a list of capabilities that are implemented by the language server.

- ✅ Call hierarchy provider
    - ✅ [`textDocument/prepareCallHierarchy`]()
    - ✅ [`callHierarchy/incomingCalls`]()
    - ✅ [`callHierarchy/outgoingCalls`]()
- ✅ Color provider
    - ✅ [`textDocument/documentColor`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentColor)
    - ✅ [`textDocument/colorPresentation`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_colorPresentation)
- ✅ Completion provider
    - ✅ [`textDocument/completion`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_completion)
    - ❌ [`completionItem/resolve`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#completionItem_resolve)
- ✅ Definition provider
    - ✅ [`textDocument/definition`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_definition)
- ✅ Declaration provider
    - ✅ [`textDocument/declaration`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_declaration)
- ✅ Document formatting provider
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
- ✅ Hover provider
    - ✅ [`textDocument/hover`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_hover)
- ✅ Reference provider
    - ✅ [`textDocument/references`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_references)
- ✅ Rename provider
    - ✅ [`textDocument/prepareRename`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_prepareRename)
    - ✅ [`textDocument/rename`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_rename)
- ✅ Selection range provider
    - ✅ [`textDocument/selectionRange`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_selectionRange)
- ✅ Semantic tokens provider
    - ✅ [`textDocument/semanticTokens`]()
    - ✅ [`textDocument/semanticTokens/edits`]()
    - ✅ [`textDocument/semanticTokens/range`]()
    - ⚠️ Semantic legend: [#308](https://github.com/SPGoding/datapack-language-server/issues/308)
- ✅ Signature help provider
    - ✅ [`textDocument/selectionRange`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_selectionRange)
- ✅ Text document sync
    - ✅ [`textDocument/didOpen`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_didOpen)
    - ✅ [`textDocument/didChange`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_didChange): Incremental update.
    - ❌ [`textDocument/willSave`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_willSave)
    - ❌ [`textDocument/willSaveWaitUntil`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_willSaveWaitUntil)
    - ❌ [`textDocument/didSave`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_didSave)
    - ✅ [`textDocument/didClose`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_didClose)
- ✅ Watch files
    - ✅ [`workspace/didChangeWatchedFiles`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#workspace_didChangeWatchedFiles)
    - ⚠️ Here is a list of files that should be watched; glob patterns are relative from the root of workspace folders.
        - `**/data/**/*.{json,mcfunction}`: Should trigger create event, change event, and delete event.
        - `**/{data,pack.mcmeta}`: Should trigger create event and delete event. When events for these entries are received, the language server will start re-detecting data packs. The client _should not_ send change events for these entries, otherwise it would make the language server laggy.
- ✅ Workspace
    - ✅ Multi-root workspace.
    - ✅ [`workspace/didChangeWorkspaceFolders`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#workspace_didChangeWorkspaceFolders)

## Client Requirements

The language server expects the client to only send requests and notifications for documents of language id `mcfunction` and certain other files:

```typescript
{
    documentSelector: [
        { language: 'mcfunction' },
        { scheme: 'file', pattern: '**/pack.mcmeta' },
        { scheme: 'file', pattern: '**/data/*/{advancements,dimension,dimension_type,functions,loot_tables,predicates,recipes,structures,tags,worldgen}/**/*.json' }
    ]
}
```

The client _must not_ throw errors when it receives the following notifications/requests:

- `datapackLanguageServer/checkVersion` notification: check if the version where the language server was started last time is older than current version. If so, the client _may_ show an information box indicating the user.
    - `currentVersion`: A string. The current version of the language server.
    - `title`: A string. If the client decides to show an information box, this title _should_ be used.
    - `action`: A string. If the client decides to show an information box, this action _should_ be used as the title of the action.
    - `url`: A string. If the client decides to show an information box, clicking the action _should_ open this url.
- [`window/showMessage`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#window_showMessage)
- [`window/showMessageRequest`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#window_showMessageRequest)

Also, the client _should_ somehow provide supports for stuff marked as ⚠️ in the [Server Capabilities section](#server-capabilities) to enjoy full features.

# Configuration

## Initialization options

- `globalStoragePath`: (Required) A string. Should be a path to a folder where the language server can store _global_ cache file, like the block definitions, registries, and nbtdocs for _Minecraft_. The folder doesn't need to exist, but the client must ensure that the server has the permission to create, read, and write to that folder.
- `storagePath`: (Optional) A string. Should be a path to a folder where the language server can store _workspace-specific_ cache file. The folder doesn't need to exist, but the client must ensure that the server has the permission to create, read, and write to that folder. If not specified, the cache file won't be saved and the language server need to generate it every time it starts.
- `localeCode`: (Optional) A string, defaults to `en`. Should be a locale code that the server could use when `datapack.env.language` is set to `Default` in the config.

## Settings

The client's response for the `workspace/configuration` request _must_ match the `Config` interface in [`src/types/Config.ts`](https://github.com/SPGoding/datapack-language-server/blob/master/src/types/Config.ts).

# References

- [vscode-json-languageserver](https://github.com/vscode-langservers/vscode-json-languageserver)

# History

| Version                                                                                | Description                                                                                            |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| ?                                                                                      | ?                                                                                                      |
| [3.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-3.0.0) | Supported `textDocument/declaration` request. `storagePath` is no longer required in initialization options. Added `localeCode` initialization option. |
