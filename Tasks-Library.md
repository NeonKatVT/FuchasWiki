Tasks library is a replacement for "shin32". It has been introduced in 0.5.0

Tasks library allows to create and manage processes.
# Library
Name | Description
---- | -----------
`newProcess(name, callback)` | Create and register a process named `name`. `callback` is the main function of the process, which is repeatidly resumed internally (until it's killed because it's either ended or force-killed). Also return process object (not PID)
`scheduler()` | Private function (unaccessible to processes) for looping and executing processes. More information in [how multitask works](https://github.com/zenith391/Fuchas/wiki/How-Multitask-Works)
`getCurrentProcess()` | Returns the current process object. `nil` if no process (only case like this is in autorun.lua)
`getProcess(pid)` | Get process object from PID
`safeKill(proc)` | Safely kills the process, if a safe kill handler (see below) is setted, then runs it and kill process depending on return (bypass if it does). Else it calls `shin32.kill(proc)` without bypass (see below)
`shin32.kill(proc, bypass)` | Unsafely kills the process. If `bypass` is `false`, then it will not kill it if it is the current process (due to undefined behavior happening in this case), else it will ALWAYS kill the process.
`shin32.getActiveProcesses()` | Returns the number of active processes (equivalent to `table.getn(shin32.getProcesses())`.
`shin32.getProcesses()` | Returns a table with all active processes.
#### Safe Kill Handlers
Safe kill handlers are functions sticked to process as field `safeKillHandler` (ex.: `process.safeKillHandler()`), they returns `true` if they "agree" with killing the process, and returns `false` if they "disagree" with killing the process.