# Gsap

```js
import gsap from "gsap";
```
Om te werken met Gsap moet je hem installeren in je terminal en de code hierboven bovenaan in het bestand neerzetten. 

```js
// Bron: https://www.sitepoint.com/get-url-parameters-with-javascript
const urlParams = new URLSearchParams(window.location.search);

if(urlParams.get('animation') == 'false') {
	hideZeroState();
}

function hideZeroState() {
	v.zeroBg.classList.add("hidden");
}

function beginAnimation() {
    // Gsap animation
}
beginAnimation();
```
Op de world.html heb ik een arrow. Als je daarop klikt kom je terug op index.html maar ik wil niet dat je nog een keer de intro ziet. Daar is deze code voor. Je maakt variable aan van een URLSearch params. Je roept dan window.location.search aan. Dit is zodat het werkt al je op de page komt. 

Je maakt een if statement waarin je zegt dat als de url ‘animation’ heeft die gelijk is aan false  dan moet je zerostate verbergen. 

De animaties met Gsap doe je in een functie om de animatie te laten beginnen. Die roep je eronder aan om hem meteen te laten beginnen. 

Dus nu heb je op index.html dat de animatie afspeelt. En als je op de arrow klikt van world.html om terug te gaan naar index.html dan zal die hele zero state verbergen. In world.html staat er:

```html
<a href="index.html?animation=false">
```

```js
const animation = gsap.timeline();
	animation
		.fromTo(".zero-state h4", 
		{
			y: 400
		}, {
			y: 0,
			duration: .5
		})
		.fromTo(".zero-state p", 
		{
			y: 400
		}, {
			y: 0,
			stagger: .2
		});
```
Gsap is makkelijk te gebruiken voor animatie. Je kan .fromTo() los gebruiken. Dat heb ik gebruikt in mijn code maar als je tegelijk verschillende animaties wil kan je de gsap.timeline() gebruiken. Dan kan je wat veranderen en doet hij het automatisch voor de andere.

Je selecteert welk element je wilt animeren. Gsap selecteert dan altijd gelijk alle elementen met die naam. Als je een div selecteert, selecteert hij dan ook alle divs die in je html hebt staan.  

Met fromTo kan je doen dat hij begint waar jij wilt en eindigt waar jij wilt. Als je alleen to gebruikt dan begint hij op de positie waar hij is en kan je hem alleen animeren naar 1 plek toe.

In de animatie zeg je dat hij begint op een y as van 400px onder zijn normale y as en gaat naar zijn normale y as terug en dit doet hij een halve seconde erover. 

Ik heb 3 p’s. Met deze animatie animeert hij alle 3 de p’s. De p’s gaat om ste beurt na 0.2 sec. 

```js
// Reversed bron: https://codepen.io/PointC/pen/WqKyye?editors=0010
v.gBtn.to("header button", {
	rotation: 180,
	duration: .3
});

v.gBtn.reversed(true);

function dgsap() {
	v.gBtn.reversed(!v.gBtn.reversed());
};
v.darkBtn.addEventListener("click", dgsap);
```
Hier maak ik een animatie voor de button. Als je erop klikt gaat hij een halfrondje draaien. Als je nog een keer klikt op het rondje moet hij terugdraaien. 

De button die moet draaien doe je reversed erachter met een boolean true erin. Dan in de functie dgsap roep je de button aan en daarachter doe je reversed en in die () zeg je niet button reversed. 

Hierin zeg je dat de animatie moet afspelen als je op de knop drukt en als je nog een keer op de knop drukt dan moet de animatie ook afspelen maar dan omgekeerd. 

