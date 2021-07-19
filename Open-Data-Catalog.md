This page describes the work on the Publishing of open datasets at NISV. 

### Dataset spreadsheet
As part of the work we do to publish our Media Catalogue in LOD, we created a workflow that enables product owners (like Jesse) and data managers (like Dimitra) to edit a Google spreadsheet. This document is read by a [client program](https://github.com/beeldengeluid/beng-lod-server/blob/%2313_publish_jsonld_datasets/src/util/DatasetSheetImporter.py) that imports the data from the spreadsheet and converts it to RDF.
The RDF is written to a Turtle file that is used as the basis for publishing datasets in the beng-lod-server.

### Requirement Datasets
We follow the [requirements for datasets](https://netwerk-digitaal-erfgoed.github.io/requirements-datasets/) as specified by the Dutch Heritage Network (NDE).

### Open Datasets 
The Netherlands Institute for Sound and Vision is publishing datasets within several initiatives and projects. For example, within the [project WO2 Open Data Depot](https://www.oorlogsbronnen.nl/nieuws/project-wo2-open-data-depot), NISV published Films from the NSB Filmservice. These were acquired by the Dutch government and are currently legally Public Domain mark video material. It is published to show how the NSB published propagandafilms during the WO2 years.

Some of the information about these open datasets is collected within several web pages, like [Sound and Vision LABS](https://labs.beeldengeluid.nl/datasets#index), but the datasets as entities on the web were not yet published in a common description. The datasets that the beng-lod-server now published are grouped in a [DataCatalog](https://schema.org/DataCatalog), a class that is described in the schema.org ontology. 

## Data Catalog
While working on the conversion of the Dataset Spreadsheet to proper schema.org Datasets, awareness arose that we have actually multiple datacatalogs at NISV. Some of the public domain datasets are published on the platform 'Open Beelden'. Some of these datasets are also published via other routes on other platforms, like EUScreen or Wikimedia. Therefor, it seems reasonable to not only group our datasets in one datacatalog 'Sound and Vision', but differentiate in the platforms that contain multiple datasets.
So, the intitial dataset is http://data.beeldengeluid.nl/id/datacatalog/001, providing *all* our open datasets. But, as future use cases might require, we also foresee (and publish) a data catalog 'Soundcloud', grouping datasets that are published on the [platform 'Soundcloud'](https://soundcloud.com/beeldengeluid). This way, we have a [data catalog that contains only soundcloud datasets](http://data.beeldengeluid.nl/id/datacatalog/002), that are also part of the general data catalog, containing not only soundcloud, but everything. 

* Example data catalog:
```    {
      "@id": "http://data.beeldengeluid.nl/id/datacatalog/002",
      "@type": "https://schema.org/DataCatalog",
      "https://schema.org/dataset": [
        {
          "@id": "http://data.beeldengeluid.nl/id/dataset/0007"
        },
        {
          "@id": "http://data.beeldengeluid.nl/id/dataset/0005"
        },
        {
          "@id": "http://data.beeldengeluid.nl/id/dataset/0004"
        },
        {
          "@id": "http://data.beeldengeluid.nl/id/dataset/0006"
        }
```

| Required properties | Description |
| --- | --- |
| @id | the identifier for the data catalog. If this HTTP URI is derferenced, the data for the catalog is returned. |
| name | a short title for the data catalog | 
| description | A description of what is in the dataset |
| publisher | AN identifier for the person or organisation responsible for publication. In our case we use the Homepage as the HTTP URI |

**To be discussed:** How do we want to structure our data catalogs? Do we want all open beelden sets to be in a data catalog? Do we want all our dataset on Wikimedia in a separate data catalog? Else?

## Distribution
One thing that we need to know about the data catalog is the structure within the datasets. We follow NDE requirements that state that a dataset contains at least one (validated) distribution. 
* Here is an example of a distribution (called DataDownload) from the dataset 'Radio Herrijzend Nederland' in JSON-LD serialization, following the schema.org vocabulary:
```
    {
      "@id": "http://data.beeldengeluid.nl/id/datadownload/0006",
      "@type": "https://schema.org/DataDownload",
      "https://schema.org/contentUrl": {
        "@id": "https://soundcloud.com/beeldengeluid/sets/radio-herrijzend-nederland"
      },
      "https://schema.org/encodingFormat": "audio/wav",
      "https://schema.org/inLanguage": "nl-NL",
      "https://schema.org/license": {
        "@id": "http://creativecommons.org/publicdomain/mark/1.0/deed.nl"
      },
      "https://schema.org/name": {
        "@language": "nl",
        "@value": "Radio uitzendingen van Radio Herrijzend Nederland van Beeld en Geluid op Soundcloud"
      },
      "https://schema.org/usageInfo": {
        "@id": "https://developers.soundcloud.com/docs/api/guide"
      }
    },
```
These datasets are provided with a URI that is issues on the data.beeldengeluid.nl domain. This domain is under our control, so we can control what we publish and how we manage the domain.

| Required properties | Description |
| --- | --- |
| name | name describing the data download |
| encodingFormat | the mime_type for the data download | 
| contentUrl | a reference to an online URL that enables users to get the actual content. |
| usageInfo | When the contentUrl provides a service that has a non-standard API than documentation is needed and this property leads the user to the right place. | 

**To be discussed:**
* Now what to do with cases where the contentUrl gives us the data itself (the audio/video), but not the metadata. Usually, it is the other way around: a service is providing metadata and the metadata contains a download URL for the audio/video data itself (like OAI-PMH providing Dublin Core formatted data).

