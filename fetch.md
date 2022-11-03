# Fetch

Ik heb nu een dataset met de Spotify API waarbij de Albums van de artiest wordt weergegeven. En een overview van de artiest. Misschien zal er verder in het project data worden toegevoegd. Volgende stap met de data zou zijn om het op te schonen met de techniek die we hebben geleerd van week 1.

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
