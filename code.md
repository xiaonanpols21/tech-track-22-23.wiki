# Code

## Main.js
```js
import "../styles/style.scss"; 

// Import JS files
import * as v from "./variables.js"; 
import * as func from "./functions.js"; 
import * as gsap from "./gsap.js"; 

import * as d3 from 'd3';
import { html, thresholdScott } from 'd3';
```
Hier wordt alles ingeladen. CSS wordt nu via JS ingeladen i.p.v de head in index.html. Ik maak gebruik van importeren en exporteren om mijn files netter te maken. Dan heb je niet van alles in 1 file. 

```js
Promise.all(v.urls.map(u=>fetch(u)))
.then(responses =>
    Promise.all(responses.map(res => res.json()))
).then(data => {

	// Make new array from only the Albums
	const albums = [];
	data[0].data.artist.discography.albums.items.forEach(item => {
		albums.push(item.releases.items[0]);
	});

	// Sort from debut to present, Freecodecamp
	function order(albums) {
		return albums.sort(function(a, b) {
			return a === b ? 0 : a < b ? 1 : -1;
		})
	}
	console.log(order(albums));

	console.log(data);
	changeData(data, albums);
});
```

