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
