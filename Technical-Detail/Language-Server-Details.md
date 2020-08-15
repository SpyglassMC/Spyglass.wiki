As a language server, you can simply implement the features provided by the datapack-language-server on any other modern editors. Here are all the technical details you may concern.

- [Integrate](#integrate)
- [Server Capabilities](#server-capabilities)
- [Client Requirements](#client-requirements)
    - [Custom Messages](#custom-messages)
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

# Server Capabilities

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
    - ⚠️ Available [commands](Commands)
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
    - ⚠️ Semantic [legend](Semantic-Coloring)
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
    - ⚠️ Here is a list of files that _should_ be watched; glob patterns are relative from the root of workspace folders.
        - `**/data/**/*.{json,mcfunction,nbt}`: Should trigger create event, change event, and delete event.
        - `**/{data,pack.mcmeta}`: Should trigger create event and delete event. When events for these entries are received, the language server will start re-detecting data packs. The client _should not_ send change events for these entries, otherwise it would make the language server laggy.
- ✅ Workspace
    - ✅ Multi-root workspace.
    - ✅ [`workspace/didChangeWorkspaceFolders`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#workspace_didChangeWorkspaceFolders)

# Client Requirements

The language server expects the client to only send messages for documents of language ID `mcfunction`, certain JSON files, and `pack.mcmeta`:

```json
{
    "documentSelector": [
        { "language": "mcfunction" },
        { "scheme": "file", "pattern": "**/pack.mcmeta" },
        { "scheme": "file", "pattern": "**/data/*/*/**/*.json" }
    ]
}
```

However, if your client doesn't support the `pattern` selector, you _may_ send all requests of language ID `json` to the language server. Hopefully the server can handle them correctly for you.

```json
{
    "documentSelector": [
        { "language": "mcfunction" },
        { "language": "json" }
    ]
}
```

The client _must not_ throw exceptions when it receives the following messages from the server:

- [`window/showMessage`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#window_showMessage)
- [`window/showMessageRequest`](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#window_showMessageRequest)

Also, the client _may_ somehow provide supports for stuff marked as ⚠️ in the [Server Capabilities section](#server-capabilities) to enjoy full features provided by the server.

## Custom Messages

The client _may_ provide support for the following custom messages that are sent from the server to the client:

<!-- - `spgoding/datapack/attachCss` request: attach CSS code to specific texts to change their styles. All former attached CSS should be wiped when the client receives this request.
    - `uri`: The URI of the text document where the CSS is attached.
    - `attach`: An array of CSS elements to attach.
        - _(An object)_
            - `range`: A LSP [range](https://microsoft.github.io/language-server-protocol/specification#range). The range that the CSS should be applied to.
            - `css`: A string. The CSS code that should be attached to the range. -->
- `spgoding/datapack/checkServerVersion` notification: check if the version where the language server was started last time is older than current version. If so, the client _may_ show an information box indicating the user.
    - `currentVersion`: A string. The current version of the language server.
    - `title`: A string. If the client decides to show an information box, this title _may_ be used.
    - `action`: A string. If the client decides to show an information box, this action _may_ be used as the title of the action button.
    - `url`: A string. If the client decides to show an information box, clicking the action button _may_ open this URL.

## Initialization options

- `globalStoragePath`: (Optional) A string. Should be a path to a folder where the language server can store _global_ cache files, like the block definitions, registries, and nbtdocs for _Minecraft_. The folder doesn't need to exist, but the client _must_ ensure that the server has the permission to create, read, and write to that folder. If not specified, the language server will use the platform-specific [appdata-path](https://www.npmjs.com/package/appdata-path) for the `spgoding.datapack-language-server` APP name.
- `storagePath`: (Optional) A string. Should be a path to a folder where the language server can store _workspace-specific_ cache file. The folder doesn't need to exist, but the client must ensure that the server has the permission to create, read, and write to that folder. If not specified, the cache file won't be saved and the language server need to generate it every time it starts.
- `localeCode`: (Optional) A string, defaults to `en`. Should be a locale code that the server could use when the `datapack.env.language` setting is set to `Default`. A list of acceptable locale codes can be fond [here](Locale-Codes).
- `customCapabilities`: (Optional) An object which indicates the server what custom messages does the client support.
    <!-- - `attachCss`: (Optional) If the client supports the custom `spgoding/datapack/attachCss` request. -->
    - `checkServerVersion`: (Optional) If the client supports the custom `spgoding/datapack/checkServerVersion` notification.

## Settings

If the client indicates that it supports the `workspace/configuration` request, the response for it _must_ follow the `Config` interface in [`src/types/Config.ts`](https://github.com/SPGoding/datapack-language-server/blob/master/src/types/Config.ts).

# References

- [vscode-json-languageserver](https://github.com/vscode-langservers/vscode-json-languageserver)

# History

| Version                                                                                | Description                                                                                                                                                                                    |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ?                                                                                      | ?                                                                                                                                                                                              |
| [3.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-3.0.0) | Supported `textDocument/declaration` request on server.<br>Both `storagePath` and `globalStoragePath` are no longer required in the initialization options.<br>Added `localeCode` and `customCapabilities` initialization options.<br>The prefix for custom messages is changed from `datapackLanguageServer/` to `spgoding/datapack/`. |
| [3.0.1](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-3.0.0) | Files with the `.nbt` extension should also be watched on client. |
