At NISV the beng-lod server is acting as a wrapper mapping core catalogue metadata coming from DAAN to RDF in schema.org or proprietary NISV schema. Using lod-importer to generate a dump of triples for the catalogue, we are able to load these triples into a triple store.


We currently use Cliopatria for our production system:

[ClioPatria triple store](http://zorin.beeldengeluid.nl:3028/home) The starting point for exploration of the NISV DAAN catalogue data, including a /sparql endpoint.

[Cliopatria triple store](http://zorin.beeldengeluid.nl:3020/browse/list_graphs) Data for entire archive (last iMMIx version from the 'old' OAI-PMH connection).

Both endpoints can only be reached once the NISV VPN network connection is established. 

We have also experimented with Virtuoso triple store: Not in active use due to performance issues in loading data using SPARQL 1.1 Update.


We also tried [HDT](https://www.rdfhdt.org/) and [rdflib-hdt](https://pypi.org/project/rdflib-hdt/) for providing SPARQL services on the catalogue metadata, but that was not to our satisfaction. The query facility seemed to be limited to singel triple patterns, and therefore were not useful for our use cases. We do need to investigate this further. Maybe [Comunica](https://comunica.dev/docs/query/advanced/hdt/) is providing better functionality.


