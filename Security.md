**Notice: AES might be replaced with [ICE](http://www.darkside.com.au/ice/).**

## Disk Encryption
Even with that fancy UAC, files on the disk drive aren't protected and must be
encrypted as simply someone running OpenOS has access to all files without disk encryption. *TODO*
*Maybe:* Uses AES-256 (using the SHA3-256 hash of a "disk" password) to encrypt and decrypt the drive.

## Administrators
If there is no account with a `permissions.lon` file (usually happen after install), then the first non-Shared account is named administrator, and is given an administrator certificate, a key pair (for ECDSA) is generated, the public key is stored in `account.lon` and the private key is encrypted using AES-256.
The key of the AES-256 encryption is the SHA3-256 hash of the password, prepended by its salt and then appended by the string 'fuchas' in ASCII.
That encryption of the private key is stored in `account.lon` too (the goal is to make the password required to sign permission files).

Next, the `permissions.lon` file is created (it contains all permissions), and signed with administrator's private key, the signature will be stored in the `account.lon` file too.

And then, finally, an administrator certificate is given.

*Out of scope security:* If an hacker deleted every user's `permissions.lon`, they would in fact be able to create a new administrator account, however this case isn't handled as they would literally have the same access to files they had before creating an admin account because if they deleted admin's `permissions.lon`, they already had access to all of Fuchas's files.

### Administrator certificates
They act as a proof the user is an administrator. *TODO*

A root authority (in `A:/Fuchas/RootAuthorities/`) must sign the certificate.
Admins can also cross-sign, so any admin can sign the certificate of another admin.

This allow to generate a signing key pair at install, but to only store the public key on the HDD, and then the admin can sign new admins.

*Out of scope security:* If an hacker has an HDD, it can add a root authority to make any user admin, however that case isn't prevented (and can't be prevented) on an unencrypted disk, this isn't a problem for the same reason as said in the above chapter.


## `permissions.lon`
**Prior to Fuchas 0.6.2** (outdated), that was just pure bad design, security only relied on filesystem attributes and the file was stored in `A:/Fuchas/permissions.lua`, that self-confidence about security was surely caused by the Dunning-Kruger effect... xD

In Fuchas 0.6.2 and later, the `permissions.lon` file is stored in each user's directory, it is a plain text file but the signature present in user's `account.lon` will be checked with each administrators's public signature key using ECDSA, if at least one matches, it's a login, otherwise it fails and revokes all user's permissions.


