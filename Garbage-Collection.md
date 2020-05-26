Objects that are not referenced by anything are considered "garbage".

LibPTA stores objects in [Pages]. The OS is responsible for providing these pages.

When a page is no longer used, i.e. it only contains garbage, LibPTA is expected to return the page to the OS so it can be used by other programs. This process is known as "Garbage collection".

As this is a rather heavy process (all the pages must be checked for use), it is up to LibPTA's client to decide when it should happen by making appropriate API calls.

## Two Referencement Modes

LibPTA gives objects two modes of referencement.
Objects can be "Autonomous" or "Dependent".

### Autonomous Mode

Autonomous objects can have multiple "owners",
or "referencers" as they're named internally.

Classic reference counting, i.e. storing  the
number of referencers of each object, would work
in some scenarios but it has [limitations](https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)#Reference_counting).


Instead, LibPTA stores the referencers as a
chain of pointers. They form a circuit: fields
that reference autonomous objects receive a
special treatment from LibPTA; you have to use
the API to assign values to them, but this is
a pretty efficient system.

### Dependent Mode

Dependent objects are, well, dependent on other objects.

They can form a chain; see [string dictionaries] for instance.

For each chain there is only one "final" object.
The final object is the highest autonomous object of the chain.

Their reference counter __is__ their final parent's.
Referencing them has the same effect as referencing their final parent.

## Diagram

This diagram illustrates the use of both modes.

[TODO]