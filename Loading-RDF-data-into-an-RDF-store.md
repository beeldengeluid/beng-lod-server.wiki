THIS PAGE NEEDS TO BE TRANSFERED TO ANOTHER LOCATION 
THIS REPOSITORY IS HANDLING THE LOADING TO RDF STORE STUFF: https://github.com/beeldengeluid/lod-importer

Earlier within ClariahCore, an importing method was developed by Carlos, that dumped triples from the Elasticsearch index into Turtle files, that were subsequently used when starting a Virtuoso Docker instance that loaded the Turtle files. This works pretty well for small datasets, but the NISV catalog metadata dataset is quite large and changes regularly, so question is whether the available solution is working good enough for our needs. We need to evaluate that.

SPARQL 1.1 defines update queries that enable to `INSERT DATA <triples>` or `LOAD <resource>` into a RDF store. Using `INTO GRAPH <named-graph-uri>` data is added to a specific graph, instead of the default. Initially, all NISV data was loaded in the graph with named uri: http://data.rdlabs.beeldengeluid.nl/lod/. Using SPARQL update it is also possible to `DELETE <resources>`, that can be the equivalent for the status changes in the OAI-PMH records. These have a status attribute that can contain the value 'deleted'. Currently, the process of updating changed records is not in place.

For future development and loading, we might want to load data into several, smaller graphs, that are easier to maintain and faster to query individually. For testing query response times, a comparison is done for the two RDF stores we used.

The RDF stores selected for storing the RDF data are Cliopatria by the VU and Virtuoso Community Edition by OpenLink. Both are completely different solutions that have SPARQL as query language, but have nothing more in common. 

For conversion of source data to RDF two patterns are developed, that both share an XSLT for transforming the data to RDF/XML. The first pattern is harvesting metadata using ListRecords from the OAI-PMH data provider and transforming it to RDF/XML. The second pattern is using a web server that transforms XML sources from the OAI-PMH GetRecord requests to RDF/XML. After internally loading this data in a graph using RDFlib, these resources are then served in the format the client has requested, as is read from HTTP Accept header. This way, the OAI-PMH server is transformed into a LOD server and RDF stores can load triples directly from the published resources, like for example: http://data.rdlabs.beeldengeluid.nl/resource/program/3924713

So, these two methods were used for loading the RDF:

| Data source | Transformation | Load query | Target endpoint |
| --- | --- | --- | --- |
| OAI-PMH/ListRecords | Importer using XSLT and ListRecords | `INSERT DATA { GRAPH <named-graph> { <triples> }}` | `<cliopatria>/sparql/update` | 
| OAI-PMH/ListIdentifiers and OAI-PMH/GetRecord | Construct resource identifiers from ListIdentifiers and dereference these from BenG LOD server (that uses XSLT and GetRecord) | `LOAD <resource> INTO GRAPH <named-graph>` | `<virtuoso>/sparql` | 
