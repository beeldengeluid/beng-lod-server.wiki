Note: these alignments are about aligning the GTAA to other domain ontologies. For aligning the Sound and Vision schema to other schemas, see [this page](https://github.com/beeldengeluid/beng-lod-server/wiki/Mapping-Sound-and-Vision-schema-to-other-schemas)

## Method
At present, we use [SpinqueDesk](http://www.spinque.com/spinque-desk/) for creating alignments. 

Lessons learned are:
* Fuzzy matching rapidly introduces a lot of noise. Even a single-letter difference in a fairly long name can still result in an error - e.g. Morgenstein vs. Morgenstern. 
* Fuzzy matching takes a long time with SpinqueDesk
* Fingerprinting is a good alternative to fuzzy matching, offering compensation for small differences, e.g. punctuation, special characters, whitespace, while staying close to the original text. Even so, it can produce undesirable results - e.g. F. Lo matching with Flo. 
* SpinqueDesk does not try to prevent actions that are too computationally heavy, with the result that the whole application can be brought to a halt by a matching strategy that has not been well thought through
* SpinqueDesk does not indicate why a match has occurred - e.g. if you match on the names and alternative names of a concept, you do not see on the basis of which name the match was made. It is possible to reconstruct this to some extent with additional blocks
## Existing alignments
 * GTAA Onderwerpen to Brinkman thesaurus
 * Non-compliant GTAA Persoonsnamen to Discogs artists
    * [Documentation](https://docs.google.com/document/d/1vbEnbzTdvWPqJlXyOMjnmHscqOxr_9ghz5l6o2FWIjk/edit)
    * [Alignment strategy](
https://desk.spinque.com/2.5/workspace/beeldengeluid/edit/SESSION:wouter:1559123748252?config=discogs  ) (SpinqueDesk login required)

## Potential alignments