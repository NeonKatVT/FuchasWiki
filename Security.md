## `permissions.lon`
**Prior to Fuchas 0.6.2** (outdated), that was just pure bad design, security only relied on filesystem attributes and the file was stored in `A:/Fuchas/permissions.lua`

In Fuchas 0.6.2 and later, the `permissions.lon` file is stored in each user's directory, it is encrypted using the user's password in the following steps:
1. Derive an entangled password from the input.
2. Use it with the X algorithm in order to decrypt `permissions.lon` file, the signature present in user's file will be checked with the main user's public signature key using ECDSA.

