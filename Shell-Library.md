Shell library allows to read from user input and control terminal.

## Include
Require the library with the following code:
```lua
local shell = require("shell")
```

## Methods
Name | Description
---- | -----------
`getCursor()` | Return x and y position of the cursor
`setCursor(x, y)` | Set the x and y position of the cursor
`clear()` | Clear the terminal and set cursor position to [1, 1]
`getKeyboard()` | Return the keyboard address the terminal is listening from
`getScreen()` | Return the screen address the terminal is printing to
`parse(t)` | Parse options from an argument table, returns `arguments, options`
`resolve(path)` | Resolve a local (or absolute) file using PATH, PWD and PATHEXT
`write(obj)` | Write an object to terminal output
`getAliases([cmd])` | If cmd argument is given, return the aliases corresponding to the command, otherwise returns all aliases.
`getCommand(alias)` | Get command corresponding to an alias
`addAlias(alias, cmd)` | Add an alias to the command cmd
`parseCL(cl)` | Used internally fro command line interfaces
`fileAutocomplete(s, sp)` | Autocompleter using filesystem
`appendRead(s)` | Append s to the string currently being read
`autocompleteFor(input, autocompleter)` | Compute the available autocomplete options from current input and autocompleter.
[`read([options])`](https://github.com/zenith391/Fuchas/Shell-Library#readoptions) | Read from terminal with optional options.

### `read([options])`
Options:  
- `history`: The shell history to use, if not provided it will use the global history.
