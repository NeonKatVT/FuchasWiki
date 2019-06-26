# OpenOS Differences
## Global variables
First you must get used that component, computer, unicode, etc. APIs are available directly from _G and doesn't need the `require(...)` function anymore!

## Libraries
### OS
The OS API is unused in Fuchas. And only keeped for little compatibility purposes.
It's only valuable use is for time and date, which will be soon replaced by `time` library.

For os.setenv/os.getenv you must use shin32.
os.tmpname is useless as the Temporary folder is in the A: drive (so not using /tmp mount)
For os.remove/os.rename use filesystem API.
os.execute and os.exit are unsupported.
### String / Unicode support
Fuchas offers new methods: `split`, `toCharArray`, `startsWith` and `endsWith`.

The existing methods in OpenOS are now unicode-compliant without need of `unicode` library.
Of course for programs NOT WANTING unicode support (which is strange :/) this feature is toggleable with `setUnicodeSupport(bool)`