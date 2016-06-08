# RDF-Ext

RDF-Ext provides a JavaScript library for working with RDF & Linked Data.
This module contains the core classes to handle RDF Model data.
Additional modules may be required to handle data in different formats (Turtle, JSON-LD, RDF/XML) or stores (LDP, SPARQL).
The [module section](#modules) lists the most common modules.

## Usage

In general, consult the [API documentation](API-0.3.x) for details about how to interact with the library.

### node.js

RDF-Ext is available on `npm`, to install it run:

	npm install rdf-ext

In the code, import RDF-Ext:

	var rdf = require('rdf-ext');

### Browser

Just import the RDF-Ext distribution:

	<script src="/js/rdf-ext.js"></script>

#### Distribution

You can download a prebuilt or custom distribution from the [RDF-Ext distribution builder site](http://rdf-ext.bergnet.org/).
The [RDF-Ext distribution builder](https://github.com/rdf-ext/rdf-ext-dist-builder) also offers a command line interface to build custom distributions.

#### Browserify

If you build your application with Browserify, RDF-Ext can be bundled flawless.

## Support

Issues & feature requests should be reported on Github.

Pull requests are very welcome.

## Modules

See the [Modules wiki page](Modules) for a full list of modules.