## User IDs
User IDs are allocated in increasing order starting by 1. However there are special user IDs:
- 0 for administrator/root
- 1000 for shared acccount

## Attributes
Attributes are distributed in a 32-bit big endian integer like so:

```
1          13  17  21         32
GiiiiiiiiiiiiUUUUOOOO00000000000
```

`G` bit is set when the following ID is a group id, and is reset when it is a user ID.

`i` is the owner ID.

`U` are the owner permissions.

`O` are the permissions of non-owners.

## `.dir`
`.dir` files are used on managed filesystems and filesystems that don't support attribute, they are used to still have an attribute support even when underlying filesystem doesn't have one. It is present in each directory that atleast have one attribute set (user ID, custom perms, etc.)

It contains the attributes of all the files and of the directory itself.

The search for this file is recursive, so here's how to get the attribute for a file named `A:/Fuchas/Libraries/thingamabob.lua`

- `A:/Fuchas/Libaries/.dir` : no .dir is found
- `A:/Fuchas/.dir` : no .dir is found
- `A:/.dir` : the .dir is found, it contains no file attribute, so the directory attribute is returned.

So this mean that setting the attributes of a directory implicitly recursively sets the permissions of all of its files and subdirectories unless they have custom attributes.
