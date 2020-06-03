## Boot Arguments

## Arguments
To change the configuration, Fuchas take optional arguments from the bootloader/BIOS using `...` on OEFI2.1 or the `os_arguments` global on Conventional Booting.

The arguments must be split by space into a table before being passed to the OS.

Arguments list:

Name | Description
---- | -----------
`--no-lua52-compat` | Enable configuration flag `NO_52_COMPAT`  
`--no-debug` | Disable debug mode if enabled in current build  
`--debug` | Enable debug mode, has priority over `--no-debug`  
`--boot-address <addr>` | Set the boot address to `<addr>`, only useful on OEFI (as Conventional Booting will use `computer.getBootAddress()` to load the kernel)  
`--interface <name>` | Set the boot interface to `<name>`, if this is not an existing interface, Fuchas will trigger a BSOD with error `No such interface: ` appended by `<name>`  
`--safe-mode` | Enable [Safe Mode](https://github.com/zenith391/Fuchas/wiki/Safe-Mode)
