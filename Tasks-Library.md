Tasks library is a replacement for "shin32". It has been introduced in 0.5.0

Tasks library allows to create and manage processes.

## Include
Require the library with the following code:
```lua
local tasks = require("tasks")
```

## Methods
Name | Description
---- | -----------
`newProcess(name, func)` | Create a process named `name`. `func` is the function the process will execute in a coroutine. This returns the [process object](https://github.com/zenith391/Fuchas/wiki/Tasks-Library#Process-Object).
`getCurrentProcess()` | Returns the current process object. `nil` if no process (only the case during boot)
`getProcess(pid)` | Get a [process object](https://github.com/zenith391/Fuchas/wiki/Tasks-Library#Process-Object) from PID
`safeKill(proc)` or `kill(proc)` | Safely kills the process, if a safe kill handler (see below) is set, then it runs it and kill process depending on result (bypass if it does). Else it calls `kill(proc)`.
`unsafeKill(proc)` | Unsafely kills the process.
`getActiveProcesses()` | Returns the number of active processes (same as `#shin32.getProcesses()`.
[`getProcesses()`](https://github.com/zenith391/Fuchas/wiki/Tasks-Library#getprocesses) | Returns a table with all active processes.
`scheduler()` | Private function (unaccessible to processes), don't bother it.

### `getProcesses()`
/!\ This method requires permission `scheduler.list`.

Returns a table with all active processes.

## Processes

### Process Object
Process Objects are tables with many editable data about the process.
TODO

### Safe Kill Handlers
Safe kill handlers are functions sticked to process as field `safeKillHandler` (ex.: `process.safeKillHandler()`), they returns `true` if they "agree" with killing the process, and returns `false` if they "disagree" with killing the process.