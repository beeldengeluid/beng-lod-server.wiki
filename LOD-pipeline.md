[TODO: UPDATE]
The LOD pipeline is the whole process that takes data from the Sound and Vision DAAN database, and delivers it as RDF to users. 
This is still in development, we are looking into alternative parts of the pipeline. 

An existing pipeline has already been built for the old iMMIx archive database, using one particular solution. For the new DAAN archive database, we will compare alternative solutions.

Refer to https://github.com/beeldengeluid/x-omgeving/wiki#overview-future-data-infrastructure-integrated-with-daan for context of this pipeline

[TODO: UPDATE AND PRESENT DESIGN]
1. Transform DAAN data into RDF triples
- Via OAI-PMH
- Via a backbone importer
- From the aggregated ES index for the Media suite (this option is currently on ice)
2. Deliver RDF to users 
- Serve RDF triples for a given resource
    - By requesting from OAI-PMH and serving as RDF
    - By requesting from the Storage API and serving as RDF
    - By querying an RDF triplestore for the triples and serving as RDF
- Serve a subset of the archive as RDF triples
    - By using OAI-PMH to get identifiers (only possible for date ranges) and then get triples per identifier as above 
    - By querying an RDF triplestore to get identifiers and then get triples per identifier as above 
    - By querying another source, e.g. ES cluster to get identifiers and then get triples per identifier as above 
- Query the RDF data
    - Make the triples accessible via a SPARQL endpoint (are there more options than just doing this with a triplestore?)

Note that depending on the choice for the first step, the options in the second step may be more or less complicated. We may also choose for multiple options in parallel, depending on users' needs.


[UPDATE 2022-04-08] The current pattern we have implemented for the DAAN2LOD pipeline is:
1. Transform DAAN data into RDF triples
- The beng-lod-server contains a Class SDORDFConcept that has a model and schema.org mapping loaded. It transforms DAAN payload from the flex store to RDF on-the-fly, including a license and a GPP link.
2. Deliver RDF to users 
- Serve RDF triples for a given resource URI using beng-lod-server.
3. Compile all RDF to load into DRF store. 
- LODFileWriterCat to get the RDF.
  - Get the series, season and program identifiers via OAI-PMH.
  - Get the logtrack identifiers for scene descriptions from flex data store using storage DM API.
  - Get RDF for a resource from beng-lod-server.
4. LODFileWriterThes for downloading from GTAA service layer
- Use the OAI-PMH to get all the RDF.
  - Filter out the temporary concept schemes.
