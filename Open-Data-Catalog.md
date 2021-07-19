## Introduction
The Netherlands Institute for Sound and Vision is publishing datasets within several initiatives and projects. For example, within the [project WO2 Open Data Depot](https://www.oorlogsbronnen.nl/nieuws/project-wo2-open-data-depot), NISV published Films from the NSB Filmservice. These were acquired by the Dutch government earlier and are part of the NISV catalogue. The dataset is legally Public Domain mark video material. It is published to show how the NSB published propagandafilms during the WO2 years.

Some of the information about these open datasets is collected within several web pages, like [Sound and Vision LABS](https://labs.beeldengeluid.nl/datasets#index), but the datasets as entities on the web were not yet published in a common description. 

## Requirement Datasets
The datasets that the beng-lod-server now publishes are grouped in a [DataCatalog](https://schema.org/DataCatalog), a class that is described in the schema.org vocabulary. We follow the [requirements for datasets](https://netwerk-digitaal-erfgoed.github.io/requirements-datasets/) as specified by the Dutch Heritage Network (NDE).

## Dataset spreadsheet
As part of the work we do to publish our Media Catalogue in LOD, we created a workflow that enables product owners (like Jesse) and data managers (like Dimitra) to edit a Google spreadsheet. Any open dataset that is published can be added and desribed here, using simple tabular formatted data entry. This document is read by a [client program](https://github.com/beeldengeluid/beng-lod-server/blob/%2313_publish_jsonld_datasets/src/util/DatasetSheetImporter.py) that imports the data from the spreadsheet and converts it to RDF.
The RDF is written to a Turtle file that is used as the basis for publishing datasets in the beng-lod-server.
We do have introduce restrictive rules to editing the spreadsheet, in order to make it possible that the spreadsheet is processed automatically the way we want it. 
* First, to disambiguate at data entrance, we had to introduce a separate worksheet for every type of information (DataCatalog, Dataset, DataDownload, Organization). This is needed, because some of the types have identical names for their properties, like 'name' or '@id'. 
* names, alternateName and description are descriptive fields that can contain free formatted text. Multiple lines per cell are allowed. Each line will be processed as separate triple in the data catalog. Also, a language attribute will be attached. The line needs to end with '@en' or '@de' if the describing text is in a certain language. If no language is added, the default tag will be '@nl'. An example is a description field containing: ```Metadata for the catalogue objects that are provided by Netherlands Institue for Sound and Vision.@en``` This line will end up as a triple in the data catalog like this: 
```      
      "https://schema.org/description": {
        "@language": "en",
        "@value": "Metadata for the catalogue objects that are provided by Netherlands Institue for Sound and Vision."
      },
```
This example is provided in [JSON-LD](https://json-ld.org/). Another popular format is [Turtle](https://www.w3.org/TR/turtle/), a W3C recommendation, what will result in the same snippet of the property as:
```
    schema:description "Metadata for the catalogue objects that are provided by Netherlands Institue for Sound and Vision."@en ;
```
* One more thing that is needed to link the Distribution (or DataDownload) and the Dataset in the spreadsheet together, is that the DataDownload needs an @id that is a proper URI. Earlier, some text strings were used, like 'europeana_soundcloud' or whatever, but this way it is not possible to automatically generate RDF. Summarizing, the DataDownload needs a URI that follows this pattern:
```http://data.beeldengeluid.nl/id/datadowload/{4-digit-zero-padded-number}```

## Dataset
So, in the previous paragraph we spoke about preparing information or metadata on datasets to publish the dataset. We use the recommended class [https://schema.org/Dataset](https://schema.org/Dataset) to describe the dataset and its properties. We created a spreadsheet that contained the required properties for publication and we introduced some 'soft' constraints on the spreadsheet. We only have to list the properties here and show an example of a Dataset (Turtle formatted):
```
<http://data.beeldengeluid.nl/id/dataset/0001> a schema:Dataset ;
    schema:creator <https://www.beeldengeluid.nl> ;
    schema:description "Metadata for the catalogue objects that are provided by Netherlands Institue for Sound and Vision."@en ;
    schema:distribution <http://data.beeldengeluid.nl/id/datadownload/0001>,
        <http://data.beeldengeluid.nl/id/datadownload/0002> ;
    schema:inLanguage "nl-NL" ;
    schema:includedInDataCatalog <http://data.beeldengeluid.nl/id/datacatalog/001> ;
    schema:license <https://creativecommons.org/publicdomain/zero/1.0/> ;
    schema:mainEntityOfPage <https://www.beeldengeluid.nl/collectie> ;
    schema:name "Beeld en Geluid catalogus"@nl ;
    schema:publisher <https://www.beeldengeluid.nl> .
```
Another example (JSON-LD) formatted:
```
    {
      "@id": "http://data.beeldengeluid.nl/id/dataset/0001",
      "@type": "https://schema.org/Dataset",
      "https://schema.org/creator": {
        "@id": "https://www.beeldengeluid.nl"
      },
      "https://schema.org/description": {
        "@language": "en",
        "@value": "Metadata for the catalogue objects that are provided by Netherlands Institue for Sound and Vision."
      },
      "https://schema.org/distribution": [
        {
          "@id": "http://data.beeldengeluid.nl/id/datadownload/0001"
        },
        {
          "@id": "http://data.beeldengeluid.nl/id/datadownload/0002"
        }
      ],
      "https://schema.org/inLanguage": "nl-NL",
      "https://schema.org/includedInDataCatalog": {
        "@id": "http://data.beeldengeluid.nl/id/datacatalog/001"
      },
      "https://schema.org/license": {
        "@id": "https://creativecommons.org/publicdomain/zero/1.0/"
      },
      "https://schema.org/mainEntityOfPage": {
        "@id": "https://www.beeldengeluid.nl/collectie"
      },
      "https://schema.org/name": {
        "@language": "nl",
        "@value": "Beeld en Geluid catalogus"
      },
      "https://schema.org/publisher": {
        "@id": "https://www.beeldengeluid.nl"
      }
    },
```

| Required properties | Description |
| --- | --- |
| @id | the identifier for the data catalog. If this HTTP URI is derferenced, the data for the catalog is returned. |
| name | a short title for the data catalog | 
| description | A description of what is in the dataset |
| license | Necessary property to make public under which license the dataset is published. |
| distribution | at least one proper distribution (or datadownload) is needed |
| publisher | An identifier for the person or organisation responsible for publication. In our case we use the Homepage as the HTTP URI |


## Data Catalog
While working on the conversion of the Dataset Spreadsheet to proper schema.org Datasets, awareness arose that we have actually multiple datacatalogs at NISV. Some of the public domain datasets are published on the platform 'Open Beelden'. Some of these datasets are also published via other routes on other platforms, like EUScreen or Wikimedia. Therefor, it seems reasonable to not only group our datasets in one datacatalog 'Sound and Vision', but differentiate in the platforms that contain multiple datasets.
So, the intitial dataset is http://data.beeldengeluid.nl/id/datacatalog/001, providing *all* our open datasets. But, as future use cases might require, we also foresee (and publish) a data catalog 'Soundcloud', grouping datasets that are published on the [platform 'Soundcloud'](https://soundcloud.com/beeldengeluid). This way, we have a [data catalog that contains only soundcloud datasets](http://data.beeldengeluid.nl/id/datacatalog/002), that are also part of the general data catalog, containing not only soundcloud, but everything. 

* Example data catalog published at <http://data.beeldengeluid.nl/id/datacatalog/002>:
```
    {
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
      ],
      "https://schema.org/description": {
        "@language": "nl",
        "@value": "Collecties beschikbaar gesteld onder een open licentie op Soundcloud"
      },
      "https://schema.org/name": {
        "@language": "nl",
        "@value": "Beeld en Geluid op Soundcloud"
      },
      "https://schema.org/publisher": {
        "@id": "https://www.beeldengeluid.nl"
      }
    },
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

## OpenAPI specification
When the datasets endpoint are available on the beng-lod server, the Open API specification will provide a UI that enables to try out the endpoints.
[[Images/open_data_lab.png]]

**Note:** the GTAA is published under the namespace ```http://data.beeldengeluid.nl/gtaa/{concept notation}|{conceptscheme name}```. In the beng-lod-server we have added a wrapper around the current SKOS Concept publication, making it possible to get proper RDF in any serialization: ```http://data.beeldengeluid.nl/concept/{concept notation}```. After the current thesaurus project has finished, we will be able to refer to the new open interface to the GTAA, also under the data.beeldengeluid.nl domain. It is wise to communicate with the development team about this, so that we have mutual understanding and a better outcome.

**To be discussed:** The ID for catalogue resources is currently an internal item ID prefixed with the path ```/resource/{daan_type}/{daan_id}```. It is probably better to standardize on the path ```/id/{daan_type}/{daan_id}```, so that we get identifiers like ```http://data.beeldengeluid.nl/id/program/2101608170159135731```

**Note:** The LOD server is still experimental. Because copyright is always tricky, we still have the server behind the VPN on the 'internal' network at the subdomain: ```data.rdlabs.beeldengeluid.nl```