Welcome to the beng-lod-server wiki!

****THIS PAGE IS OUTDATED****

****THE OAI2LOD SERVER IS NOW REPLACED WITH A NEW DAAN2LOD SERVER****

* `/resource` contains XSLT transformations and the RDF schema for Beeld en Geluid data.
* `/src` contains the source code for the Flask webserver.

The solution:
* transforms data from the OAIPMH server in bg format directly to RDF.

Try it out at: http://data.rdlabs.beeldengeluid.nl/

First click on LOD to expand the API:

![](https://github.com/beeldengeluid/beng-lod-server/blob/lod-handler-development-mari/resource/images/LOD.PNG)

Then click on Get next to the /resource path

![](https://github.com/beeldengeluid/beng-lod-server/blob/lod-handler-development-mari/resource/images/get.PNG)

Then click on Try it out!

![](https://github.com/beeldengeluid/beng-lod-server/blob/lod-handler-development-mari/resource/images/try%20it%20out.PNG)

Fill in the identifier of your item, and enter its level - program, segment, series or season

![](https://github.com/beeldengeluid/beng-lod-server/blob/lod-handler-development-mari/resource/images/example.PNG)

You will see the RDF for the item in the response

![](https://github.com/beeldengeluid/beng-lod-server/blob/lod-handler-development-mari/resource/images/response.PNG)
## Notes
* Currently, the UI only show application/json as response type. The API though is able to return rdf/xml, json-ld, turtle and n3 formatted data as well. Use the example curl request to experiment with the different response formats.
![picture of the UI showing response types available](https://github.com/beeldengeluid/beng-lod-server/blob/master/resource/images/dropdown_formats.png)

* The transformation can be used for both GetRecord and Listrecords type of OAI-PMH queries, thus providing a way to both serve single RDF documents on the resource URI and bulk imports for the whole catalogue into some triple store.
* The transformation is build for the current published records on the OAI-PMH server. There is an indication that the format of these records will change in the future, which will imply that we will have to rewrite the transformation, but the schema can stay pretty stable as-is.

## TODOS
* Add an overview image showing the architecture for the LOD server.


Contact:
wmelder, mwigham, jblom




