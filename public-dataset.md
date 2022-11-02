# Public dataset

Ik had op [Github]( https://github.com/public-apis/public-apis) gekeken naar openbare API’s. Er waren 3 onderwerpen die mij interessant leken. Daaruit heb ik gekeken naar verschillende API’s voor dat onderwerp (Niet alle API’s komen vanuit de Github Readme).

**Music**

- JioSaavn
- Last.fm
- Spotify Web API
- [Kpop]( https://rapidapi.com/thunderapi-thunderapi-default/api/k-pop)
- [Face match]( https://rapidapi.com/c9dong/api/face-match/)
- [Top 12 Music web API](https://www.programmableweb.com/news/12-top-music-apis-2021/brief/2021/07/09)
- [Rapid Music API’s] (https://rapidapi.com/search/music)

**Food and drinks**

-	Open Food facts

**Shopping**

nvt

Op Github van de openbare API’s heb ik de onderwerpen bekeken en de API’s gecheckt. De API’s die voor mij goed lijken is bij elk onderwerp neergezet. Op dit moment lukt het nog niet om de API te laten werken. De API van Kpop lukt wel maar dan krijg je alleen 1 member i.p.v meerdere members. 

Na het proberen van de API’s hierboven heb ik denk ik eindelijk een goede API gevonden. Ik ga de API gebruiken van [Spotify]( https://rapidapi.com/Glavier/api/spotify23/) die gemaakt is op Rapid API. 

Ik heb nu een dataset met de Spotify API waarbij de Albums van de arties wordt weergegeven. En een overview van de artiest.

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

![data-1](https://github.com/xiaonanpols21/tech-track-22-23/blob/api/images/wiki/data-1.png)

![data-2](https://github.com/xiaonanpols21/tech-track-22-23/blob/api/images/wiki/data-1.png)