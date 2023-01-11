## Online Movie Database API

NOTE: these calls are for "tt0944947" (Game of Thrones)

**Axios:**
```
const axios = require("axios");

const options = {
  method: 'GET',
  url: 'https://online-movie-database.p.rapidapi.com/title/find',
  params: {q: 'tt0944947'},
  headers: {
    'X-RapidAPI-Key': '254a2ed010msh9089e065fc76542p1ab1cfjsn91b42fac04d9',
    'X-RapidAPI-Host': 'online-movie-database.p.rapidapi.com'
  }
};

axios.request(options).then(function (response) {
	console.log(response.data);
}).catch(function (error) {
	console.error(error);
});
```
**Fetch:**
```
const options = {
	method: 'GET',
	headers: {
		'X-RapidAPI-Key': '254a2ed010msh9089e065fc76542p1ab1cfjsn91b42fac04d9',
		'X-RapidAPI-Host': 'online-movie-database.p.rapidapi.com'
	}
};

fetch('https://online-movie-database.p.rapidapi.com/title/find?q=tt0944947', options)
	.then(response => response.json())
	.then(response => console.log(response))
	.catch(err => console.error(err));

```

----
## Research

IMDB and Rotten Tomatoes are out

Two that work:
require getting title, then query again with returned ID

* [Online Movie Database](https://rapidapi.com/apidojo/api/online-movie-database/)
 - immedimage, lots of data, 500 a month free
 - Noah's going in for the $10 a month 10,000
* [MDBList](https://rapidapi.com/linaspurinis/api/mdblist)


https://apidojo.net/terms/


----
What we need:
 - Title 
 - Director
 - cast
 - year of release
 - genre 
 - summary / description 
 - language
 - country 
 - runtime 
 - rating (mpaa)
 - review rating
 - film poster 


Concerns:
 - copyright / IP / terms 
 - cost
 - number of calls 
 - size/scale/detail of data




