# rdf-fetch

Uses [Fetch](https://fetch.spec.whatwg.org/) to send and receive a RDF-Ext Graphs over HTTP.
`rdf-format-commons` is used to serialize and parse the graph data.

## Usage

rdf-fetch serializes the `body` options based on the `Content-Type` header, `rdfFetch.defaults.contentType` or the first serializer found in the formats bundle.
The response object contains the parse graph attached as `graph` property.

    var rdfFetch = require('rdf-fetch')

    rdfFetch('http://...', {method: 'post', body: graph})

## Examples

The examples folder contains examples how to send and receive graph data.

## Options

- `fetch` can be used to replace the default [isomorphic-fetch](https://www.npmjs.com/package/isomorphic-fetch) Fetch library.
- `formats` can be used to replace the default parser and serializer bundle [rdf-formats-commons](https://www.npmjs.com/package/rdf-formats-common).

## Lite

The lite version doesn't use the rdf-formats-common library.
This can be usefully if you want to make a Browserify build with a reduced set of parsers and serializers.

### Usage

Add `/lite` to the path of the module to load the lite version.
The `formats` options is required in the lite version.

    var rdfFetch = require('rdf-fetch/lite')
    
    rdfFetch('http://...', {formats: customFormats})
