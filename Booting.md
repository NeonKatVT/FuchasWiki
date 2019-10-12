## Booting
### Booting from BIOS (init.lua)
It defines computer.supportsOEFI to return false
The `init.lua` file will first init by creating a `loadfile` function.

Then it just execute file named `Fuchas/Kernel/boot.lua` and stops.

### Booting from drive (driveinit.lua); TODO
It's actually just a file like init.lua. Except it contains a NitroFS driver to load the rest.
This is permitted by NitroFS allowing any file on the filesystem to be the boot file (and any file to have any size).

An alternate version is planned, which uses OSDI OEFI partition and act exactly like OEFI boot, with some filesystems
drivers.

### Booting from OEFI (.efi/fuchas.efi)
The OEFI implementation will pass main to `.efi/fuchas.efi`.
This file will create `loadfile` like `init.lua`
However, before this, it will defines computer.supportsOEFI to return true
And then it will passes the OEFI library as argument to Fuchas/NT/boot.lua while executing it.