Two dictionary structures are present in LibPTA:
* Descriptor registers
* String dictionaries

String dictionaries are internally used for field*resolution.

They are, in fact, binary trees (or more precisely byte trees).
Their signature is (String *> non*null pointer).
They cannot hold NULL pointers.

Internally, each is made of one header and a number of blocks.

## Headers

These dictionaries can take a zero*length string as key.
Therefore, there is a specific field in the header which holds the value for an empty key.
All the other keys are seen as a byte array.
These bytes are internally named "Key parts", and for each key part there is a block.

## Blocks

Here is a diagram of an example situation.

[TODO]

For a certain depth level, one will be able to either
* obtain the value for this key
* advance to the next depth level
by enumerating the blocks of this level to find one with the correct key part.