## Booting
### Booting from BIOS (init.lua)
It defines computer.supportsOEFI to return false
The `init.lua` file will first init by creating a `loadfile` function.

Then it just execute file named `Fuchas/NT/boot.lua` and stops.
### Booting from drive (driveinit.lua)
`driveinit.lua` will rely on the installation process for placing a proper boot code in the
last 4096 bytes of the unmanaged disk. It will so read it, and execute the code directly.
The code will then does.

An alternate version is planned, which uses OSDI OEFI partition and act exactly like OEFI boot

**TODO**
### Booting from OEFI (.efi/fuchas.efi)
The OEFI implementation will pass main to `.efi/fuchas.efi`.
This file will create `loadfile` like `init.lua`
However, before this, it will defines computer.supportsOEFI to return true
And then it will passes the OEFI library as argument to Fuchas/NT/boot.lua while executing it.