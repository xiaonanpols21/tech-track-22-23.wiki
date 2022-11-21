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
Om data te fetchen wordt er gebruik gemaakt van Promise. Zo wachten we op de data om vervolgens ‘dingen’ mee te doen. 

Urls is een variable die in de variables.js zit met de 2 links van de data. V staat voor urls zodat je de urls variable kan pakken van de variable.js

De data komt in een array met .map. De response is een json file. Als hij dat heeft gedaan, dan moet het volgende gebeuren met de data:

**Make albums**

Maak variable albums met een lege array. Selecteer de albums. Mijn dataset is heel erg nested dus daarom moet je diep navigeren. Je maakt dan een arrow functie en zegt: dat waar je naar toe heb ‘navigated’. Zet dat in de albums array. 

**Sort**

De albums zijn ‘sorted’ van ‘present to debut’. Dus de nieuwste zie je op de page. Maar dat wil ik niet. Dus ik moet de data sorteren van oud naar nieuw. Dat doe je met de volgende code. Dezelfde code kan je ook gebruiken voor sorteren van a naar b of van b naar a. Maar omdat het is ‘sorted’ op jaar kan dat ook. 

changeData() is een functie die later wordt aangesproken zodat ik de data ook verder kan gebruiken. Zo wordt het een openbare functie en niet alleen in de .then()
