One aspect of all the objects a program manipulates, is
the fact that they have a type, which can be seen as a
specification of the object.

## Internal types

LibPTA requires several types for its internal function:
* type type.

	LibPTA clients can extend these by redefining the unused `client_data` field as a dependent object pointer.
* integer type which can act as a pointer.

	While the C specification provides `uintmax_t` for this purpose, I prefer `size_t` for its portability.
* byte type, for byte arrays, a.k.a. strings
* field information type

	These are declined in two different types:
	* Dynamic Field info A ("DFIA") type
	* Dynamic Field info B ("DFIA") type

	See [Fields] for explanation
* string dictionaries headers type
* string dictionaries blocks type

	See [Dictionaries].
* an array type

	See [Arrays].

## Client-Defined Types

LibPTA clients can create data types.

The type creation sequence may change in the future.

Currently it is as follows:
* The client must know the size of the new data type.
* The client must know the number of non*primitive fields.
* It must also know the number of Referencing fields.

	See [Garbage Collection] for an explanation on Referencing fields.
* The client sends this information to LibPTA through the API function "pta_create_type".
* The client sends each field's spec to LibPTA through the API function "pta_set_dynamic_field"

The client can then create objects of this type.

## Arrays

Objects can be stored in a "group" or "Array".

These objects share the same reference counter.

Objects in an array are called "items".

Arrays are treated in a very special way in LibPTA.

As such, they sometimes break full*compatibility with C data structures.

An object's dynamic field cannot store an array, unless the field is a pointer to an array.

### Special array processes

Arrays are the only LibPTA objects which vary in size.

Consequently,
1. Array pages [slots] are irregular and
2. They cannot be part of regular objects.