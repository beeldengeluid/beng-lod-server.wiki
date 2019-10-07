The LOD pipeline is the whole process that takes data from the Sound and Vision DAAN database, and delivers it as RDF to users. 
This is still in development, we are looking into alternative parts of the pipeline. 
An existing pipeline has already been built for the old iMMIx archive database, using one particular solution. For the new DAAN archive database, we will compare alternative solutions.

Refer to https://github.com/beeldengeluid/x-omgeving/wiki#overview-future-data-infrastructure-integrated-with-daan for context of this pipeline

1. Transform DAAN data into RDF triples
- Via OAI-PMH
- Via a backbone importer
- From the aggregated ES index for the Media suite (this option is currently on ice)
2. Deliver RDF to users 
- Serve RDF triples for a given resource
    - By requesting from OAI-PMH and serving as RDF
    - By querying an RDF triplestore for the triples
- Serve a subset of the archive as RDF triples
    - By using Google sitemaps to retrieve the concept identifiers and retrieving them from the OAI-PMH
    - By querying an RDF triplestore for the subset
- Query the RDF data
    - Make the triples accessible via a SPARQL endpoint (are there more options than just doing this with a triplestore?)

Note that depending on the choice for the first step, the options in the second step may be more or less complicated. We may also choose for multiple options in parallel, depending on users' needs. 