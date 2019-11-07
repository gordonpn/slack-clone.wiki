# Coding style

Indent style is 2 spaces.

The maximum line length is 80 characters, any more, the developer should find a way to make it shorter.

If you use Visual Studio Code, please download the [Editor Config extension](https://marketplace.visualstudio.com/items?itemName=chrisdias.vscodeEditorConfig) to make use of the `.editorconfig` file for this purpose. WebStorm users do not need to worry about that.

Chained methods are indented and on a new line (unless they are short).

A space before an opening curly brace and no space before an opening parenthesis.

JSONs are pretty printed when they contain more than 2 lines.

Commented code is not allowed.

# Naming convention

JavaScript class names are all lowercase, except Models and React Components and React unit tests.

Names must be descriptive, are dot separated, and states the purpose of the class, e.g. `users.controllers.js` 

Variable names must also be description and in lowercase.
