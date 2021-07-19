This page describes the work on the Publishing of open datasets at NISV. 

As part of the work we do to publish our Media Catalogue in LOD, we created a workflow that enables product owners (like Jesse) and data managers (like Dimitra) to edit a Google spreadsheet. This document is read by a [client program](https://github.com/beeldengeluid/beng-lod-server/blob/%2313_publish_jsonld_datasets/src/util/DatasetSheetImporter.py) that imports the data from the spreadsheet and converts it to RDF.
The RDF is written to a Turtle file that is used as the basis for publishing datasets in the beng-lod-server.

We follow the [requirements for datasets](https://netwerk-digitaal-erfgoed.github.io/requirements-datasets/) as specified by the Dutch Heritage Network (NDE).

