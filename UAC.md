## User IDs
User IDs are allocated ranging from 0 to 127 and group IDs are from 128 to 255. Here are the special IDs:
- 0 always corresponds to the administrator/root user account
- 128 always correspond to the administrator group

Shared user account has been replaced by all files being owned by default by the administrator that can decide to share them (using permissions) or not
## Attributes
Attributes are distributed in a 24-bit big endian integer like so:

The first byte corresponds to most filesystem user/owner ID thus only 2 bytes are really used for attributes.

```
1       8        18    24
GiiiiiiiUUUUUOOOOO000000
```

`G` bit is set when the following ID is a group id, and is not set when it is a user ID (1 bit).

`i` is the owner ID (7 bits).

`U` are the owner permissions (5 bits).

`O` are the permissions of non-owners (5 bits).

= 18 bits total

Permissions are in order: Read, Write, Delete, Append, Execute

*Note*: If a user has read on a file, it can execute it, with also write permission, it can append it. That is because append and execute are meant as finer permissions to use when you don't want to give whole permissions (like delete, read or write).

## `.dir`
`.dir` files are used on managed filesystems and filesystems that don't support attribute, they are used to still have an attribute support even when underlying filesystem doesn't have one. It is present in each directory that atleast have one attribute set (user ID, custom perms, etc.)

It contains the attributes of all the files and of the directory itself.

The search for this file is recursive, so here's how to get the attribute for a file named `A:/Fuchas/Libraries/thingamabob.lua`

- `A:/Fuchas/Libaries/.dir` : no .dir is found
- `A:/Fuchas/.dir` : no .dir is found
- `A:/.dir` : the .dir is found, it contains no file attribute, so the directory attribute is returned.

So this mean that setting the attributes of a directory implicitly recursively sets the permissions of all of its files and subdirectories unless they have custom attributes.

## Disk Encryption

Here are the files that cannot be encrypted and are thus vulnerable (unless BIOS/bootloader is compatible too):
- `Fuchas/Kernel/boot.lua`
- `Fuchas/Libraries/iced.lua` (the disk encryption library)

Both of those files get their checksum calculated and stored in `checksums.txt` (encrypted like all other files), then at every boot, the checksum of the vulnerable files is calculated in `Fuchas/bootmgr.lua` (which is encrypted) and compared to the one in `checksums.txt`. If they are different or if `checksums.txt` doesn't exists (if it has been deleted), Fuchas will show a big disclaimer saying "SECURITY BREACH! BOOT FILES HAS BEEN TAMPERED!", doing the following:

If the computer has an internet card, it proceed to re-download the files from GitHub without asking.  
Otherwise the user have two choice: continue using the OS at his own risk or exit the system (to maybe find a way to re-install Fuchas).