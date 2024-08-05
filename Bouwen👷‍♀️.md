.


## Package json aangemaakt
### `2 september`

[Package json aangemaakt](https://github.com/Naddybs/the-met-redesign/commit/7264423f0046fb6ab7bdb1e02640ab16360ced64)

Voor mijn eigen repo heb ik geleerd hoe ik mijn eigen package.json kan aanmaken. Hier heb ik het commando npm init voor gebruikt in de terminal. Om dit succesvol te doen heb ik een paar stappen uitgevoerd:
- Terminal geopend
- Npm init commando gerund
- De gegeven vragen gevolgd zoals: naam, versie, beschrijving etc. Je kan de standaard waarden accepteren door enter te drukken
- Dependencies geinstalleerd: 
1. npm install express --save
2. npm install --save-dev nodemon

## Server opgezet
### 2 augustus

[Server opzet commit](https://github.com/Naddybs/the-met-redesign/commit/4d63b3144d500ea23e89b16b1e42ef6d43f87818)

Ik ben gestart met het opzetten van de server. Om dit te doen heb ik eerst het `Express framework geïmporteerd` en een nieuwe `Express app `aangemaakt. Vervolgens heb ik de `view engine` ingesteld op `EJS` een aangegeven dat de views in de /views map staan. Daarnaast heb ik de map voor de `statische bestanden` ingesteld op public. Met de `URL encoded parsing` zorg je ervoor dat formulierdata gelezen kan worden. 

Om vervolgens de `server te starten` heb ik eerst de `poort ingesteld `waarop de server zal luisteren. In dit geval poort 3000.

<details><summary>Code snippet</summary>

```Server.js
// Hiermee maak je een nieuwe express app
// Deze app is een object met een aantal methodes die je kunt gebruiken om een server te maken en routes te definiëren
// Met import express from 'express'; importeer je de express module uit de node_modules map
const app = express();
import express from 'express';

// Hiermee geef je aan dat je de ejs templating engine wilt gebruiken
// De ejs templating engine is een manier om dynamische HTML pagina's te maken
// De server zoekt de ejs bestanden in de views map en de public map voor statische bestanden
app.set('view engine', 'ejs');
app.set('views', './views')
app.use(express.static('public'));
app.use(express.urlencoded({ extended: true }));

// Hiermee start je de server op poort 3000
// De server luistert naar requests op poort 3000 en geeft respones terug aan de client
app.set('port', process.env.PORT || 3000);
app.listen(app.get('port'), () => {
  console.log(`Server is running at http://localhost:${app.get('port')}`);
```
</details>

***

# API url's definiëren, data fetchen, routes, index renderen..
### 5 augustus

## Data ophalen met fetch- inleiding

`Wat is fetch?`

De `fetch` functie in JS wordt gebruikt om `data op te halen` van een URL (API). 

Deze helper functie dient als opzet en uitleg van hoe een fetch te werk gaat, hier een korte uitleg:

<details><summary>code snippet</summary>

```server.js
// Helper functie om JSON data op te halen uit url, omzetten naar object en retourneren
const fetchJson = async (url) => {
  const response = await fetch(url);
  return response.json();
};
```
- fetch(url) haalt data op van de gegeven url. Vervolgens wordt de response omgezet in JSON en geretourneerd.

</details>


***


The Met Museum API biedt verschillende endpoints(urls) om data op te halen, zoals afdelingen, objecten en details van objecten. Ik gebruik in mijn code deze endpoints om de nodige informatue op te halen en weer te geven op mijn website.


Om data op te halen van the met API maak ik functies.


