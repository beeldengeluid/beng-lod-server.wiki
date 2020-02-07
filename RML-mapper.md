RML defines mappings from relational sources, e.g. JSON, CSV or XML, to RDF. It allows you to specify how to iterate through the source, and what the path is that will get the property you want (using Xpath for XML). The mapping is defined in such a way as to be reusable for another data format with minimal adaptions. Both remote sources and local files can be mapped. A single mapping can also combine sources of different formats (not yet an issue for us). The specification is planned to be submitted to be a standard, but is still in draft after six years.

In [this issue](https://github.com/beeldengeluid/beng-lod-server/issues/64) we looked at the suitability of RML for creating linked data for our archive. We have potentially two different data formats - XML (OAI-PMH) and JSON (backbone), and we see a possible benefit of RML in allowing us to map both data types in the same way. An additional benefit could be the fact that RML is based on standards.

We have tested RML with a core set of metadata fields - title, description, creators, personnames, locations, publications, distribution channel, sort date and tags (keywords) - for three example XML files. This test produced the following findings:

### Instructions for running
* Check out project from Github
* Install using 'mvn install' command in your IDE
* Create a 'data' folder in the project and put your mapping file there
* Run the created jar (in the target folder) with the be.ugent.rml.cli.Main.java class as main class, and the command line arguments: `-m data\mapping.ttl -o data\testOut.rq` (Note: the paths MUST be relative to the rmlmapper project location)
* Note, the data source is specified in the mapping file, not in the arguments
* If you get an error message about port already being in use, kill any applications you have running on port 8080
### Positive points
* All the metadata fields were successfully mapped using RML
* RDF included language tags, data types and classes (where specified)
* Mapping is understandable after getting to know the format a little
* Performance was fine - 0.6s for one program
* Code is in active development (last commit Nov 2019)

### Negative points
* Mapping must be created in a text editor as their UI editor is not (yet) available
* Errors are not handled very well. For example, when the code cannot find the mapping file, it returns an error about there being no triplemaps in the file. The mapping file validation is not very strict, using 'rr:reference' instead of 'rml:reference' produces no errors, but no data either
* If there is a fault in the mapping (but not in the syntax) then no error is produced, the data is simply not written (similar to XSLT in this respect)
* The code (or the code in combination with Eclipse) seems a little unstable - after running fine for a while, a unit test failed by a new mvn:install. This remained even after discarding changes in Github and importing the project into Eclipse again. Had to comment out the test in question to continue.
* The SQL unit test sometimes fails due to the mariadb instance getting confused. This is usually solved by installing again.
* At present, the mapping only works if the namespace prefixes are removed from the qnames in the XML (e.g. bg:title -> bg_title). A brief attempt to fix this by setting the XML context in the Xpath in the RMLmapper failed.
* The resource URI can't be created using the prefix, need the full URL (which gives more chance for a typing error)

### Questions needing further investigation  
* Use of qnames in output RDF to improve readability

### Preliminary conclusions
Although there are points of concern, RML appears promising enough to make it worthwhile expanding the test to trying out JSON, with remote sources, and adding more metadata fields. We will also look into the questions listed above

### References
* [RML site](http://rml.io/index.html)
* [RML specification](http://rml.io/spec.html)
* [RML mapper](https://github.com/RMLio/rmlmapper-java/)
* [Paper describing RML](http://events.linkeddata.org/ldow2014/papers/ldow2014_paper_01.pdf)
