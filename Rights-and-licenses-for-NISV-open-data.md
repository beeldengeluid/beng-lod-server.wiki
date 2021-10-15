This page is dedicated to describe the way rights are stored within DAAN and the mapping of this information to license URL's to be used on the web. Because the beng-lod servers aims to provide the collction items in an open data environment, we need to append license information about the items. For a user of the open data it is important to know with item based granularity whether the item is in copyright or published under a Creative Commons license. 

### Rights and licenses for digital heritage
For online digital heritage there are guidelines to publish items including the rights status: [rightsstatements.org](https://rightsstatements.org/en/)
Even more, there are several [Creative Commons licences](https://creativecommons.nl/uitleg/) available that creators of creative works can use to permit users several ways of (re-)use of published content. 

### DAAN Statuses explained (in Dutch)

DAAN Status | Definition
------------- | -------------
License free | De waarde 'License Free' geeft de mogelijkheid om zonder tussenkomst van Beeld en Geluid direct materiaal te bestellen en te downloaden.
Blocked | De waarde 'Blocked' leidt ertoe dat het materiaal niet besteld kan worden.
License check | Bij de waarde 'Licence check' wordt een geautomatiseerde controle uitgevoerd waarbij bepaalde gebruikers (van een pool, of eigen materiaal) zonder tussenkomst van Beeld en Geluid het materiaal kunt bestellen en downloaden.
Required license | Bij de waarde 'Required license' moet er altijd een licentie worden verkregen, ook voor eigen materiaal en door interne gebruikers.
Orphan status | De waarde 'Orphan status' heeft als gevolg dat het materiaal direct kan worden gedownload.

### Mapping of DAAN metadata to licenses

DAAN label | Data Flex store field | Values
---------- | --------------------- | ------
Asset Rights: License | nisv.rightslicenseterms | License free, Blocked, License check, Required license, Orphan status
