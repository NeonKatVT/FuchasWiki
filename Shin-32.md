# What is it?
`shin32` is the main library of Fuchas. That's where (most of) all the magic happens: It contains system variables (PATH, PATHEXT, etc.), processes, IO bitwise operations, alongside some table and string API additions.

It's so important, that all the OS is founded with it in mind and that's it even available in global!

But you need to master all this magic? You need `shin32` as your magic wand? We made the unperfect documentation for you!
# API
## Table API
`table.getn(table)`: No need to explain. Just same as #table (counts the largest non-nil index of a table and returns it). The diffence is that in case the keys are not integers, `table.getn(table)` will return the number of keys.

`table.maxn(table)`: Shortcut for `table.getn(table)`

## String API
`string.split(str, separator)`: Returns a table filled with each occurences between `separator` inside `str`

## I/O API
Note: The I/O API should be moved where it should normally belong (Fuchas/NT/Boot/02_io.lua)
`io.fromu16(x)`: Returns a table with 2 characters (string with one character ASCII only) which contains the unsigned little-endian 16-bit number from `x`

`io.fromu32(x)`: Same as `io.fromu16(x)` with 32-bit unsigned numbers.

`io.tou16(table, offset)`: Extracts the 16-bit unsigned number from `table`, from `offset` to `offset`+1

`io.tou32(table, offset)`: Same as `io.tou16(table, offset)` with 32-bit unsigned numbers.
## Main API
Now this is the main API, this means the part of API that is not an "addition" to existing apis.
### Processes
`shin32.newProcess(name, callback)`: Create and register a process named `name`. `callback` is the main function of the process, which is called at first loop execution, and resumed at all others (until it's killed because it's either ended or force-killed). Also return process object (not PID)

`shin32.scheduler()`: Private function (unaccessible to processes) for looping and executing processes. More information in [how multitask works](https://github.com/zenith391/Fuchas/wiki/How-Multitask-Works)

`shin32.getCurrentProcess()`: Returns the current process object. `nil` if no process (only case like this is in autorun.lua)

`shin32.getProcess(pid)`: Get process object from PID

`shin32.safeKill(proc)`: Safely kills the process, if a safe kill handler (see below) is setted, then runs it and kill process depending on return (bypass if it does). Else it calls `shin32.kill(proc)` without bypass (see below)

`shin32.kill(proc, bypass)`: Unsafely kills the process. If `bypass` is `false`, then it will not kill it if it is the current process (due to undefined behavior happening in this case), else it will ALWAYS kill the process.

`shin32.getActiveProcesses()`: Returns the number of active processes (equivalent to `table.getn(shin32.getProcesses())`.

`shin32.getProcesses()`: Returns a table with all active processes.
#### Safe Kill Handlers
Safe kill handlers are functions sticked to process as field `safeKillHandler` (ex.: `process.safeKillHandler()`), they returns `true` if they "agree" with killing the process, and returns `false` if they "disagree" with killing the process.