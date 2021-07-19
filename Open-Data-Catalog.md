This page describes the work on the Publishing of open datasets at NISV. 

As part of the work we do to publish our Media Catalogue in LOD, we created a workflow that enables product owners (like Jesse) and data managers (like Dimitra) to edit a Google spreadsheet. This document is read by a [client program](https://github.com/beeldengeluid/beng-lod-server/blob/%2313_publish_jsonld_datasets/src/util/DatasetSheetImporter.py) that imports the data from the spreadsheet and converts it to RDF.
The RDF is written to a Turtle file that is used as the basis for publishing datasets in the beng-lod-server.

We follow the [requirements for datasets](https://netwerk-digitaal-erfgoed.github.io/requirements-datasets/) as specified by the Dutch Heritage Network (NDE).

The Netherlands Institute for Sound and Vision is publishing datasets within several initiatives and projects. For example, within the project WO2 Open Data Depot, NISV published Films from the NSB Filmservice. These will were acquired by the Dutch government and are currently legally Public Domain mark video material. It is published to show how the NSB published propagandafilms during the WO2 years.

Some of the information about these open datasets is collected within several web pages, like [Sound and Vision LABS](https://labs.beeldengeluid.nl/datasets#index), but the datasets as entities on the web were not yet published in a common description. The datasets that the beng-lod-server now published are grouped in a [DataCatalog](https://schema.org/DataCatalog), a class that is described in the schema.org ontology. 

While working on the conversion of the Dataset Spreadsheet to proper schema.org Datasets, awareness arose that we have actually multiple datacatalogs at NISV. Some of the publica domain datasets are published on the platform 'Open Beelden'. Some of these datasets are also published via other routes on other platforms, like EUScreen or Wikimedia. There, it seems reasonable to not only group our datasets in one datacatalog 'Sound and Vision', but differentiate in the platforms that contain multiple datasets.
So, the intitial dataset is http://data.beeldengeluid.nl/id/datacatalog/001, providing *all* our open datasets. But, as future use cases might require, we also foresee (and publish) a data catalog 'Soundcloud', grouping datasets that are published on the [platform 'Soundcloud'](https://soundcloud.com/beeldengeluid). This way, we have a [data catalog that contains only soundcloud datasets](http://data.beeldengeluid.nl/id/datacatalog/002), that are also part of the general data catalog, containing not only soundcloud, but everything. 

How we want to structure our data catalogs is open for discussion. Do we want all open beelden sets to be in a data catalog? Do we want all our dataset on Wikimedia in a separate data catalog? Else?




