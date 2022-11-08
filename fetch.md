# Fetch

Ik heb nu een dataset met de Spotify API waarbij de Albums van de artiest wordt weergegeven. En een overview van de artiest. Misschien zal er verder in het project data worden toegevoegd. 

## Oude manier

```js
const options = {
	method: 'GET',
	headers: {
		'X-RapidAPI-Key': 'c20e05d39emsh51bf7509082730ep146d0cjsn622276aaec1a',
		'X-RapidAPI-Host': 'spotify23.p.rapidapi.com'
	}
};

// Album
fetch('https://spotify23.p.rapidapi.com/artist_albums/?id=3Nrfpe0tUJi4K4DXYWgMUX&offset=0&limit=100', options)
	.then(response => response.json())
	.then(response => console.log(response))
	.catch(err => console.error(err));

// Overview
fetch('https://spotify23.p.rapidapi.com/artist_overview/?id=3Nrfpe0tUJi4K4DXYWgMUX', options)
	.then(response => response.json())
	.then(response => console.log(response))
	.catch(err => console.error(err));
```

![data-1](https://github.com/xiaonanpols21/tech-track-22-23/blob/main/images/wiki/data-1.jpg)

**Interessante variables**

Albums:

- Albums name
- Albums year
- Albums tracks

Artiest:

- Profile name
- Profile playlist
- Stats followers
- Stats monthly listeners
- Stats top citisens
- Visuals Gallery

## Nieuwe manier

De license voor Spotify Rapid API is verlopen. Ik heb de data van Overview en Albums daarvoor gekopieerd en geplaatst in een eigen Json file. Daarvan fetch ik nu. Robbert heeft mij geleerd hoe ik allebei de bestanden in 1 x ophaal. 

```js
const urls = ['./data/bts-albums.json', './data/bts-overview.json'];

// Stackoverflow https://stackoverflow.com/questions/31710768/how-can-i-fetch-an-array-of-urls-with-promise-all
Promise.all(urls.map(u=>fetch(u))).then(responses =>
    Promise.all(responses.map(res => res.json()))
).then(data => {
	console.log(data);
})
```