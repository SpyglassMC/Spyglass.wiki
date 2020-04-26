You can build this extension yourself to experience the latest features ~~and bugs~~ without [donating](https://patreon.com/SPGoding).

# Install Node.js

[Node.js](https://nodejs.org) is the runtime required for building the language server.

You can download it from the official website: https://nodejs.org/en/download. LTS version should be good enough.

# Clone the Repository

You can clone the repository if you have [Git](https://git-scm.com) installed:

```
git clone https://github.com/SPGoding/datapack-language-server.git
```

Alternatively, you can just click [here](https://github.com/SPGoding/datapack-language-server/archive/master.zip) to download a zip file containing all the code.

# Install vsce

> [vsce](https://github.com/Microsoft/vsce), short for "Visual Studio Code Extensions", is a command-line tool for packaging, publishing and managing VS Code extensions.
> -- [VS Code's documentation](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)

You can install vsce by running:

```
npm install -g vsce
```

# Build

Run command line in the root directory of your local repository:

```
npm i
npm run build
vsce package
```

After a few minutes, you will get a packaged extension named `datapack-language-server-VERSION.vsix` in the root directory. You can now [install the vsix file](Install-VSIX) to play with the latest features and bugs!
