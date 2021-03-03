## User IDs
User IDs are allocated in increasing order starting by 1. However there are special user IDs:
- 0 for administrator/root
- 1000 for shared acccount

## Attributes
Attributes are distributed in a 32-bit big endian integer like so:

```
1          13  17  21         32
GiiiiiiiiiiiiUUUUUUOOOOOO000000000
```

`G` bit is set when the following ID is a group id, and is reset when it is a user ID.

`i` is the owner ID.

`U` are the owner permissions.

`O` are the permissions of non-owners.

Permissions are in order: Read, Write, Delete, Move, Append, Execute

*Note*: If a user has read on a file, it can execute it, with also write permission, it can append it, and with delete permission too it can move it. That is because move, append and execute are meant as finer permissions to use when you don't want to give whole permissions (like delete, read or write).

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