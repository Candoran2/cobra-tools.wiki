# Simple requirements
Every class must have three basic functions:
* Instantiation of the class object (either through `__new__` or `__init__` function). This does not necessarily have to return an actual instance of the class.
  - Function signature: `class(context, arg, template)`
* Class- or static method `from_stream` which reads from the stream and returns an instance of the same type as instantiation does.
  - Function signature: `from_stream(stream, context, arg, template)`
* Class- or static method `to_stream` which writes an instance that quacks like the object returned by instantiation/reading of this class.
  - Function signature: `to_stream(stream, instance)`
Some arguments may be optional for some classes, but all must be able to accept them.

## Additional functions
Some extra functions may exist:
* Class- or static method `from_value`. Returns an instance of the same type as instantiation of this class, based on the value input. Implies that it is context-independent and doesn’t need any other arguments.
  - Function signature: `to_stream(stream, instance)`
* Class- or static method `create_array` which creates an array with the specified dimensions, potentially with the value of default. If this exists, it is presumed to be preferable to populating an array with separately instanced objects.
  - Function signature: `create_array(arr1=0, arr2=None, default=None, context=None, arg=None, template=None)`
* Class- or static method `read_array`, which reads an array of this class from the stream and returns it. If this exists, it is presumed to be preferable to reading them sequentially. Important: This may not use `Array.from_stream` for its own type, since that will cause an infinite recursion (as Array.from_stream uses read_array if present on the type). 
  - Function signature: `read_array(stream, arr1, arr2, context, arg, template)`
* Class- or static method `write_array`, which writes instance that quacks like the one returned from read_array and create_array onto the stream. If this exists, it is presumed to be preferable to writing them sequentially. Important: This may not use `Array.to_stream` for its own type, since that will cause an infinite recursion (as Array.to_stream uses write_array if present on the type).
  - Function signature: `write_array(stream, array)`

# Tag-specific requirements or functions
## Basic
Additional optional function on the basic types:
* Class- or static method `functions_for_stream`. This returns a read, write, read_array and write_array function for that specific stream instance. These can be simple wrappers for the existing functionality, but presumably at least some of these are faster.
  - Function signature: `functions_for_stream(stream)`
## Bitfield, bitflags and enum
Bitfield, bitflags and enum classes _must_ have the `from_value` function.
