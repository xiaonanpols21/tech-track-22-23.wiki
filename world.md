# World.js

```js
const dataSet = [
	{
		"id": 1, 
		"city": "Jakarta", 
		"x": 672,
		"y": 290,
	},
	{
		"id": 2, 
		"city": "Mexico City", 
		"x": 186.7382,
		"y": 233.5412,
	},
	{
		"id": 3, 
		"city": "Tokyo", 
		"x": 745,
		"y": 178,
	},
	{
		"id": 4, 
		"city": "Santiago", 
		"x": 395,
		"y": 162.5977,
	},
	{
		"id": 5, 
		"city": "Delhi", 
		"x": 590,
		"y": 220,
	},
];
```
Er is een object aangemaakt met data. Voor elk land is er x en y coördinaten aan toegevoegd. Hij heeft een id om zo snel te laten zien dat Jakarta de meeste streams heeft. 

```js
// Fetch data, Stackoverflow https://stackoverflow.com/questions/31710768/how-can-i-fetch-an-array-of-urls-with-promise-all
Promise.all(v.urls.map(u=>fetch(u))).then(responses =>
    Promise.all(responses.map(res => res.json()))
).then(data => {

	// Get only countries of the full dataset
	const country = data[1].data.artist.stats.topCities.items.map(item => {
		return item;
	});

	//Add dataSet to country dataset
	country.map(e => {

		console.log(e.city)
		const cityLocation = dataSet.filter(d => d.city === e.city);

		e.x = cityLocation[0].x;
		e.y = cityLocation[0].y;
		e.id = cityLocation[0].id;
		return e;
	})
	
	console.log(country);
	d.changeData(country);
});
```
Datat wordt gefetcht. Hierbij worden alleen de topCities gepakt uit de data. 

Om de dataSet toe te voegen aan de original dataset is het volgende gedaan: country wordt gemapt. Variable cityLocation wordt aangemaakt waar de dataSet wordt gefiltert om de city van allebei de datasets om met elkaar te koppelen. Daarna voeg je de nieuwe data toe en return je de nieuwe dataset. 

