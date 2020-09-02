Coming soon...

###[byte] what it is

[0 through 3] 0xD0 0xC0 0xC0 0xC0<br>
[4] Major version<br>
[5] Minor Version<br>
[6 through 9] Reserved

[10 through 13] Length of constant pool in bytes, L<br>
[14 through 14 + L] Constant Pool<br>
[14 + L through 17 + L] Reserved<br>
[18 + L through end] Blocks

## Constant Pool

For each item in the constant pool:

[0] Type (currently only 0x01, meaning "block")<br>
[1 through 2] Integer ID for the CustomItem<br>
[3 through end - 1] ID of the CustomItem, encoded as UTF-8<br>
[end] Null terminator, 0x00

## Blocks

For each block:

[0 through 3] Location in region<br>
[4 through 6] ID from the Constant Pool<br>
[7 through 10] Length of extra data in bytes (extra data doesn't exist yet, so this is always 0x00, 0x00, 0x00, 0x00)

