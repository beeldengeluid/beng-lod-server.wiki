Welcome to the beng-lod-server wiki!
The LOD server for Beeld en Geluid (beng) serves items from the NISV catalogue management system (DAAN) as linked data. It also provides a mechanism to get data in different profiles, using [profile negotiation](https://www.w3.org/TR/dx-prof-conneg/) (this is intended to become a W3C recommendation). 
Currently, the NISV proprietary schema and the [schema.org ontology](https://schema.org/) are the available profiles.

Publishing beng data as linked data means that each series, season, program and scene description has its own unique identifier, or [CoolURI](https://www.w3.org/TR/cooluris/). This is a stable HTTP URI that provides data about the resource. When you navigate to this url in your browser, you see an HTML page metadata about that item, expressed in the RDF format. _(Note that the HTML page is under construction)_
RDF is the standard framework for making data interoperable on the web, resulting in linked data. Another dataset might link now to a catalogue item, using its URI. So, for example, if the Royal Library (KB) has a book, it can be linked to the TV programme that was an adaptation of the book. Further on, the TV program can link to a concept from the common thesaurus audiovisual archives (GTAA) that again is linked from a  wikidata entry, where additional general information about the writer/actor/presenter can be found. Because of general availability of open datasets and use of shared standards and vocabulary, these links can be traversed starting from different corners of the web. 


The link can also be set in the other direction, so people interested about 'André van Duin' can find all the related material in our archive.

If content is playable or viewable online, a link to the General Public Portal page for the item is provided in the metadata, allowing people to find the location and view the material.

This LOD server transforms the JSON data about our archive assets into RDF representations, each accessible online via its unique identifier. This enables us to collect item descriptions and load them into a triple store, a special database for RDF data. This provides us with a SPARQL service that enables us to search and visualise the data. This potentially gives us possibilities that are not currently available in DAAN or the Media Suite, part of our work will be to discover these new opportunities.

The beng-lod-server also provides information about the open datasets that NISV is publishing. These datasets are part of an [open data catalog](https://github.com/beeldengeluid/x-omgeving/wiki/Open-Data-Catalog).

Please take note of the fact that the data catalog is loaded from the file ```resource/data_catalog.ttl```. This Turtle file can be generated using [beng-dataset-importer](https://github.com/beeldengeluid/beng-dataset-importer) that includes the information from a shared spreadsheet that holds the dataset information. Once the file is refreshed to the beng-lod-server master branch, a push is necessary to have the changes deployed. 

[Here](https://drive.google.com/drive/folders/1X11EQdiMdxyKcAHGyT9YGV5IcyjmVagy?usp=sharing) are some interesting documents with links.