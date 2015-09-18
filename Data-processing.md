###Additional data processing:
> Locations need to be geocoded. I have a script already in Python which we could setup as API.  


###Data storage
>  data is stored in a _mongodb_ database with:    
>  -a _collection_ for artists, and each document looks something like.


 ```
	[
		{“art_id : 2”},
		{“name” : “Abbas Kiarostami”},
		{“locations” : [2, 3, 6, 7, 10] },
		{“organizations” : [4, 3, 5, 10, 12]}
	]
 ```
>  -a collection for locations and each record needs to have an attribute ` coordinates`, something like..

```
	[
		{“loc_id” : 5},
		{“name” : “Boston”},
		{“coordinates”: [71.2332 , -42.4434]}
	]
```

> -then another collection for organizations and here each record again has a `coordinate` attribute, which again is going to be geocoded.

```
[
	{“org_id : 2”},
	{“name” : Museum of Fine Arts ”},
	{“coordinates”: [71.2332 , -42.4434]}
]
 ```
 
###API/Service 
 
 
>- it is relatively easy to set up a geocoding API in Python using Google geocoding service, and Google AppEngine. Both have SDK in Python, and I have some experience working with both. 
- Text Razor API calls could be made into a Google AppEngine service running on the fly, sending locations to the geocoding service and populating the database. 
