- [What's the point?](#sec-1)
  - [VSCode `CustomEditor` or `CustomTextEditor` API](#sec-1-1)
    - [The `CustomTextEditor` API](#sec-1-1-1)
    - [The `CustomEditor` API](#sec-1-1-2)
    - [Which one to actually use](#sec-1-1-3)
    - [How to use it](#sec-1-1-4)
  - [Standard REST API](#sec-1-2)
    - [Flask](#sec-1-2-1)
    - [FastAPI](#sec-1-2-2)
    - [Django Rest Framework](#sec-1-2-3)
    - [General Resources](#sec-1-2-4)
  - [WebAssembly API](#sec-1-3)
    - [CPython](#sec-1-3-1)
    - [Pyodide](#sec-1-3-2)
    - [General Resources](#sec-1-3-3)


# What's the point?<a id="sec-1"></a>

To support visualizing AaC definitions using Visual Studio Code's `CustomEditor` or `CustomTextEditor` (see [here](https://code.visualstudio.com/api/extension-guides/custom-editors#customeditor-vs-customtexteditor)) we need to have a way for the editor to interact with the AaC Python package so that it can perform CRUD operations on the definition from the editor.

Along these lines, we have a couple options when it comes to allowing the chosen editor to interact with the AaC Python package:

1.  A standard REST API
2.  A WebAssemly API

It goes without saying that each of these options have their benefits and drawbacks which (we will discuss below) so the primary criteria we will use to evaluate these options will be as follows:

| Criteria      | Question to answer                                                                                                                                                                                                                                    | Scale |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------|
| Documentation | What is the availability of technical documentation available for the specified approach? What is the quality of that documentation?                                                                                                                  | 1-10  |
| Flexibility   | How much flexibility does the option allow for making changes and adapting to new information when we get feedback from users, etc.?                                                                                                                  | 1-10  |
| Maturity      | How long has the project been in development? Will we run into issues that arise as a result of the project not having seen much use?                                                                                                                 | 1-10  |
| Complexity    | How involved will it be to set up something simple (i.e. a "hello world" style application)? Will a junior developer be able to hit the ground running, or will they have to spend days/weeks getting up to speed before being able to be productive? | H/M/L |

The criteria will be evaluated on a scale from 1 to 10 where 1 means the the approach does not lend itself to that criteria, 5 means the approach is neutral, and 10 means that criteria is met abundantly.

A quick example, for documentation of a REST API the score could reasonably come in around an 8 or 9 when considering documentation because there are numerous examples and resources of REST APIs. If there are examples of using REST APIs with VSCode extensions, that would further increase the score.

## VSCode `CustomEditor` or `CustomTextEditor` API<a id="sec-1-1"></a>

### The `CustomTextEditor` API<a id="sec-1-1-1"></a>

-   Uses VSCode's standard [TextDocument](https://code.visualstudio.com/api/references/vscode-api#TextDocument) as the underlying data model.
-   Used for text-based file types.
-   Easier to implement because VSCode already knows how to do many operations for text-based files.

### The `CustomEditor` API<a id="sec-1-1-2"></a>

-   Uses a custom data model to represent the document.
-   Used for binary file formats (e.g. images, audio, etc).
-   More complexity when implementing since we need custom implementation for certain operations (e.g. saving, backing up, etc).
    -   Complexity can be reduced if data model is read-only.

### Which one to actually use<a id="sec-1-1-3"></a>

Given AaC definitions are represented using YAML - it would make sense to use a `CustomTextEditor` for our custom editor implementation so we can take advantage of the functionality already provided by VSCode and so we don't have to come up with a new data model for the VSCode representation.

| Documentation | Flexibility | Maturity | Complexity |
|---------------|-------------|----------|------------|
| 8             | 8           | 9        | M          |

1.  Resources

    -   [VSCode Docs: Custom Editors](https://code.visualstudio.com/api/extension-guides/custom-editors): Documentation on implementing a custom editor.
        -   [VSCode Docs: CustomTextEditorProvider](https://code.visualstudio.com/api/references/vscode-api#CustomTextEditorProvider): Documentation on the `CustomTextEditorProvider`.
    -   [VSCode Docs: Webview API](https://code.visualstudio.com/api/extension-guides/webview): Documentation on the Webview API used for displaying customized web-based content as the view of a document.
    -   [GitHub - microsoft/vscode-extension-examples: custom editor example](https://github.com/microsoft/vscode-extension-samples/tree/main/custom-editor-sample): Example repository demonstrating how to implement a custom editor in a VSCode extension.

### How to use it<a id="sec-1-1-4"></a>

1.  Register the custom editor using the `customEditors` contribution point (see [here](https://code.visualstudio.com/api/references/contribution-points#contributes.customEditors)) in the extension's `package.json`.
2.  Register the [custom editor provider](https://code.visualstudio.com/api/references/vscode-api#CustomTextEditorProvider) with the expected view type when activating the extension (see [here](https://code.visualstudio.com/api/references/vscode-api#window.registerCustomEditorProvider) for the API call).
3.  Populate a provided `WebviewPanel` with HTML in the callback for `resolveCustomTextEdtior` (see [here](https://code.visualstudio.com/api/references/vscode-api#CustomTextEditorProvider)).
    -   This happens every time a custom editor is opened.
4.  Provide clean-up operations for the `onDidDispose` event (on the `WebviewPanel`) when a view is closed.

## Standard REST API<a id="sec-1-2"></a>

| Documentation | Flexibility | Maturity | Complexity |
|---------------|-------------|----------|------------|
| 9             | 10          | 10       | L          |

REST APIs are ubiquitous in software engineering and possibly the most common approach used when implementing a client-server application. It's clear, then, why implementing a REST API might be an attractive option. To implement a REST API with Python, we can use a variety of tools but in this article we will consider [Flask](http://flask.pocoo.org/), [FastAPI](https://fastapi.tiangolo.com/), and the [Django Rest Framework](http://www.django-rest-framework.org/).

### Flask<a id="sec-1-2-1"></a>

-   Microframework:
    -   Leaves many design choices to developers
    -   Increased flexibility
    -   Fewer dependencies
-   Handle HTTP requests and route them to the appropriate function.
-   Large extension ecosystem
-   Mature (first PyPI release 2010-04-16)

1.  Resources

    -   [REST API: Flask](https://realpython.com/api-integration-in-python/#flask)
    -   [Introduction to Flask](https://realpython.com/introduction-to-flask-part-1-setting-up-a-static-site/)
    -   [Flask Homepage](https://palletsprojects.com/p/flask/)
        -   [Flask Documentation](https://flask.palletsprojects.com/en/2.1.x/)
        -   [GitHub: pallets/flask](https://github.com/pallets/flask)
        -   [Snyk Security Report](https://snyk.io/vuln/pip:flask)

### FastAPI<a id="sec-1-2-2"></a>

-   Framework optimized for building APIs.
-   Python type hints
-   Built-in support for asynchronous operations
-   Code looks similar to Flask
-   Uses [Pydantic](https://pydantic-docs.helpmanual.io/) to represent and validate data (with structure)
-   New (first PyPI release 2018-12-08)

1.  Resources

    -   [REST API: FastAPI](https://realpython.com/api-integration-in-python/#fastapi)
    -   [Build APIs with FastAPI](https://realpython.com/fastapi-python-web-apis/)
    -   [FastAPI Documentation](https://fastapi.tiangolo.com/)
    -   [GitHub: tiangolo/fastapi](https://github.com/tiangolo/fastapi)
    -   [Snyk Security Report](https://snyk.io/vuln/pip:fastapi)

### Django Rest Framework<a id="sec-1-2-3"></a>

-   Requires an existing Django project
-   Lots of infrastructure to provide a simple
-   SQLite database is required

1.  Resources

    -   [REST API: Django Rest Framework](https://realpython.com/api-integration-in-python/#django-rest-framework)
    -   [Quickstart for Django Rest Framework](https://realpython.com/django-rest-framework-quick-start/)
    -   [Snyk Security Report](https://snyk.io/vuln/django)

### General Resources<a id="sec-1-2-4"></a>

-   [Building Python REST APIs](https://realpython.com/api-integration-in-python/#rest-and-python-building-apis)

## WebAssembly API<a id="sec-1-3"></a>

| Documentation | Flexibility | Maturity | Complexity |
|---------------|-------------|----------|------------|
| 5             | 8           | 3        | H          |

### CPython<a id="sec-1-3-1"></a>

-   Still [highly experimental](https://pythondev.readthedocs.io/wasm.html#status)

1.  Resources

    -   Wasm Status:
        -   [Network Stack](https://github.com/python/cpython/blob/main/Tools/wasm/README.md#network-stack): `asyncio` module not available.
        -   [Threading](https://github.com/python/cpython/blob/main/Tools/wasm/README.md#threading): not advised when building for browsers or with dynamic linking support due to performance/stability issues.
        -   [Miscellanious](https://github.com/python/cpython/blob/main/Tools/wasm/README.md#misc): Heap/Stack size limited; stdlib modules with dependencies on external libraries are currently unsupported
    -   [GitHub: ethanhs/python-wasm](https://github.com/ethanhs/python-wasm)
    -   [GitHub: bytecodealliance/wasmtime-py](https://github.com/bytecodealliance/wasmtime-py)

### Pyodide<a id="sec-1-3-2"></a>

-   Port of CPython to WebAssembly/Emscripten
-   Supports installing/running pure python packages in PyPI
-   Supports some packages that make use of C extensions
-   FFI for Python <-> JavaScript interaction
-   Full access to web APIs when used in a browser
-   Cannot install `aac` due to the following error: `ValueError: Couldn't find a pure Python 3 wheel for: 'coverage>=6.0', 'iteration-utilities>=0.11'`
-   Relatively new (first GitHub release 2018-11-07)
    -   Pyodide is not available on PyPI
    -   Pyodide can come from a CDN: see [here](https://pyodide.org/en/stable/usage/quickstart.html)

1.  Resources

    -   [Pyodide Documentation](https://pyodide.org/en/stable/)
    -   [GitHub: pyodide/pyodide](https://github.com/pyodide/pyodide)

### General Resources<a id="sec-1-3-3"></a>

-   [CPython Wasm README](https://github.com/python/cpython/blob/main/Tools/wasm/README.md)
-   [PythonDev: WASM](https://pythondev.readthedocs.io/wasm.html)
