# OpenOS Differences
## Global variables
First you must get used that component, computer, unicode, etc. APIs are available directly from _G and doesn't need the `require(...)` function anymore!

## Libraries
### OS
The OS API is unused in Fuchas. And only keeped for little compatibility purposes.
It's only valuable use is for time and date, which will be soon replaced by `time` library.