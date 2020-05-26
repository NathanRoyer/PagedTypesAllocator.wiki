Data types consist of a collection of fields.

LibPTA differentiates 3 kinds of fields:
* Static fields

	These are the fields which hold the same value for all instances of the type.
* Dynamic fields

	These are the fields which may hold different values among instances.

	There are two kinds of dynamic fields:
	* DFIA
	* DFIB

## Why are there two kinds of dynamic fields ?

One key feature of LibPTA is the fact that
with just a pointer, it is able to get a full
description of the data.
Let's observe a C structure:
```
struct {
	int foo;
	struct {
		char a;
		char b;
	} bar;
} demo_obj;
```
Now if you know how C manage memory,
You'll agree that `demo_obj.bar` and
`demo_obj.bar.a` share the same adress.

What if LibPTA worked that way ?
As every object is in heap and referenced
by pointers, LibPTA would not be able to
tell if a pointer is to that field or
another one, in the case of such structures
with nested objects.

The "workaround" of this problem that I
chose to implement is to put bytes before
the actual object that, when pointed to,
actually means that we're referencing a
nested object.

This is the Dynamic fields "A" (fake) data zone.
This zone is not used to hold any data, so
the reference counter bytes are primarily
used for this purpose. When the number of
nested objects exceed `sizeof(void *) - 1`,
additional bytes are placed before the object.

Dynamic Fields "B" are those holding __real data__.
When calling `pta_get_c_object`, LibPTA gives
you a pointer to the beginning of the B zone,
which actually corresponds to the part of
the object that matches the memory mayout of C.