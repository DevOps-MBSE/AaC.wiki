This wiki page is set-up containing information about possible AaC features and capabilities for writing a VSCode Language Server plugin, and what it would take to bring that functionality to AaC.

The VSCode docs include a [Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide) that describes Language Servers and Clients and how they interoperate.

&nbsp;
# Capabilities

This section focuses on what capabilities VSCode Language Server extensions provide and how we might leverage those capabilities to provide language features for AaC users.

## Completion

Provide possible completion items at the specified text document position. This could be function names, variable names, etc.

## Context

Provide contextual information about the item at the specified text document position. This can include signature information, symbol locations, etc.

## Formatting

Provide the ability to format documents, regions of code, etc.

## Navigation

Several facilities exist for jumping to different parts of the code including jump to definition, implementation, declaration, etc.

## Refactoring

Depending on the language and its needs, refactoring options such as renaming symbols, etc can be available.

## Validation

Provide information regarding the validity of a specific file, based on the language compiler, interpreter, etc.

&nbsp;
# Technical Requirements

## Language Server

Any programming language can be used to implement a language server and, commonly, the language for which the server is being implemented is usually used. For example, a Python language extension might likely be implemented in Python. That said, this isn't a requirement - as long as the server can communicate with the VSCode client using [JSON-RPC](https://www.jsonrpc.org/specification), it will work.

## Language Client

The language client is a standard VSCode extension which, it seems, would need to be written using JavaScript/TypeScript.

&nbsp;
# Technical Considerations

## Single-Language Server

A single language server is intended to provide the aformentioned capabilities for a single language corresponding to a specific file.

## Multi-Language Server

A multi-language server provides completion, highlighting, etc for multiple languages in the same file. A common case where a multi-language server would be needed is when writing CSS and/or JavaScript inside an HTML file. More closely related to AaC, we might think of including Jinja templating constructs in an AaC YAML file.

&nbsp;
# High-Level Implementation

High-level suggestions for implementation of a language server plugin include:

- Create a VSCode Plugin to act as the [client](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide#explaining-the-language-client).
- Create a module in the AaC project that will act as the server interface (recommend using [pygls](https://github.com/openlawlibrary/pygls) for this).

&nbsp;
# Resources

## Documentation

- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)
- [Language Extensions Overview](https://code.visualstudio.com/api/language-extensions/overview)
- [Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide)
- [Programmatic Language Features](https://code.visualstudio.com/api/language-extensions/programmatic-language-features)

## Examples

- [lsp-sample](https://github.com/microsoft/vscode-extension-samples/tree/main/lsp-sample)
- [lsp-sample: server.ts](https://github.com/microsoft/vscode-extension-samples/blob/main/lsp-sample/server/src/server.ts)
- [lsp-multi-server-sample](https://github.com/microsoft/vscode-extension-samples/tree/main/lsp-multi-server-sample)
- [github: lextm/ansi-c-antlr](https://github.com/lextm/ansi-c-antlr)
- [github: lextm/vscode-ansic](https://github.com/lextm/vscode-ansic)

## Videos

- [Extending VSCode: Write Your Own Language Server in VSCode](https://www.youtube.com/watch?v=H0p7tcUuJm0)
- [How to Code a VSCode Extension](https://www.youtube.com/watch?v=a5DX5pQ9p5M)
- [Beyond LSP: Getting Your Language into Theia and VS Code](https://www.youtube.com/watch?v=ESRk7NmCDFA)
- [How Hard Can It Be? Writing a LSP Server, Episode 1](https://www.youtube.com/watch?v=tlrSQiwvhi0)
- [Learning the Language Server Protocol w/ Camilo Payan](https://www.youtube.com/watch?v=CJQqDdKl5TE)
