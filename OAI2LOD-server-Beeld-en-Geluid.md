Welcome to the beng-lod-server wiki!

* `/resource` contains XSLT transformations.
* `/schema` contains the RDF schema for Beeld en Geluid data. (more information on this here)
* `/src` contains the source code for the Flask webserver.

The solution:
* transforms data from the OAIPMH server in bg format directly to RDF.

Try it out at: http://data.rdlabs.beeldengeluid.nl/



## Notes
* The transformation can be used for both GetRecord and Listrecords type of OAI-PMH queries, thus providing a way to both serve single RDF documents on the resource URI and bulk imports for the whole catalogue into some triple store.
* The transformation is build for the current published records on the OAI-PMH server. There is an indication that the format of these records will change in the future, which will imply that we will have to rewrite the transformation, but the schema can stay pretty stable as-is.

## TODOS
* Add an overview image showing the architecture for the LOD server.


Contact:
wmelder, mwigham, jblom




