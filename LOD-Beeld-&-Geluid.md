At NISV the beng-lod server is acting as a wrapper mapping core catalogue metadata coming from DAAN to RDF in schema.org or proprietary NISV schema. Using lod-importer to generate a dump of triples for the catalogue, we are able to load these triples into a triple store.


We currently use Cliopatria for our production system:

[ClioPatria triple store](http://zorin.beeldengeluid.nl:3028/home) The starting point for exploration of the NISV DAAN catalogue data, including a /sparql endpoint.

[Cliopatria triple store](http://zorin.beeldengeluid.nl:3020/browse/list_graphs) Data for entire archive (last iMMIx version from the 'old' OAI-PMH connection).


We have also experimented with Virtuoso:

[Virtuoso triple store](http://zorin.beeldengeluid.nl:8899/sparql) Not in active use due to performance issues in loading


We also use HDT for providing SPARQL services on the catalogue metadata:
[SPARQL HDT](https://data.rdlabs.beeldengeluid.nl/sparql/)

