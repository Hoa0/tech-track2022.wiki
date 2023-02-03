## Maandag
Vandaag heb ik de boilerplate setup van de les overgezet in mijn project. Hiermee kan ik data weergeven en dit was ook gelukt. Verder heb ik onderzoek gedaan naar vite.

Onderzoek Vite
* 💡 Instant Server Start
* ⚡️ Lightning Fast HMR 
* 🛠️ Rich Features 
* 📦 Optimized Build 
* 🔩 Universal Plugin Interface 
* 🔑 Fully Typed APIs <br>
Vite (ook wel vit) is een nieuwe soort frontend tool waarmee de gebruikerservaring voor frontend development verbetert worden. Zoals goede ondersteuning voor TypeScript, JXS, CSS en meer, snelle werking van hot module replacement (HRM)(voegt modules toe of verwijdert modules terwijl een applicatie draait, zonder te herladen), live server hosten, vele opties voor vooraf configeren, plugins tussen dev en build en typoscript ondersteuning bij API etc.

## Dinsdag
Voor de eindopdracht moet ik gebruik maken van een api die ik vervolgens visual moet weergeven met d3. Hiervoor heb ik onderzoek gedaan naar api’s.

### Onderzoek API's

#### Ayrshare API
Met de Ayrshare API kan je verschillende social media platformen data’s ophalen en versturen. Het is mogelijk om berichten, afbeeldingen of video’s tegelijkertijd te plaatsen op meerdere platformen. Dit kan gelijk geplaatst worden of gepland voor een toekomstige datum. <br>

Deze Api is goed gedocumenteerd, laat duidelijk zien hoe je data kan opvragen en hoe je berichten kan versturen. Hiermee zou ik een tijdlijn kunnen creëren van wanneer een post zou kunnen plaatsen. Alleen hiermee kan je geen goede visualisatie laten zien en api code ophalen zag er best ingewikkeld uit. Nadat ik feedback hebt gekregen van Laura, is dit geen verstandige api om ermee te werken omdat het lastig te gebruiken is en geen visualisatie kan weergeven.

#### Ticketmaster API
Met de ticketmaster api kan je verschillende gegevens ophalen zoals, zoeken op events, events details etc. De API is goed gedocumenteerd, ze hebben voor elk onderdeel een aparte api beschikbaar gesteld. <br>

Dit zou een interessante datavisualisatie kunnen opleveren, omdat er veel data beschikbaar zijn, zoals locatie van events, prijzen, verschillende genre en details van events. Hier zou je bijvoorbeeld een bubble map kunnen weergeven waar events plaats vinden. Het nadeel van deze api is, dat het een hele uitgebreide datasets heeft. Dit zou nog wel eens lastig kunnen worden met bepaalde data ophalen en dit vervolgens linken met de gewenste data.

#### Fitbit API
Met deze api kan je activiteiten traceren van bijvoorbeeld stappen, hartslag, slaapritme en bewegingen. Hiermee kunnen gebruikers hun voortgang in de gaten houden voor hun gezondheid. <br>

Ik heb zelf een fitbit horloge en het zou leuk zijn als ik mijn eigen gezondheidsdoelen visueel kan weergeven. Helaas heeft het een ingewikkelde api documentatie en ook hier heb ik feedback op gekregen dat het geen verstandige api is om te gebruiken voor dit project.

#### Gekozen API
Op basis van mijn onderzoek en feedback, heb ik gekozen voor de ticketmaster api. Omdat je hier veel mogelijkheden hebt om een visualisatie te maken, vergeleken met Ayrshare API. Ook heeft ticketmaster een goede gedocumenteerde documentatie over hun API key, hoe hun dataset is opgebouwd en ook hoe je kan zoeken naar een bepaalde dataset. Terwijl bij de andere twee api dit niet het geval is. <br>

### Concept ideeën <br>
Concept 1
* Zoeken op artiest namen waarbij aankomende events van dat artiest getoont worden en de locatie van de events op een kaart.

Concept 2
* een bubble chart waarbij de grootte bepaalt wordt door de hoeveelheid tickets ze hebben verkocht. Wanneer je op een bubble klikt, zal je meer details over dat events te zien krijgen.

Concept 3
* Bar chart, een prijsvergelijking van event weergeven. Hierop kunnen filteren van hoog naar laag.

## Woensdag
Gastcollege 2 - 11 - 2022

data engineer - Cas (dept)
* dept history, begon klein en is nu wereldwijd, heeft voor veel merken gewerkt zoals apple, ritualen, kfc etc
* werkt met persona en journey verloopt (audience en journeys), machine learning maken met journey,
* context en creativity, bezig zijn met technologie en automatisering. cas meer de tech kant

hoe ziet dept data eruit

* tech: tooling, connection
* team
* topics

Customer data, business intelligence,machine learning, data activities

halen data op uit verschillende bronnen, crm, media, site , app, offline, werkt in project team en maakt het van begin tot eind. verschillende teams samenwerking, stackeholder, usecase

roaddmap

* sales team gaat ermee werken
* data discovery: staat van de data, kijken wat je ermee gaat doen
* projects setup en roadmap
* daarna project start

data tools

* python en sql
* bash, terraform (cloud server, automatisering), js data activatie op de website

ELT : datatransformeren , data ophalen zoals uit de api, excel databron

* integratie pooling →fivetran, zorgt voor Facebook api gegevens add bv
* adverity
* custom code →beam in java
* {..} cloud function, airflow in python

data warehouse/ data lake

* data transformeren in kleine stapje
* stapje terug → data ruw format
* snowflake (tool)
* google big query, azure synapse, was redshift

activation/application

* ml
* power bi
* andere, sfmc, anaystic, api’s
* dbt is een tool, oude taal, python

machine learning in 3 stappen

* supervised
* unsupervised (patronene herkennen)
* reinforcement

Business intelligence

* marketing kpi’s (dashboard, vaak hiermee aan de slag)
* operational api (verkopen, wachttijden )
* measure kpi among others

Randstad project vb

* werkt bij online intel, werkt met 6 usecase (bi of ml), 9 dept en 5 marketing randstad analisten werken samen.
* projecten gebaseerd op usecase en budget is hieraan verbonden
* airflow, tableau, data build tool, vertex al workbencges, jira
* usecase: conversion intent in a nutshell

google analystic en algoritme
* web gedrag, hoe vaak druk je op een knop
* gebruiker algoritme (low, middle, high)
* data pushen gmp fb adds
* op vacature adds uit zetten wanneer het niet populair is, low etc toepassen


## Reflectie
Wat had er beter gekund? <br>

Waar ben ik trots op? <br>
Datasets gevonden die ik interessant vind.

## Bronnen <br>
* [Vite](https://www.npmjs.com/package/vite)
* [datasets onderzoek](https://github.com/public-apis/public-apis#data-validation)
* [ayrshare API](https://www.ayrshare.com/)
* [Fitbit API](https://dev.fitbit.com/build/reference/settings-api/)
* [Ticketmaster API](https://developer.ticketmaster.com/products-and-docs/apis/getting-started/)
 




