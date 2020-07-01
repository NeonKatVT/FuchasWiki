## Disk Encryption
TODO

## Administrators
If there is no account with a `permissions.lon` file (usually happen after install), then the first non-Shared account is named administrator, and is given an administrator certificate, a key pair (for ECDSA) is generated, the public key is stored in `account.lon` and the private key is encrypted using AES.
The key of the AES encryption is the SHA3-512 hash of the password, prepended by its salt and then appended by the string 'fuchas' in ASCII.
That encryption of the private key is stored in `account.lon` too (the goal is to make the password required to sign permission files).

Next, the `permissions.lon` file is created (it contains all permissions), and signed with administrator's private key, the signature will be stored in the `account.lon` file too.

And then, finally, an administrator certificate is given.

If an hacker deleted every user's `permissions.lon`, they would in fact be able to create a new administrator account, however this case isn't handled as they would literally have the same access to files they had before creating an admin account because if they deleted admin's `permissions.lon`, they already had access to all of Fuchas's files.

### Administrator certificates
They act as a proof. *TODO*

## `permissions.lon`
**Prior to Fuchas 0.6.2** (outdated), that was just pure bad design, security only relied on filesystem attributes and the file was stored in `A:/Fuchas/permissions.lua`, that self-confidence about security was surely caused by the Dunning-Kruger effect... xD

In Fuchas 0.6.2 and later, the `permissions.lon` file is stored in each user's directory, it is encrypted using the user's password in the following steps:
1. Derive an entangled password from the input.
2. Use it with the X algorithm in order to decrypt `permissions.lon` file, the signature present in user's file will be checked with each administrators's public signature key using ECDSA.

