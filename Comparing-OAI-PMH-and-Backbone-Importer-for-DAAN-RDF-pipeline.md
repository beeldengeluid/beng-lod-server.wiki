| Factor       | OAI-PMH | Backbone  | Comment |
|:-------------: |:-------------:| :-------------:| :-------------:|
| Ad hoc access | Yes | Via a triple store, or possibly via the Storage API (need to test) | |
| Initial load | Requires script to get IDs (via OAI) and retrieve all the data | Automatically ||
| Retrieval of specific set | Requires script to get IDs and retrieve all the data |  Requires script to get IDs, retrieval possibly via Storage API (need to test) | Can retrieve IDs from the OAI if want a date range, otherwise would need to query a triple store)|
| Incremental updates |  Requires script to get IDs (via OAI) and retrieve all the data | Automatically |  | 
| Upload to triple store | Yes | Yes | Both produce turtle files, upload step is then identical |