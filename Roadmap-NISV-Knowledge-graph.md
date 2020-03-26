## Introduction

This page describes the work to be done for the NISV knowledge graph to be operational and ready for use by Media Suite users.

Datasets today are more meaningful when combined with 'external' resources. More interlinked data means that missing data from dataset A can be provided by dataset B in a way that questions can be answered that could not be answered by using the dataset on its own. One requirement for linking data is that it uses URI's or identifiers in a global web space. The other is that the dataset is provided in RDF, so that not only the data but also the data model is properly described and available. At the NISV we have two datasets that are linked and are to be provided in one NISV Knowledge graph: the catalogue (currently provided in our own NISV scheme) and the thesaurus (provided in SKOS). The data is loaded in an RDF store and thereby SPARQL queries can be fired.

Legislation is a limiting circumstance. Copyright- and pricacy (among several others are limiting the open usage of the data. Clariah users now interact with the NISV data using the Media Suite after a secure login. The same authentication and authorisation facility might be used for the search API, in a way that researchers with programming skils can directly interact with the full text search. When attached to the Clariah API, SPARQL requests can be sent to interact with the NISV Knowledge graph.
 
## Roadmap



Milestones