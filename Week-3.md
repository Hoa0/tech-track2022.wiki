## Maandag
Vandaag tijdens de les heb ik introductie gehad over d3.js. het is een javascript library waarbij je interactieve datavisualisatie kan weergeven op een website. Het geeft je de mogelijkheid om elementen, context of van een dataset te kunnen manipuleren. 

## Dinsdag
Vandaag heb ik d3 oefeningen gemaakt in freeCodeCamp. <br>
Een barchart na gemaakt, a.d.v. voorbeelden op internet.
[codepen: barchart gemaakt](https://codepen.io/hoa0/pen/qBKqBez?editors=0010)

Geoefend met d3 elementen [codepen: d3](https://codepen.io/hoa0/pen/ZERBgOR)

## Woensdag
Gastcollege
Wiemer - bedrijf: Clarify, director interaction
* information design
* maakt animatie, website, apps, workshop
* alles staat in verhelderen
* design → consultancy → tech
* PBL - nature based solution (voorbeeld case): toekomst oplossingen voorbeelden maken, klimaat, natuurlijke oplossingen creëren, doelgroep → leken
* 1 informatieanalyse (klant wereld, mindmap, briefing)→ 2 structuurschema (tabellen koppelen, inhoudelijke visueel, angle, framing, focus (aansturen), invalshoek bedenken, wat wil je vertellen ) → 3 conceptschetsen (tekst creëren, 2 concepten, ) → 4 visueel ontwerp (typografie, visualiseren) → 5 developer (omgezet in front-end) = 5 fases

## Donderdag
Vandaag heb ik data van de api kunnen ophalen door middel van een fetch methode.
```JavaScript
function getData(key) {
    fetch(key)
        .then((res) => res.json())
        .then((data) => {
            console.log(data?._embedded?.events)//priceRanges
            // console.log(data._embedded.venues) //console.log object in zijn geheel
            //     return data._embedded.venues.map((venueLocation) => {
            //         console.log(data?._embedded?.venues);
            //         return {
            //             name: venueLocation?.name,
            //             location: venueLocation?.location,
            //             address: {
            //                 address: venueLocation?.address,
            //                 city: venueLocation?.city.name,
            //                 country: venueLocation?.country,
            //                 state: venueLocation?.state
            //             }
            //         };
            //     });
            // })
            // .then((data) => {
            //     console.log(data);
            //     return data;
        });
}

getData(endpoint);
```

## Vrijdag
Les gekregen over d3 events, de join() met daarin enter(), update() en exit(). Verder geoefend met d3, hoe ik iets visueel kan weergeven.
Voor de eindopdracht wil ik locaties van events willen laten tonen op een map, hiervoor heb ik eerst met een standaard dataset gebruikt. om te kijken hoe dit werk en of dit makkelijk te implementeren 

<p align="center">
<img src=" " width="200">
</p>
