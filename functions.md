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
Feedback geven aan de gebruiker is belangrijk. Als de gebruiker een knop heeft ingedrukt, wordt hij blauw. 

Er is een window functie gemaakt dat wilt zeggen: Als de page geladen is doe dit. filterItem onclick zegt: Als gebruiker op de nav klikt dan: Als de nav een classlist heeft die contains btn, dan, verwijder de classlist active, in dit geval staat hij op de All button. De selected button van de user, voeg dan class active toe. 

```js
// Intersection observer https://www.youtube.com/watch?v=2IbRtjez6ag&t=316s&ab_channel=WebDevSimplified
function addEvents(element) {
	const cards = document.querySelectorAll(".card")
	const observer = new IntersectionObserver((entries) => {
		entries.forEach((entry) => {
			entry.target.classList.toggle("show", entry.isIntersecting)
		});
	}, {
		threshold: 0.5,
	});
	
	cards.forEach((card) => {
		observer.observe(card)
	});
};
```
Dit is in de functie addEvents gezet zodat de Intersection gaat werken. Want als dit niet in een functie staat zal hij niet werken omdat hij denkt dat er geen cards zijn omdat hij eigenlijk eerst moet wachten voor de data en dan pas gaan doen. 

Alle .cards zijn aangeroepen in de variable. Intersectionobserver is gezet in een variable. Daarin doe je een foreach voor alle entries. Als de entry is intersecting, doe een toggle van de classlist ‘show’. Met een treshold komt de card niet meteen in en uit beeld maar heeft het een nette transition. 

Op de cards doe je een foreach want je wilt dat hij het doet voor alle cards. Je roept de variable observer aan en die moet gaan observeren voor de cards. 

