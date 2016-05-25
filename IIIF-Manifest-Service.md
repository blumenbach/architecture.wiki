## IIIF Manifest Service

Specification Draft:
* This service returns a standard JSON IIIF Manifest from a web application query request.   
* The query request is a parameterized API call (e.g. http://blumenbach.org/sparql?subject=&template= )
* The service routes the template parameter to a matching [query template](https://github.com/blumenbach/iiif-builder/blob/master/iiif/templates/sparqlconstructtemplate_multi.sparql).
 * template options: [manifest, canvas, range, layer]
* Only one subject is required for the SPARQL query.
* The service then with an XHR calls the SPARQL endpoint with an Accept: JSON-LD header passing the CONSTRUCT query.
* The endpoint response is transformed by the service in a multi-step process:
1. compacted
2. framed
3. "de-normalized"

The de-normalization transformation involves removing all blank node references, replacing prefixed elements with aliases, removing rdf:first and rdf:rest elements, and validating the output as JSON.

* The output should conform exactly to the IIIF standard that dictates the expectations of the client viewer.

### Problem
* The complexity of the "de-normalization" of JSON-LD lists.
* For large manifests, SPARQL CONSTRUCT is a very expensive query operation.

### Solution
* Use the Linked Data Fragments SPARQL iterator to traverse "typed" RDF sequences and assemble them as javascript arrays:
 * example chaining  
 ` ?subject -> ?object -> ?subject`  and pushing the ?objects.
* the array is then framed into JSON according to the "type" of the sequence.
 