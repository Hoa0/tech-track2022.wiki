## Maandag
Vandaag ben ik begonnen aan mijn afstudeerstage, waardoor alleen vrijdag aanwezig kan zijn op school. Wel zal ik tussendoor op github kijken wat er in de lessen worden besproken en hiervoor onderzoek naar doen. Ook natuurlijk verder werken aan mijn eindopdracht.

**Onderzoek GSAP** <br>
GSAP is een tool, een library van JavaScript waarmee elementen kan animeren, zoals op het web app, games of interactieve verhaallijnen. 
zorgt voor efficiënte manier om interactie animaties op verschillende apparaten snel werkend te krijgen, waarbij de gebruiker het gevoel krijgt dat alles smooth werkt. 
bevat veel functies, kan op verschillende browser gebruikt worden.


## Voortgang
De afgelopen tijd heb ik de locaties van events kunnen plotten op een map en de events  laten tonen in html. <br>
<img src="https://github.com/Hoa0/tech-track2022/blob/main/public/imgWiki/ticketmaster2.png" width="400">

```JavaScript
// loocaties plotten
async function createGraph(markesData) {
    //select svg area, add circles
    d3.select("#map")
        .select("svg")
        .selectAll("myCircles")
        // .data(await markersCity)
        .data(await markesData)
        .join("circle")
        .attr("cx", (d) => map.latLngToLayerPoint([d.latitude, d.longitude]).x)
        .attr("cy", (d) => map.latLngToLayerPoint([d.latitude, d.longitude]).y)
        .attr("r", 14)
        .style("fill", "red")
        .attr("stroke", "red")
        .attr("stroke-width", 3)
        .attr("fill-opacity", 0.4);
}

async function update() {
    d3.selectAll("circle")
        // longLat data ophalen van data.location
        .attr(
            "cx",
            (d) =>
                map.latLngToLayerPoint([d?.location.coords.latitude, d?.location.coords.longitude]).x
        )
        .attr(
            "cy",
            (d) =>
                map.latLngToLayerPoint([d?.location.coords.latitude, d?.location.coords.longitude]).y
        );
}
```

```JavaScript
// events details tonen
async function renderContent(url, selector) {
  const elementSelector = document.getElementById(selector);
  getData(url).then((eventContent) => {
    return eventContent?._embedded?.events.map((e) => {
      elementSelector.appendChild(
        createCard(
          e?.name,
          e?.dates.start.localDate,
          e?.classifications[0].genre.name,
          e?.images[0].url
        )
      );
    });
  });
}

function createCard(naam, datum, genr, foto) {
  const div = document.createElement('div');
  const name = document.createElement('h2');
  const date = document.createElement('p');
  const genre = document.createElement('p');
  const img = document.createElement('img');

  name.innerText = `${naam}`;
  date.innerText = `Date: ${datum}`;
  genre.innerText = `Genre: ${genr}`;
  img.src = `${foto}`;

  div.appendChild(img);
  div.appendChild(name);
  div.appendChild(date);
  div.appendChild(genre);

  return div;
}
```

## Reflectie
Wat had er beter gekund? <br>
Wat meer tijd besteden om beter een visualisatie te kunnen maken, echter is dit wel lastig door stage en nog een bijbaan ernaast.

Waar ben ik trots op? <br>
Voor events heb ik verschillende data kunnen ophalen zoals, naam, datum event, afbeelding en de genre muziek. Ook het ophalen van locaties waar de events worden gehouden en dit vervolgens latten plotten op een map. 


## Bronnen
- [GSAP](https://greensock.com/gsap/)
- [map leaflet](https://leafletjs.com)
