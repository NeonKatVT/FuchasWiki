**Notice: AES might be replaced with [ICE](http://www.darkside.com.au/ice/).**

## `permissions.lon`
In Fuchas, security relies on filesystem attributes and the file is stored in `A:/Fuchas/permissions.lua`, oddly enough, this had the same security as the new system without disk encryption.

In Fuchas 0.6.2 and later, the `permissions.lon` file is stored in each user's directory, it is a plain text file but the signature present in user's `account.lon` will be checked with each administrators's public signature key using ECDSA, if at least one matches, it's a login, otherwise it fails and revokes all user's permissions.

## Disk Encryption
Even with that fancy UAC, files on the disk drive aren't protected and must be
encrypted as simply someone running OpenOS has access to all files without disk encryption. *TODO*
*Maybe:* Uses ICE with the SHA3-256 hash of a "disk" password as key to encrypt and decrypt the drive.


