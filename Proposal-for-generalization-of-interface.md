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
  - Function signature: `from_value(value)`
* Class- or static method `create_array` which creates an array with the specified dimensions, potentially with the value of default. If this exists, it is presumed to be preferable to populating an array with separately instanced objects. Important: This may not use `Array.from_stream` or `Array.from_value` for its own type, since that will cause an infinite recursion (as they both use `create_array` if present on the type).
  - Function signature: `create_array(shape, default=None, context=None, arg=None, template=None)`
* Class- or static method `read_array`, which reads an array of this class from the stream and returns it. If this exists, it is presumed to be preferable to reading them sequentially. Important: This may not use `Array.from_stream` for its own type, since that will cause an infinite recursion (as Array.from_stream uses read_array if present on the type). 
  - Function signature: `read_array(stream, shape, context, arg, template)`
* Class- or static method `write_array`, which writes instance that quacks like the one returned from read_array and create_array onto the stream. If this exists, it is presumed to be preferable to writing them sequentially. Important: This may not use `Array.to_stream` for its own type, since that will cause an infinite recursion (as Array.to_stream uses write_array if present on the type).
  - Function signature: `write_array(stream, instance)`

### Instance functions

The read(stream) and write(stream) instance methods _may_ exist for a given object, but there is no such guarantee. If they do exist, it is likely because of compatibility with existing cobra-tools code. Leaving the read and write functions mostly as they are means that there hopefully isn't major work required to obtain compatibility with the new system.

# Tag-specific requirements or functions
## Basic
Additional optional function on the basic types:
* Class- or static method `functions_for_stream`. This returns a read, write, read_array and write_array function for that specific stream instance. These can be simple wrappers for the existing functionality, but presumably at least some of these are faster.
  - Function signature: `functions_for_stream(stream)`
    * This returns the following functions, in order. The name of the function is not important, but function argument names are:
      - `read()`
      - `write(instance)`
      - `read_array(shape)`
      - `write_array(instance)`

## Bitfield, bitflags and enum
Bitfield, bitflags and enum classes _must_ have the `from_value` function.

## Structs
Useful function on struct classes:
* Class- or static method `_get_filtered_attribute_list`. Takes an instance, presumably of that class or whatever objects are created by \_\_new\_\_, and returns an iterator that returns `field_name, field_type, arguments` for every field of which the conditions evaluate to true. Arguments are the arguments necessary for initiation of the field, except for context and set_default. In other words, (shape, dtype, arg, template) for Array and (arg, template) for everything else. In conjunction with Array's `_get_filtered_attribute_list`, can be used to parse the entire object hierarchy. Useful for many things. For example, it could be used to replicate the read_fields and write_fields functions.
  - Function signature: `_get_filtered_attribute_list(instance)`

# Handler classes
## Array
* Instantiation: Will check existence of `create_array` for the intended type and use that if available. Otherwise, create an array-like list containing the separate objects.
  - Function signature: `Array(shape, dtype, context, arg=None, template=None)`
* Class method `from_stream`. Will check existence of `read_array` for the intended type and use that if available. Otherwise, read the elements of the array one by one by calling `from_stream` on the class.
  - Function signature: `from_stream(stream, shape, dtype, context, arg=None, template=None)`
* Class method `to_stream`. Will check existence of `write_array` for the intended type and use that if available. Otherwise, write the elements of the array one by one by calling `to_stream` on the class.
  - Function signature: `to_stream(stream, instance, <shape?>, dtype, context, arg=None, template=None)`
* Class method `from_value`. Will check existence of `create_array` for the intended type and use that if available. Otherwise, use `from_value` of the intended type to create the instances for every element of the array.
  - Function signature: `from_value(shape, dtype, value)`
* Class method `_get_filtered_attribute_list`. Serves a similar purpose as the struct function of the same name, but has a different function signature. Moreover, since an array doesn't have fields, it iterates over its entries/rows instead and uses the index rather than the field name. So it iterates over `index, entry_type, arguments`.
  - Function signature: `_get_filtered_attribute_list(instance, dtype)`

## ContextReference

## IoFile
IoFile (and anything that inherits from it) will use the `basic_map` class variable to 'register' basic types to the stream. This must be a dictionary that maps the class name to the actual basic's class. It will check all the classes in that dict and only register those types that have the functions_for_stream method. It then assigns them to `read_<name>()`, `write_<name>(instance)`, `read_<name>s(shape)` and `write_<name>s(instance)` on the stream, where `<name>` is the all lowercase name of the basic type. Note that the default IoFile has no basic types.