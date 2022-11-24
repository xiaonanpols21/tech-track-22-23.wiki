# D3-world.js

D3 wordt gebruikt voor de kaart.

```js
import * as d3 from 'd3';
import { html, thresholdScott } from 'd3';
```
D3 moet worden ingeladen. 

```js
function changeData(country) {
	// Bolletjes
	d3.select(".location")
	.selectAll("circle")
	.data(country)
	.join("circle")
	.attr("r", 5)
	.style('fill', '#862A43')

	.attr("cx", function (country) {
		return country.x;
	})
	.attr("cy", function (country) {
		return country.y;
	})
	// Bron: https://www.dashingd3js.com/d3-tutorial/using-the-svg-coordinate-space-with-d3-js
	;

	// Ranking
	d3.select(".ranking")
	.selectAll("circle")
	.data(country)
	.join("circle")
	.attr("r", 20)
	
	.style("fill", "#862A43")
	.attr("transform", "translate( -10, -30)")

	.attr("cx", function (country) {
		return country.x;
	})
	.attr("cy", function (country) {
		return country.y;
	})
	// Bron: https://www.dashingd3js.com/d3-tutorial/using-the-svg-coordinate-space-with-d3-js
	
	.on("mouseover", (e, data) => {
		const prettyNumber = d3.format(',')(data.numberOfListeners).replace(',', '.')

		d3.select(".tooltip")
		.html(`<strong>${data.city}:</strong> ${prettyNumber}`)

		.transition()
		.duration(200)
		.style("opacity", 1)
		.style("font-size", "20px")
	})

	.on("mousemove", (e) =>
			d3.select(".tooltip")
			.style("left", e.pageX + -0 + "px")
			.style("top", e.pageY + -120 + "px")
	)

	.on("mouseout", e => 
		d3.select(".tooltip")
		.style("opacity", 0)
	)
	// Bron: https://codepen.io/vijnv/pen/RwJKBeO?editors=1010
	;

	// Id
	d3.select(".ranking")
	.selectAll("text")
	.data(country)

	.join('text')
	.style("font-size", "23px")
	.style("fill", "white")
	.style("font-weight", "bold")
	.attr("transform", "translate( -16, -22)")

	.text(function(country) {
		return country.id;
	})
	.attr("x", function (country) {
		return country.x;
	})
	.attr("y", function (country) {
		return country.y;
	})
	;
};
```
Eerst moet de data worden ingeladen en dan moet de kaart worden geladen. Daarom zit het in een functie.

**Bolletjes**

De puntjes van de bolletjes worden gemaakt. G .location wordt geselecteerd. Dan selecteer je alle circles. Data wordt toegevoegd. Dan maakt hij alle circles met join. Een radius van de bolletjes wordt toegevoegd (Hoe groot de bolletjes moeten zijn). De background-color is een roodachtige kleur. Om te weten waar de bolletjes moeten worden geplaatst is er een functie gemaakt voor de x en y coördinaten. Voor de cx in de attr, pak dan de data en return de x data. Zo is het ook met cy. 

**Ranking**

De circle van de grote bolletjes moeten gemaakt worden. De manier ervan is hetzelfde als de bollectjes van de location. Alleen is er een extra attribute aan toegevoegd. De transform. Zo kan je simpel de x en y veranderen zodat het grote bolletje niet op de kleine bolletjes komen. 

**Mouseover**

Een hover effect wordt eraan toegevoegd. Er wordt een variable gemaakt zodat duizend getallen worden gescheiden met een . Original is het een , dus je moet het nog veranderen naar een . maar dat lukte niet waardoor het nu op een lelijke manier is geschreven. Het werkt, maar het is lelijk. 

Tooltip wordt geselecteerd. De tooltip is gemaakt in CSS. Om nog een styling eraan toe te voegen zijn de steden bold en de cijfers normal. De juiste steden en nummers worden weergegeven bij de juiste ranking

**Mousemove**

Met de mousemove selecteer je de tooltip en zeg je dat hij bij je cursor moet blijven. Maar met de .style kan je het nog aanpassen. Ik had in mijn code dat de tooltip verweg ging staan van mijn cursor i.p.v wat ik op de Codepen tutorial zag. 

**Mouseout**

Met mouseout verwijder je de tooltip weer als je van de ranking af hovert. 

**Id**

Om de ranking toe te voegen doe je hetzelfde als bij bolletje en ranking. Maar i.p.v circle doe je tekst. En dan kan je nog wat stijling toe voegen. 