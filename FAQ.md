[Why do I have red underlines everywhere after updating to the latest version](#why-do-i-have-red-underlines-everywhere-after-updating-to-the-latest-version)?

## Why do I have red underlines everywhere after updating to the latest version?

Currently, the VSCode Arduino extension leverages the [C/C++ for Visual Studio Code](https://marketplace.visualstudio.com/VSCode) for language service and debugging. You can find the root cause and solutions from these links: [\[1\]](https://github.com/Microsoft/vscode-cpptools/blob/master/Documentation/LanguageServer/FAQ.md#why-do-i-have-red-underlines-everywhere-after-updating-to-the-latest-version), [\[2\]](https://github.com/Microsoft/vscode-cpptools/blob/master/Documentation/LanguageServer/FAQ.md#what-is-the-difference-between-includepath-and-browsepath-in-c_cpp_propertiesjson)

## Why my text in serial monitor output is encoded

Be aware of the baud rate setting at the status bar. Currently this value is default to 115200. You need change this value to match your device baud rate if needed.


