Otus Lisp (Ol in short) is a purely functional dialect of Lisp.

Otus Lisp language based on Scheme [R<sup>7</sup>RS](https://small.r7rs.org/) ([PDF](https://small.r7rs.org/attachment/r7rs.pdf)) with little changes and extensions.


Getting Started
===============

Requirements
------------
No special requirements are expected.

Ol should be easy to get up and run on most POSIX-compliant systems (such as Linux, macOS, Android, BSD's, webOS, Solaris, Minoca, PonyOS, etc.) and Windows (since ancient win95). All modern hardware architectures is supported (i686 and x86_64; armv5, v7, v8, and aarch64; ppc and ppc64, mips).

Ol interpreter/compiler, which can compile and run text scripts, requires 2MB of memory and 0.5MB of disk space for the binary itself. The Olvm (Ol virtual machine without interpreter/compiler), which can run binary (pre-compiled) scripts, requires 20K of memory for simplest scripts and less than 0.1MB for the binary itself.

Base library
============

Equivalence predicates
----------------------

`eq?`, `eqv?`, `equal?` - objects/values comparison.

* **([eq?](../../blob/4bfd67d8025d0c4fcf5fc691520fe2141124f85a/src/vm.scm#L176) a b)** is a strict comparison - #true only for the same object.
* **([eqv?](../../blob/4bfd67d8025d0c4fcf5fc691520fe2141124f85a/libraries/scheme/core.scm#L537) a b)** less strict - #true for the same object and for equal numbers (including rational, complex, and inexact if supported).
* **([equal?](../../blob/4bfd67d8025d0c4fcf5fc691520fe2141124f85a/libraries/scheme/core.scm#L507) a b)** is a recursive comparison in terms of `eq?` for every simple element.

`less?` - objects/values comparison, *ol specific.

* **([less?](../../blob/4bfd67d8025d0c4fcf5fc691520fe2141124f85a/src/vm.scm#L177) a b)** - #true if a less than b for values or elder for references.

Numbers
-------

Booleans
--------

The standard boolean objects for true is #t, #true, and #T. The standard boolean objects for false is #f, #false, and #F.
#T, #t, and #true are the same.
#F, #f, and #false are the same.

The predicates accepts true if argument is not a false.

* **([boolean?](../../blob/4bfd67d8025d0c4fcf5fc691520fe2141124f85a/libraries/scheme/core.scm#L1157) a)** - returns #true only for #true and #false.
* **([not](../../blob/4bfd67d8025d0c4fcf5fc691520fe2141124f85a/libraries/scheme/core.scm#L1145) a)** - returns #true if obj is false, and returns #false otherwise.

Pairs and lists
---------------

Symbols
-------

Characters
----------

Strings
-------

Vectors
-------

Bytevectors
-----------

Control features
----------------

Exceptions
----------

Environments and evaluation
---------------------------

Input and output
----------------

System interface
----------------


Case-Lambda Library
===================

Char Library
============

Complex Library
===============

CxR Library
===========

Eval Library
============

File Library
============

Inexact Library
===============

Lazy Library
============

Load Library
============

Process-Context Library
=======================

Read Library
============

Repl Library
============

Time Library
============

Write Library
=============

