Internals
=========

Do not use these functions, procedures, bytecode, structures and values unless you really know what you are doing.

Equivalence predicates
----------------------

`less?` - objects/values comparison, *ol specific.

* **([less?](../../blob/4bfd67d8025d0c4fcf5fc691520fe2141124f85a/src/vm.scm#L177) a b)** - #true if *a* less than *b* for values or elder for references. No type of values changing, so *(less? 2 -5)* is a true.

...