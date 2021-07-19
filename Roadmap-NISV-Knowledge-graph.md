## Introduction

Datasets today are more meaningful when combined with 'external' sources. More interlinked data means that missing data from dataset A can be provided by dataset B in a way that questions can be answered that could not be answered by using the dataset on its own. Nowadays most data are either available in free text (in HTML or descriptive text fields) or in structured databases. This way, it is possible to create fast search services, but the data within the indexes is purely text strings or dates, not entities that are linked to other data sources. For that, we need a knowledge graph: the linked datasets loaded and ready to be queried in an RDF store. One requirement for linking datasets is that resources in the dataset are provided with identifiers in a global web space or URI's. Another is that the dataset is provided in RDF, so that not only the data but also the data model is properly described and available. There are more requirements, like providing discoverable datasets, the reuse of already available data models and the use of references to common controlled vocabularies.

At the NISV we have two datasets that are linked and are provided in one NISV Knowledge graph: the catalogue (currently provided in our own NISV scheme) and the thesaurus (provided in SKOS). The data is loaded in an RDF store and a  SPARQL endpoint is available so the data can be queried.

Legislation is a limiting circumstance. Copyright- and pricacy (among several other laws) are limiting the open usage of the data. Clariah users now interact with the NISV data using the Media Suite after a secure login. The same authentication and authorisation facility might be used for the search API, in a way that researchers with programming skills can directly interact with the full text search index. Our aim is to attach our SPARQL endpoint to the Clariah API, so that SPARQL requests can be sent to interact with the NISV Knowledge graph.
 
## Roadmap

A transition from existing systems and data formats to a knowledge graph is not easy. In the end, we might have catalogue management systems that provides linked data at the source, but in the meantime we need an intermediate architecture that acts as a wrapper around current infrastructure. Within WP5 we have developed models, tools and servers that provide the functionality that is needed for a proper knowledge graph. 

| Architecture components |
| --- |
| An RDFS data model as close as possible to the catalogue data |
| Human readable HTML pages explaining the data model |
| Webserver serving linked data for each resource in our data domain |
| Components for transformation of existing structures to the RDF target structure |
| Components for transfering data from existing infrastructure to an RDF store |
| Server that hosts the RDF store based on the ClioPatria Docker image |
| API that can be queried by registered Clariah users |

## Milestones

| DAAN data | Status |
| --- | --- |
| DAAN2LOD server (wrapper around the DAAN infrastructure) | In progress |
| Add http://schema.org/ modeled data as profile to the server | In progress |
| DAAN catalogue data loaded in a named graph | In progress |
| All thesauri data from OpenSKOS loaded in a named graph | In progress |
| Attach the SPARQL endpoint to the Clariah API | In progress |

### Older work
| iMMix data | Status |
| --- | --- |
| beng-lod server (wrapper around the iMMix data) | Ready |
| iMMix catalogue data loaded in a named graph | Ready |
| All thesauri data from OpenSKOS loaded in a named graph | Ready |
| Reconciliation of the catalogue data against the thesaurus | Ready |
