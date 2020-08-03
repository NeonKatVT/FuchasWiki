**Notice: AES might be replaced with [ICE](http://www.darkside.com.au/ice/).**

## `permissions.lon`
In Fuchas, security relies on filesystem attributes and the file is stored in `A:/Fuchas/permissions.lua`, oddly enough, this system is actually the most secure you can get on a local system (without any exterior root authority), of course since it can easily be edited from outside, disk encryption is very recommended.

## Disk Encryption
Even with that simple UAC, files on the disk drive aren't protected and must be
encrypted as simply someone running OpenOS has access to all files without disk encryption.

Disk encryption uses ICE with the SHA3-256 hash of a "disk" password as key to encrypt and decrypt the drive.
