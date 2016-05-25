## IIIF Manifest Service

Specification Draft:
* This service returns a specification conformant JSON IIIF Manifest from a web application query request.   
* The query request is a parameterized API call 
 * (e.g. `http://blumenbach.org/<datasource>?subject=<subject>&template=manifest `)
* The service routes the template parameter to a datasource with a matching [query template](https://github.com/blumenbach/iiif-builder/blob/master/iiif/templates/sparqlconstructtemplate_multi.sparql).
 * template options: [manifest, canvas, range, layer]
* Only one `<resource>` is allowed for the SPARQL CONSTRUCT query.
* The service then with an XHR calls the SPARQL endpoint with an Accept: JSON-LD header and POSTs the query.
* The endpoint response is transformed by the service in a multi-step process:
1. [compacted](https://www.w3.org/TR/json-ld-api/#compaction-algorithms)
2. [framed](http://json-ld.org/spec/latest/json-ld-framing/)
3. "de-normalized"

The de-normalization transformation involves removing all blank node references, replacing prefixed elements with aliases, removing rdf:first and rdf:rest elements, and validating the output as JSON.

* The output response should conform exactly to the IIIF standard that dictates the expectations of the client viewer.

### Problem
* The complexity of the "de-normalization" of JSON-LD lists.
* For large manifests, SPARQL CONSTRUCT is a very expensive query operation.

### Solution
* Use the Linked Data Fragments SPARQL iterator to traverse "typed" RDF sequences and assemble them as javascript arrays:
 * example chaining  
 ` ?subject -> ?object -> ?subject`  and pushing the ?objects.
* the array is then framed into JSON according to the "type" of the sequence.
 