# OpenOS Differences
## Component Access
Unless you have permission (`critical.component.get`), you cannot have direct access to components,
you MUST use drivers.

While this is very limiting this allow for a very very great security.

## Libraries
### OS
The OS API is unused in Fuchas. And only keeped for little compatibility purposes.
It's only valuable use is for time and date, which will be soon replaced by `time` library.

os.tmpname wasn't deemed necessary.
For os.remove/os.rename use filesystem API.
os.execute and os.exit are unsupported.
### String / Unicode support
Fuchas offers new methods: `split`, `toCharArray`, `startsWith` and `endsWith`.

The existing methods in OpenOS are now unicode-compliant without need of `unicode` library.
Of course for programs NOT WANTING unicode support (if manipulating bytes, for example) this feature is toggleable with `setUnicodeSupport(bool)`