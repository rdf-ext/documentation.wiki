# 1.0.0

Version 1.0.0 will implement the interfaces defined by the [RDFJS Representation Task Force](https://github.com/rdfjs/representation-task-force/wiki).
This will require changes in libraries that use the low level interfaces such as parser, serializers, stores and object to graph mappers.

## Changes

## Dates

* **2016-05** - create v1 branches
* **2016-06** - beta tests
* **2016-??** - release candidates
* **2016-??** - release

# 0.3.0

Version 0.3.0 contains many changes, but should require only minimal changes in the code to be 0.2.x compatible.

## Changes

* more modular approach with separate npm packages
* RDF-Ext distribution builder to build browser distributions and custom builds
* no RDF-Interfaces library required
* parsers, serializers and stores are no longer attached to the global `rdf` object
* `rdf-ext` returns the rdf object and longer a init function

## Dates

* **2015-12** release candidates
* **2016-01** release