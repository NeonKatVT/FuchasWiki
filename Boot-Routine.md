## Boot Routine
### Booting from BIOS (init.lua)
The `init.lua` file will first init by creating a `loadfile` function.

Then it just loads file named `Fuchas/NT/boot.lua` and stops.
### Booting from drive (driveinit.lua)
`driveinit.lua` will rely on the installation process for placing a proper boot code in the
last 4096 bytes of the unmanaged disk. It will so read it, and execute the code directly.
The code will then does:


**TODO**
### Booting from EFI (.efi/fuchas.efi) (INCOMING STANDARD FROM MINE)
**TODO: when i manage to get EFI as a OETF-approved draft**