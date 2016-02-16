# nim-networkx
This is a [Nimlang](http://nim-lang.org/) port of (a subset of) the pure-Python [networkx](https://networkx.github.io/) graph library.

We intend to fill-in functionality as-needed. The underlying graph representation(s) could change at any time, for either efficiency or convenience.

## Some Bioinformatics projects using networkx
* FALCON
* FALCON_unzip
* IsoSeq
* ???

## Why Nim?
* Nim has a Python-like syntax but the performance of native C and the safety of Ada.
* Nim interfaces easily to both C and C++.
  * E.g. http://forum.nim-lang.org/t/2038
* Nim compiles fast (though not quite as fast as Go or Ocaml).
* We think Nim has an excellent balance of speed, flexibility, safety, and conciseness.