## Concepting

I started think of a topic to base my data visualisation around. I wanted to do something spatial on a map, because the geolocations of the objects will be released soon.

## Objecten

I wanted to base my concept around objects of a chart. There are a lot of different objects in the museum collection, with different origins, creating methods and from different time periods. I want to showoff all Japanese objects.

I want to use geolocations to display the objects on their exact location of origin. This way I want to visualize where in Japan most objects come from and display any region bound styles of these objects.

![](https://github.com/RobinFrugte97/functional-programming/blob/master/src/images/schetsPrentenJapan.jpg)

### Data needed:
- Geolocation in Longitude and Latitude.
- Location name of origin.
- Title of the object.
- Creating method.

The SPARQL query I'm using to retrieve the aforementioned data for my application: 

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
	PREFIX dc: <http://purl.org/dc/elements/1.1/>
	PREFIX dct: <http://purl.org/dc/terms/>
	PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
	PREFIX edm: <http://www.europeana.eu/schemas/edm/>
	PREFIX foaf: <http://xmlns.com/foaf/0.1/>
	PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
	PREFIX gn: <http://www.geonames.org/ontology#>
	
	SELECT ?cho ?printName ?placeName ?printImage ?date ?lat ?long WHERE {
  		<https://hdl.handle.net/20.500.11840/termmaster6917> skos:narrower* ?place .
	    ?place skos:prefLabel ?placeName .
  		?place skos:exactMatch/wgs84:lat ?lat .
  		?place skos:exactMatch/wgs84:long ?long .
  		?place skos:exactMatch/gn:parentCountry ?land .

	   ?cho dc:title ?printName ;
	        dc:type ?type ;
	        dct:spatial ?place ;
	        edm:isShownBy ?printImage ;
  			dct:created ?date .
	}
```
