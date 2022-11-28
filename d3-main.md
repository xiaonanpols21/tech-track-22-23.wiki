## D3-main.js

D3 wordt gebruikt voor de barchart.

```js
function countData(countAlbum) {
  const chartWidth = 700;
  const chartHeight = 500;

  const xScale = d3
    .scaleLinear()
    .domain([0, d3.max(countAlbum, (d) => d.count)])
    .range([0, chartWidth]);

  const yScale = d3
    .scaleBand()
    .domain(d3.map(countAlbum, (d) => d.year))
    .range([0, chartHeight])
    .paddingInner(0.05);

  // Bar color func
  function colorPicker(d) {
    if (d.count <= 2) {
      return "#FB879E";
    } else if (d.count > 2) {
      return "#8CC5FC";
    }
  }
  // Bron: https://codepen.io/bluelegion/pen/EyJyvx?editors=0010

  function update(countAlbum, buttonPressed, whichBtn) {
    let newData;
    if (buttonPressed) {
      if (whichBtn == 1) {
        newData = countAlbum.filter((d) => {
          return d.count <= 2;
        });
      } else {
        newData = countAlbum.filter((d) => {
          return d.count > 2;
        });
      }
    } else {
      newData = countAlbum;
    }

    d3.select(".bars")
      .selectAll("rect")
      .data(newData)
      .join("rect")
      .attr("height", 30)
      .attr("rx", "15")
      .style("fill", (d, i) => {
        return colorPicker(d);
      })

      .attr("width", (d) => xScale(d.count))
      .attr("y", (d) => yScale(d.year))

      // Hove effect tooltip
      .on("mouseover touchstart", (e, d) =>
        d3
          .select(".tooltipI")
          .html(`<strong>${d.year}:</strong> ${d.count} album(s)`)
          .transition()
          .duration(200)
          .style("opacity", 1)
      )

      .on("mousemove", (e) =>
        d3
          .select(".tooltipI")
          .style("left", e.pageX - 250 + "px")
          .style("top", e.pageY - 20 + "px")
      )


      .on("mouseout", (e) => 
        d3
          .select(".tooltipI")
          .style("opacity", 0)
      );

    d3.select(".labels")
      .selectAll("text")
      .data(countAlbum)
      .join("text")
      .attr("y", (d) => yScale(d.year) + 15)
      .text((d) => d.year);
  }

  update(countAlbum);

  d3.selectAll(".filter-btn")
  .on("click", (e) => {
    update(countAlbum, true, e.target.value);
  });
  // Bron: https://codepen.io/pen
}
```
**Scale**

Er worden eerst vaste maten gegeven voor de chart en daarna wordt er een xScale en yScale gemakt. Dit zorgt ervoor dat de bars altijd mooi in beeld blijven. Als je harde code gebruikt bijvoorbeeld * 10 aantal waarde, en je hebt een waarde met veel value zal die barchart uit beeld gaan. Maar door Scale zorg je ervoor dat d3 de width van de bars gaan omrekenen zodat ze altijd mooi in beeld blijven.

**Colorpicker**

Om kleur toe te voegen aan de barchart heb ik het volgende gedaan: Als het aantal (in dit geval count) 2 of minder is, worden de bars roze en anders blauw. Dit ook in een simpele if else gekund zie ik nu.  

**Function update**

Deze functie zal werken voor het filteren. Je maakt een variable voor de countAlbum data die nu newData heet. newData is een let omdat er een error komt als er const voorstaat. 

In de if else function zeg je: Als de button geklikt is doe dit en anders, show the full data. En in de if zit er een if else in voor welke knop. In de if zeg je: als de value van de button 1 is doe dit: filter op de countAlbum en geef mij alleen de bars terug waarbij het aantal 2 of minder is. Dus voor de andere button met value 2 krijg je de else terug. Als je meerdere buttons had had je moeten werken met else if. 

**D3**

Hier is weer hetzelfde bij de data van de kaart. Je select de .bars en maakt daain rectangles. De data die hij moet pakken is nu newData. De bars hebben standaard height van 30px. Rx is de border-radius van de bars. Om kleur te geven aan de bars voeg je de functie toe die ik hierboven heb gemaakt. 

Width wordt aangemaakt door de x en y Scale. 

**Mouseover**

Als er wordt gehovert dan moet er een tooltip verschijnen. De div wordt geselecteerd en in de div moet bijvoorbeeld: 2013: 3 albums komen als er over die bar wordt gehovert. Met ${} pak je de juiste data uit de dataset. Dan moet er een transition komen die 200 ms moet duren. Opacity is dan 1. Want je hovert en dan wil je dat hij tevoorschijn komt.  

**Mousemove**

Als je er eenmaal over hovert wil je dat de tooltip bij de muis blijft.

**Mouseout**

Als je buiten de barchart hovert dan wil je dat de tooltip weggaat. Dan is de opacity weer 0. 

**Update**

Update(countAlbum) is ervoor dat de barchart wordt gezien.

**Buttons**

Je selecteerd alle buttons en dan doe je in de .on dat hij het volgende moet doen: doe de update, met filtere is het true or false en in dit geval luister naar true want ja de button is geklikt. En dan doe je een target op de buttons met de values daarvan. 