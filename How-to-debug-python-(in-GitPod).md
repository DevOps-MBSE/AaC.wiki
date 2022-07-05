1. Open the repo/branch you want to work in.
1. Hit the F1 button to open a command pallet.
1. Type/select "Open workspace from file"
1. In the file selector, choose "/workspace/AaC/.vscode/python.code-workspace"

The IDE will "restart" and will be configured as if the python directory is the root.  You can now use the debugger, unit test tools, etc.

If you need to actually debug an `aac` command line execution:
1. Click the "hamburger menu" in the top left.
1. Select File->Open
1. Select the "/workspace/AaC/.vscode/python.code-workspace" file.
1. Copy an entry in the Launch->Configurations portion of the JSON and edit it to run the command you want.
1. Be sure to give it a unique name.

Now you can select that unique name from the debug screen and run the command in the debugger.

Additionally, if you just want to run a test from the terminal you can use `nose2' followed by the "dot path" to the test file.
For example:  `nose2 tests.lang.test_references`