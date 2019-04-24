# What is it?
`shin32` is the main library of Fuchas. That's where (most of) all the magic happens: It contains system variables (PATH, PATHEXT, etc.), processes, IO bitwise operations, alongside some table and string API additions.

It's so important, that all the OS is founded with it in mind and that's it even available in global!

But you need to master all this magic? You need `shin32` as your magic wand? We made the unperfect documentation for you!
# API
## Table API
`table.getn(table)`: No need to explain. Just same as #table (counts the largest non-nil index of a table and returns it)
`table.maxn(table)`: Just a copy of `table.getn(table)`

## String API
`string.split(str, separator)`: Returns a table filled with each occurences between `separator` inside `str`

## I/O API
Note: The I/O API should be moved where it should normally belong (Fuchas/NT/Boot/02_io.lua)
`io.fromu16(x)`: Returns a table with 2 characters (string with one character ASCII only) which contains the unsigned little-endian 16-bit number from `x`
`io.fromu32(x)`: Same as `io.fromu16(x)` with 32-bit unsigned numbers.
`io.tou16(table, offset)`: Extracts the 16-bit unsigned number from `table`, from `offset` to `offset`+1
`io.tou32(table, offset)`: Same as `io.tou16(table, offset)` with 32-bit unsigned numbers.