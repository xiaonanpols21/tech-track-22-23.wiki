# Main.js

## Import files
```js
import '../styles/style.css'
import * as f from "./functions-data.js";
import * as m from "./map.js";
import * as c from "../public/data/city.js";
```
Importeer de Css. Dit wordt gedaan in de Js. Dan importeer de modules van de bestanden. Dit is zo gedaan zodat je code kan scheiden van elkaar in aparte files. Dan heb je niet alles in 1 file. Als je bijvoorbeeld functie addevent nodig hebt van functions-data.js dan moet je het aanroepen met: f.addevent

## Fetch data
```js
const urls = ["./data/overview-bts.json", "./data/overview-hs.json"];
Promise.all(urls.map(u => fetch(u)))
  .then(responses => Promise.all(responses.map((res) => res.json())))
  .then(data => {
	code...
  })
```
Data wordt gefetcht, voor meer info ga naar [Notion](https://www.notion.so/Dataweek-BTS-vs-Harry-Styles-a24f9728e871422e851b336ae7dcbff3#f426b7c8cb2e4e6d97eb2356d236751d)

Het volgende wordt gedaan in de .then(data => {code...})

## Make simple arrays
```js
// Names
const names = [];
data.forEach(item => {
	names.push(item.data.artist.profile.name);
});

// Visuals
// BTS
const visualsBts = [];
data[0].data.artist.visuals.gallery.items.forEach(item => {
	visualsBts.push(item.sources[0]);
});

// Harry Styles
const visualsHs = [];
data[1].data.artist.visuals.avatarImage.sources.forEach(item => {
	visualsHs.push(item);
});
```
Om de namen van de artiesten te krijgen maak je een lege array names en dan wordt de data in een foreach gedaan en dan zeg dat hij de volgende content moet je stoppen in de nieuwe array names. De volgende content is item en dan zo navigeren totdat je bij de name bent. Dit is gedaan voor de namen die boven aantal streams staat bij de person icons.

De foto’s in de header wordt uit de data gehaald. Voor allebei wordt dat in een array gedaan. Jammer is dat Harry niet zoveel foto’s heeft als BTS. 

## Top tracks
```js
// Top tracks
// BTS
const tracksBts = [];
data[0].data.artist.discography.topTracks.items.forEach(item => {
	tracksBts.push(item);
});

// Get only the first 4 tracks
// Bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice
const sliceTrackBts = tracksBts.slice(0, 4);

// Harry Styles
const tracksHs = [];
data[1].data.artist.discography.topTracks.items.forEach(item => {
	tracksHs.push(item);
});

// Get only the first 4 tracks
const sliceTrackHs = tracksHs.slice(0, 4);
```
De tracks van BTS en Harry worden in eigen arrays gezet. Dit is zo gedaan voor het maken van de insertAdjacentHTML bij functions-data.js maar het zou vast ook hebben gekund in 1 array (Leermoment).

.slice is er voor zodat hij de eerste 4 nummers pakt van de array. Dat wordt dan weer een nieuwe variable. 

## Monthly listeners
```js
// Monthly listeners
const listeners = [];
data.forEach(item => {
	listeners.push(item.data.artist.stats.monthlyListeners);
});

// How many icons do I need?
const lBts = listeners[0];
const lHs = listeners[1];

const divide = 200000;

// Bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/round
// Bron: https://linuxhint.com/divide-two-numbers-in-javascript/#:~:text=For%20the%20division%20of%20two,using%20the%20division%20(%2F)%20operator.
const amountBts = Math.round(parseInt(lBts)/parseInt(divide));
const amountHs = Math.round(parseInt(lHs)/parseInt(divide));

// Numbers in object
// Bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from
const iconsAmountBts = Array.from({length: amountBts}, (_, i) => i + 1);
const iconsAmountHs = Array.from({length: amountHs}, (_, i) => i + 1);
```
Aantal luisteraars van allebei worden in de listeners array gezet. Er worden aparte variables gemaakt voor eigen luisteraars. Er is een variable gemaakt divide om aantal luisteraars daarmee te delen. Er wordt een variable amount gemaakt voor beide om reken som mee te doen. Pak de lBts en doe dat delen door divide. Math.round is eromheen gezet zodat hij het afrondt naar een heel getal. Door deze rekensom weet ik hoeveel icons ik moet hebben.

Dan heb ik een nieuwe variable gemaakt voor iconsAmount. Het getal amountBts is gewoon een getal maar dat getal moet anders. Het moet in losse cijfers en dan in en array. Dat is wat de code Arry.from doet. Dan later kan ik een foreach maken. Laat zoveel icons zien door de aantal losse cijfers in de array. En ook dit weer zou hebben gekund in 1 array ipv 2 losse variables.

## Cities
```js
// Top 5 cities
// BTS
const cityBts = [];
data[0].data.artist.stats.topCities.items.forEach(item => {
	cityBts.push(item);
});

const newCityBts = cityBts.slice(1, 5);

// Add city.js to data
newCityBts.map(e => {
	// console.log(e.city);
	const cityLocation = c.btsCityData.filter(d => d.city === e.city);

	e.id = cityLocation[0].id;
	e.x = cityLocation[0].x;
	e.y = cityLocation[0].y;
	return e;
});

// Harry Styles
const cityHs = [];
data[1].data.artist.stats.topCities.items.forEach(item => {
	cityHs.push(item);
});

const newCityHs = cityHs.slice(1, 5);

// Add city.js to data
newCityHs.map(e => {
	// console.log(e.city);
	const cityLocation = c.hsCityData.filter(d => d.city === e.city);

	e.id = cityLocation[0].id;
	e.x = cityLocation[0].x;
	e.y = cityLocation[0].y;
	return e;
});
```
De city data wordt in een array gezet en dan met newCity wordt de eerste city weg gehaald omdat daar andere dingen mee gedaan moet worden. 

Dan wordt er gemapt op de newCity om de nieuwe data te koppelen aan deze data. In de CityData zijn x en y coördinaten toegevoegd voor de kaart. 

Dit is weer in aparte variables gezet. Maar dit keer denk ik dat dat goed is om zo de data te gebruiken met d3. Maar als een professional zou je dat misschien niet doen. 

## Data gebruiken
```js
// Use data in another function
f.dVisuals(visualsBts, visualsHs);
f.dTracks(sliceTrackBts, sliceTrackHs);
f.dListeners(iconsAmountBts, iconsAmountHs);
f.dListTooltip(names, listeners);
m.dCity(newCityBts, newCityHs);
```
Om de vorige variables met data te gebruiken wordt dat meegegeven als parameters in een functie. En omdat die functies in een aparte file staan schrijf je een f voor de namen van de functies. 

