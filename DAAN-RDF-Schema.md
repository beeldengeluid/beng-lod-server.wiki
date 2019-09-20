We are currently developing an RDF schema for the DAAN datamodel now used at Sound and Vision. It is not the intention to faithfully represent the entire DAAN model, but rather to select those parts that are useful to external parties. We also aim to represent the 'real-life' concepts and their relations, rather than their precise implementation in DAAN - e.g. the concepts logtrackitem and segment in DAAN are not readily understandable to external parties. 

We will develop the schema iteratively, allowing opportunities to test it with the data and queries, and to discuss it with metadata and RDF experts. We are starting with a subset of the DAAN model. Some of the things we exclude now will remain excluded - e.g. internal administrative details such as who is the signer - and some will be introduced to the model later on, such as metadata enrichments and timing details of carriers and clips.

It may also be helpful to split the schema into a core version with all essential metadata fields, and an extended version with more detail (possibly also a technical version with the technical information). This avoids overwhelming a user with unwanted details.The exact division (and whether a division is desirable) is subject to further testing and discussion. A possible division is given in [this spreadsheet.](https://docs.google.com/spreadsheets/d/15rP7aMZj5nTrf8WFmBTgBwSIoobM7t3febRGse6rHAg/edit?usp=sharing).  The class hierarchy of the current full version of the schema is shown below. 

## Full schema
![Beng Full Schema](https://github.com/beeldengeluid/beng-lod-server/blob/daan-schema/resource/images/bengSchema.png)

## Simplifications of model
* Logtrackitems have been split into the concepts Clip (for scene descriptions) and Enrichment (in the future, for enrichments such as speech recognition, term extraction etc.) 
* Carriers are direct properties of Programmes and Clips, rather than the carriers referring back to the programme/clip
* Simplifying domains of properties: RDF does not allow defining a property on a union of two concepts - e.g. we cannot define a property that is applicable to a Carrier OR a Publication. Instead, we need to define a superclass of those concepts, and use that as the domain. E.g., for Recording and Publication, which both have a start and end date, we have defined the superclass Activity. Sometimes this approach would require the creation of some really awkward superclasses. In those cases, we have used one of two alternative approaches:
    * Define the domain on an existing superclass, even though some subclasses of this superclass don't use the property. 
      E.g., hasNumberOfEpisodes is only relevant for Series and Season, but to avoid having to create some superclass such
      as 'SequenceOfProgrammes', we simply define the domain as Archive Metadata Object. This means that the property
      could also be used on a Programme or Clip, even though it would be meaningless. This is acceptable, as the schema is
      not going to be used to control input.
    * Leave the domain empty. We do this with properties that are applicable to quite a wide range of objects. 
      E.g. hasAdditionalInformation, hasDuration, hasMetadataStatus.  This has the disadvantage of the property not then
      appearing under these subclasses in the schema.
## Names and comments
We have changed some names to make them easier to understand, e.g. culturalheritage is hasCulturalHeritageCategory. We have added comments to help understand the concepts. These in particular need good review. We also need to take a good look at properties that are quite similar, to see how we can carefully name these and write good comments, so that users understand the distinctions - e.g. properties relating to collections/themes/categories/genres/catalogues.

## Currently excluded fields
Note these are **currently** excluded, they may be added later, as we extend the model or if a use case is found.
* Media group and asset fields - it is not clear what the meaning of these fields is and how they relate to other fields with seemingly similar information
* Ipr/rights - which information is useful to external parties? What is the relationship between the .ipr. fields, the rights fields, and other individual fields such as rightsholder?
* Mdissues - probably not of interest to external parties
* Publicationsgroup - currently only test values for this available, so can't assess its usefulness
* Publishings - related to publication in portals, unclear if this is interesting (possibly for internal overviews)
* OMP - doubt if this is relevant, plus unclear how the age information relates to the age information in Classification
* Tasklist info - internal admin
* Project info - internal admin
* Signer info - internal dmin
* Segments and logtrackitems (with the exception of descriptive fields for Scene Description logtrack items, which have been modelled as a Clip) - these are relevant for timing information and for enrichments, but this is quite complex as well as being specialist information (possibly also subject to copyright in the case of enrichments), so we are leaving this for later
* Various individual fields (see detailed information [here](https://docs.google.com/spreadsheets/d/15rP7aMZj5nTrf8WFmBTgBwSIoobM7t3febRGse6rHAg/edit#gid=1100180947)), in particular for carriers


