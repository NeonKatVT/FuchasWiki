# OpenOS Differences
## Component Access
Unless you have permission (`critical.component.get`), you cannot have direct access to components,
you MUST use drivers.

While this is very limiting this allow for a very very great security.

## Libraries
### OS
The OS library in Fuchas moved some functions.  
For `os.remove`/`os.rename` use filesystem API.  
For `os.execute` use `io.popen`.
### String / Unicode support
Fuchas offers new methods: `split`, `toCharArray`, `startsWith` and `endsWith`.

The existing methods in OpenOS are now unicode-compliant without need of `unicode` library.
Of course for programs NOT WANTING unicode support (if manipulating bytes, for example) this feature is toggleable with `setUnicodeSupport(bool)`