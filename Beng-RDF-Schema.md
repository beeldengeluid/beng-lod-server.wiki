The schema can be found in the `resources folder of this Github project. An overview image is shown below. Note that the root superclass is rdfs:Class, NOT owl:Class - this error is an issue with the Protege editor.

![Beng Schema](https://github.com/beeldengeluid/beng-lod-server/blob/master/resource/images/bengSchema.png)

Design decisions
- We will use RDF and RDFS, not OWL, to keep it simpler and easier to use
- We are removing intermediate steps in the original metadata that are unnecessary in RDF. For example, bg:carriers.bg:carrier can simply be bg:carrier, as RDF allows multiple uses of the same relationship, so multiple carriers can be indicated by simply adding multiple triples with the bg:carrier predicate
- We will rename properties to use verbs, to make the schema clearer. E.g. bg:carrier will become bg:hasCarrier
- We will further rename properties where they are confusing (e.g. sequenceNumber, sequencenumber, @sequencenumber are three different properties with very similar names, these will be changed)
- We will remove classes that contain only one property. E.g. MainTitle only contains the property title, so this will be replaced by the property hasMainTitle
- [As properties should not have more than one domain in RDF](https://stackoverflow.com/questions/23724182/rdfs-same-property-for-multiple-domains), and we don't want to use owl:union, we will create superclasses where necessary to be able to describe the domain of the property
- An overview of the changes in classes and properties can be found [here] (https://docs.google.com/spreadsheets/d/1EANmYMOagq8fZhzAV7h6GXbt6bVEHeQQXNctPazPiAI/edit?usp=sharing)

* An interactive page for navigating the schema classes and properties can be found [here](http://data.rdlabs.beeldengeluid.nl/schema/). Note that this site is yet only internal (start NISV VPN). The Open Data Lab might be the initiative that opens up information on this data.
