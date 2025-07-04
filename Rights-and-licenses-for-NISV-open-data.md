This page is dedicated to describe the way rights are stored within DAAN and the mapping of this information to license URL's to be used on the web. Because the beng-lod servers aims to provide the collection items in an open data environment, we need to append license information about the items. For a user of the open data it is important to know per item whether it is in copyright or published under a Creative Commons license. This is described further in the architecture pattern [here ](https://dera.netwerkdigitaalerfgoed.nl/index.php/Auteursrechten_en_licenties).

For online digital heritage there are guidelines to publish items including the rights status: [rightsstatements.org](https://rightsstatements.org/en/)
Even more, there are several [Creative Commons licences](https://creativecommons.nl/uitleg/) available that creators of creative works can use to permit users several ways of (re-)use of published content. 

For DAAN collection system the available rights and license information is primarily collected to answer the question: Does the current user need a license or is the item blocked?

The challenge for open data is to map the collected license and rights information in DAAN to the online available licenses. Below is an attempt to bring some clear decisions and highlight the necessary fields needed to answer the question: What is current copyright status of the item?

## DAAN metadata fields for determining licenses

DAAN label | Data Flex store | Definitie 
---------- | ---------------- | ------ 
Asset Rights: License | nisv.rightslicense | Dit veld wordt gebruikt om het verloop van het licentieproces te bepalen.
IPR combined (IPR status) | nisv.iprcombined | Veld dat op basis van de waardes in het veld IPR Metadata 'IPR Terms for re-use' wordt berekend (o.b.v. rights matrix). De waarde in het veld  'IPR Status' is samen met het veld 'Ethical/Private combine' de bron voor de berekening van de waarde in het veld Asset rights License.
Ethical/Private combined | nisv.ethicalprivatecombined | Veld dat op basis van de waardes in 'Ethical/Private tabel' wordt berekend (o.b.v. rights matrix). De waarde in het veld 'Ethical/Private combine' is samen met het veld 'IPR Status' de bron voor de berekening van de waarde in het veld Asset rights License.
Collection groups | nisv.collectionsgroup.collectionsgroup.dir | Zeer grove indeling van de catalogus, bedoeld ter ondersteuning bij het zoeken op de portal. Op basis van business rules wordt de juist Collection Groups toegekend bij automatische instroom RTV. Op de MPP kan de Collection Group gebruikt worden als ingang. Het is een bewuste keuze geweest om het aantal klein te houden. Op dit moment zijn er 7 in gebruik (Commerciële omroepen, Publieke omroepen, Regionale omroepen, Beeld en Geluid, Handelsplaten, Overige en Tweede Kamer). Er is verder er geen andere logica dan ‘zoekingang’ gebouwd op dit veld.
License condition | nisv.licensecondition | Voorwaarden voor (her)gebruik, zoals CC-BY-SA.

For each asset the field **nisv.rightslicense** has a status value that indicates what type of license is appropriate for the user.

Status | Definition
------------- | -------------
License free | De waarde 'License Free' geeft de mogelijkheid om zonder tussenkomst van Beeld en Geluid direct materiaal te bestellen en te downloaden.
Blocked | De waarde 'Blocked' leidt ertoe dat het materiaal niet besteld kan worden.
License check | Bij de waarde 'Licence check' wordt een geautomatiseerde controle uitgevoerd waarbij bepaalde gebruikers (van een pool, of eigen materiaal) zonder tussenkomst van Beeld en Geluid het materiaal kunt bestellen en downloaden.
Required license | Bij de waarde 'Required license' moet er altijd een licentie worden verkregen, ook voor eigen materiaal en door interne gebruikers.
Orphan status | De waarde 'Orphan status' heeft als gevolg dat het materiaal direct kan worden gedownload.

### Licenses for 'License check' status
The status 'License check' gives an indication for further research whether the user needs a license. In itself this doesn't say anything about the copyright status of the work. For that, we can check an additional field 'Collections Group' that contains a rough categorization for the whole catalogue. When we can't determine the exact status of the item, we choose to assign the [In Copyright](http://rightsstatements.org/vocab/InC/1.0/) license.

Status | nisv.collectionsgroup.collectionsgroup.dir | License
---------- | ---- | -------
License check | 'Commerciële omroepen', 'Publieke omroepen', 'Regionale omroepen', 'Handelsplaten' | [In Copyright](http://rightsstatements.org/vocab/InC/1.0/)
License check | 'Tweede Kamer' | In Copyright (Staat de Nederlanden is owner), but there are [specific license conditions](https://www.tweedekamer.nl/sites/default/files/atoms/files/licentievoorwaarden_audiovisueel_materiaal_tweede_kamer.pdf).
License check | 'Beeld en Geluid' or 'Overige' | [Copyright Not Evaluated](http://rightsstatements.org/vocab/CNE/1.0/)
License check |  | [Copyright Not Evaluated](http://rightsstatements.org/vocab/CNE/1.0/)

### Licenses for 'Required license'
For items with the 'Required license' status it is less obvious what the rights status is. It is possible that a 'Public domain' classification was given, but the user still needs a license because of ethical or private considerations. On the other hand, copyright might not have been evaluated, but ethical and private considerations require a license. The table below describes several cases where we are able to determine the rights status. When we can't determine the exact status of the item, we choose to assign the [In Copyright](http://rightsstatements.org/vocab/InC/1.0/) license.

Status | nisv.iprcombined | nisv.ethicalprivatecombined | nisv.collectionsgroup.collectionsgroup.dir | License
---------- | ---- | ---- | ---- | -------
Required license | Required license | | Commerciële omroepen, Publieke omroepen, Regionale omroepen, Handelsplaten | [In Copyright](http://rightsstatements.org/vocab/InC/1.0/)
Required license | Public domain | Required license | | [Other legal restrictions](http://rightsstatements.org/vocab/NoC-OKLR/1.0/)
Required license | MISSING | Required license | 'Beeld en Geluid', 'Overige' | [Copyright Not Evaluated](http://rightsstatements.org/vocab/CNE/1.0/)
Required license | Required license | Required license | 'Beeld en Geluid', 'Overige' | [In Copyright](http://rightsstatements.org/vocab/InC/1.0/)

### Licenses for 'Blocked'
There is a license available for items that are in Public Domain, but have [other legal restrictions](http://rightsstatements.org/vocab/NoC-OKLR/1.0/). On the other hand, there is no license available for items that are In Copyright, but are blocked for other (ethical or private) reasons. Still, items that are Blocked without any additional IPR information (and therefor not in Public Domain), can be classified according to the Collection Group (like for status 'License check'). Any suggestions to improve licensing for items with status Blocked are welcome! When we can't determine the exact status of the item, we choose to assign the [In Copyright](http://rightsstatements.org/vocab/InC/1.0/) license.

Status | nisv.iprcombined | nisv.collectionsgroup.collectionsgroup.dir | License
---------- | ------ | ---- | -------
Blocked | None or 'Blocked' | 'Commerciële omroepen', 'Publieke omroepen', 'Regionale omroepen', 'Handelsplaten' | [In Copyright](http://rightsstatements.org/vocab/InC/1.0/)
Blocked | None or 'Blocked' | 'Beeld en Geluid' or 'Overige' | [Copyright Not Evaluated](http://rightsstatements.org/vocab/CNE/1.0/)

### Licenses for 'Released'
The value ‘Released’ for nisv.rightslicense will disappear in the near future. Asset items will move to the category 'License free' with a chosen license or public domain. For now, rightsholders that have their items released can choose a license from a popup window in DAAN and the result will be written in the field **nisv.licensecondition**. 

**04-07-2025 It appears that 'Release' with 'Public domain' items are made available, in contrast with the policy claim above. We need to change the license conversion.**

NB: Please note that 'Released'-items that have a nisv.iprcombined value 'Orphan status' belong to tenant EYE, so they are not part of the NISV open data. 

While looking for a better solution, we currently choose to assign the [Copyright Not Evaluated](http://rightsstatements.org/vocab/CNE/1.0/) license when we can't determine the exact license of the item.

Status | nisv.iprcombined | nisv.ethicalprivatecombined | nisv.licensecondition | License
---------- | ---- | ---- | ---- | -------
Released | Public domain | | | [Public Domain Mark](https://creativecommons.org/publicdomain/mark/1.0/)
Released | Orphan status | | | [EU Orphan Work](http://rightsstatements.org/vocab/InC-OW-EU/1.0/)
Released | Released under license | Assessed, not blocked | CC-BY, CC-BY-SA | [CC-BY](https://creativecommons.org/licenses/by/4.0/), [CC-BY-SA](https://creativecommons.org/licenses/by-sa/4.0/)

### Licenses for 'License free'
The status 'License free' is chosen from a DAAN centric perspective. Assets are not license free at all, but DAAN users will not have to acquire a DAAN license to have access to these items. This is because the rightsholders have chosen to publish their work under a Creative Commons license or Publlic Domain Mark. So, still the items from 'License free' are available under license conditions.

#### 'Orphan status'
NISV doesn't have any orphan works yet.

#### 'Released by rightsholder'
As in 'Released'.

Status | nisv.iprcombined | nisv.ethicalprivatecombined | nisv.licensecondition | License
---------- | ---- | ---- | ---- | -------
License free - Released by rightsholder | Public domain | | | [Public Domain Mark](https://creativecommons.org/publicdomain/mark/1.0/)
License free - Released by rightsholder | Orphan status | | | [EU Orphan Work](http://rightsstatements.org/vocab/InC-OW-EU/1.0/)
License free - Released by rightsholder | Released under license | Assessed, not blocked | CC-BY, CC-BY-SA | [CC-BY](https://creativecommons.org/licenses/by/4.0/), [CC-BY-SA](https://creativecommons.org/licenses/by-sa/4.0/)

#### 'Public domain'
For items that are in the public domain, still a license can be required, because of private or ethical restrictions. If there is no restriction, the license is Public Domain mark.

Status | nisv.iprcombined | nisv.ethicalprivatecombined | License
---------- | ---- | ---- | -------
License free - Public domain | Public domain | Required license | [Other legal restrictions](https://rightsstatements.org/page/NoC-OKLR/1.0/?language=nl)
License free - Public domain | Public domain | Assessed, not blocked | [Public Domain Mark](https://creativecommons.org/publicdomain/mark/1.0/)

## Overview of NISV rights and licenses

[[Images/Rights and licenses - oktober_02.png]]