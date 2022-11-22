# Functions.js

```js
// Knoppen combo cards Robbert Tutorial
function filter(e) {
	const allArticle = document.querySelectorAll("article");
	
	allArticle.forEach(item => {
		item.classList.add("hidden");
		
		if(item.getAttribute("data-name") === e.target.value) {
			item.classList.remove("hidden");
		};
	});
};

v.buttons.forEach(button => {
	button.addEventListener("click", filter)
});
```
Om te kunnen filteren is deze functie gemaakt. Functie is geschreven met een parameter. In de filter is variable aangemaakt voor al de articles. Dan gaan de articles is een foreach. 

In de foreach add je classlist ‘hidden’.  In de if statement zeg je: als de attribute data-name gelijk is aan de value, verwijder dan de hidden classlist. 

Alle buttons gaan ook in een foreach waarbij de filter functie gaat werken voor alle buttons. 

Dus wat gebeurt er? Als je klikt op een knop, bijvoorbeeld 2015 dan verdwijnen alle kaarten behalve de kaarten die de value hebben met jaartal 2015. 

```js
function filterAll() {
	const allArticle = document.querySelectorAll("article");
	
	allArticle.forEach(item => {
		item.classList.remove("hidden");
	});
};

v.firstBtn.addEventListener("click", filterAll);
```
Als de filter functie is aangeroepen door een knop en je dan wilt dan All aanroept dan blijft de page leeg omdat die geen data-name heeft. Daarvoor is deze functie geschreven.

Alle articles worden aangeroepen in een variable. Dan gaat de articles in een foreach om de classlist hidden te removen. Dan zeg je buiten de functie dat deze functie het moet doen als je op de eerste knop drukt. In dit geval de knop ‘All’. 

```js
// Filter voor knoppen https://www.youtube.com/watch?v=OeMuUKedtPc&ab_channel=CodingNepal
const filterItem = document.querySelector("nav");
window.onload = () => {
	filterItem.onclick = (selectedItem) => {
		if (selectedItem.target.classList.contains("btn")) {
			filterItem.querySelector(".active").classList.remove("active");
			selectedItem.target.classList.add("active");
		};
	};
};
```
