| Factor       | OAI-PMH | Backbone  | Comment |
|:-------------: |:-------------:| :-------------:| :-------------:|
| Ad hoc access | Yes | Via a triple store, or possibly via the Storage API (need to test) | |
| Initial load | Requires script to get IDs (via OAI) and retrieve all the data | Automatically ||
| Retrieval of specific set | Requires script to get IDs and retrieve all the data |  Requires script to get IDs, retrieval possibly via Storage API (need to test) | Can retrieve IDs from the OAI if want a date range, otherwise would need to query a triple store)|
| Incremental updates |  Requires script to get IDs (via OAI) and retrieve all the data | Automatically |  | 
| Upload to triple store | Yes | Yes | Both produce turtle files, upload step is then identical |
| Reconciliation of GTAA concepts | automatically | automatically | reconciliation is done during the conversion to RDF |
| Suitability for Media Suite | Limited to publicly available metadata | Same data as Media Suite | |
| Suitability for public LOD | Yes | Data would have to be filtered | |
| Performance | Ad hoc access is fast enough for easy browsing | Processing of backbone messages takes about a second per message (calculated from time for a number of items divided by the number of items processed). Need to test with Storage API for ad hoc access | Loading to triple store is slow, but this is common to both|
| Fit with x-omgeving | Stand-alone | Could combine with backbone for Elastic Search - but is this desirable? | |
