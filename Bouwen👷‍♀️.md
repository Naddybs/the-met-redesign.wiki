.


## Package json aangemaakt
### `2 augustus`

[Package json aangemaakt](https://github.com/Naddybs/the-met-redesign/commit/7264423f0046fb6ab7bdb1e02640ab16360ced64)

Voor mijn eigen repo heb ik geleerd hoe ik mijn eigen package.json kan aanmaken. Hier heb ik het commando npm init voor gebruikt in de terminal. Om dit succesvol te doen heb ik een paar stappen uitgevoerd:
- Terminal geopend
- Npm init commando gerund
- De gegeven vragen gevolgd zoals: naam, versie, beschrijving etc. Je kan de standaard waarden accepteren door enter te drukken
- Dependencies geinstalleerd: 
1. npm install express --save
2. npm install --save-dev nodemon

## Server opgezet
### `2 augustus`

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

`### 5 augustus`

[Data fetch commit](https://github.com/Naddybs/the-met-redesign/commit/325b2c71af2121afc8993a46b165c46fd0bb2f49)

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
`fetch(url) haalt data op van de gegeven url. Vervolgens wordt de response omgezet in JSON en geretourneerd.`

- `async` maakt de functie asynchroon, waardoor je await kunt gebruiken binnen de functie
- `fetch(url)` haalt de data op van de gegeven url
- `await` wacht tot de fetch is voltooid voordat het verder gaat.
- `response.json()` zet de response om in JSON format
- `return` retourneert de JSON data


</details>


***
### Inleiding toepassing fetch in code

[The Met Museum API](https://metmuseum.github.io/) biedt verschillende `endpoints`(urls) om data op te halen, zoals afdelingen, objecten en details van objecten. Ik gebruik in mijn code deze endpoints om de nodige informatie op te halen en weer te geven op mijn website.

- de `fetch functie haalt de data op` van de gegeven url en `retourneert `deze data in `JSON format`. 
- Ik gebruik deze functie om data van de Met Museum API op te halen.
- Door url's dynamisch aan te passen met `parameters` kan ik specifieke informatie opvragen en weergeven op de website.

***

### Wat zijn parameters en hoe gebruik ik deze

`Parameters zijn waarden die je kunt toevoegen aan een url om specifieke informatie op te vragen of verzenden.` Ze kunnen worden gebruikt om een API te vertellen welke specifieke gegevens je nodig hebt. `Parameters` worden vaak toegevoegd aan een url na een vraagteken `(?)`.

> voorbeeld van hoe ik parameters heb gebruikt:

1. Ik heb eerst de basis url om objecten op te halen:

https://collectionapi.metmuseum.org/public/collection/v1/objects

2. Vervolgens heb ik `parameters ` toegevoegd om specifiekere informatie op te vragen, in dit geval objecten binnen een bepaalde afdeling.

- `DepartmentIds` is de parameter die door de Met Museum API wordt gebruikt om objecten van specifieke afdelingen op te halen.

<img width="661" alt="Schermafbeelding 2024-08-06 om 02 00 32" src="https://github.com/user-attachments/assets/c8c5b6ca-e956-4b8c-bd22-6accc1f5ebd9">

Nu ik dit weet ga ik dynamisch de parameter toevoegen in de code.
- `template literals` in JS maken het mogelijk om variabelen eenvoudig in een` string `te plaatsen ${}.

```server.js
const fetchDepartmentObjects = async (departmentId) => {
  const objectsUrl = `https://collectionapi.metmuseum.org/public/collection/v1/objects?departmentIds=${departmentId}`;
  const data = await fetchJson(objectsUrl);
  return data.objectIDs.slice(0, 10); // Haal de eerste 10 objecten op
};
```
1. Definieren van de functie

`fetchDepartmentObjects` is een `asynchrone functie `die **de parameter ** `departmentId` ontvangt. Deze `parameter `vertegenwoordigt de ID van de afdeling waarvoor ik de objecten wil ophalen

2. definieren van de url met template literals

Binnen de `template literal` voeg ik de `waarde `van `departmentId` dynamisch toe aan de url met `${departmentId}`.

- Door de` departmentID` dynamisch aan de url toe te voegen, kunnen objecten van een specifieke afdeling worden opgehaald en weergegeven.

`Breakdown samenvatting `

De parameter `departmentIds` in de url wordt gebruikt om objecten van een specifieke afdeling op te halen. De waarde van `departmentId`, die gelijk is aan de id van de afdeling, wordt dynamisch aan deze parameter toegevoegd. Dit zorgt er dus voor dat de API de objecten retourneert die tot die specifieke afdeling behoren.

**voorbeeld:** als `departmentId` gelijk is aan 5 wordt de url >

<img width="731" alt="Schermafbeelding 2024-08-06 om 02 49 25" src="https://github.com/user-attachments/assets/ae0790e4-b800-4663-823f-eeefe96d09f6">

wat de objecten van afdeling 5 ophaalt!!






***

### 1. Afdelingen ophalen

Dit is de url van de Met API die ik heb gebruikt om alle afdelingen (departments) op te halen. De url geeft een lijst met afdelingen in het museum.

```server.js
const departmentsUrl = 'https://collectionapi.metmuseum.org/public/collection/v1/departments';
```

vervolgens heb ik een functie aangemaakt om de afdelingen op te halen:

```server.js
const fetchDepartments = async () => {
  const data = await fetchJson(departmentsUrl);
  return data.departments;
};
```
Hier wordt de data opgehaald van de departmentsUrl. De response wordt omgezet in JSON en de lijst van afdelingen wordt geretourneerd.

- `fetchDepartments` is een asynchrone functie die de lijst van afdelingen ophaalt.
- `fetchJson(departmentsUrl)` haalt data op van de departmentsUrl
- `return data.departments `retourneert de lijst van afdelingen.

### 2. objecten binnen een afdeling ophalen (parameters)

URL: https://collectionapi.metmuseum.org/public/collection/v1/objects?departmentIds=[departmentId]

Deze url geeft een lijst van objecten binnen een bepaalde afdeling. Ik voeg hier de departmentID toe als parameter in de url.

### Wat zijn parameters en hoe gebruik ik deze

`Parameters zijn waarden die je kunt toevoegen aan een url om specifieke informatie op te vragen of verzenden.` Ze kunnen worden gebruikt om een API te vertellen welke specifieke gegevens je nodig hebt. `Parameters` worden vaak toegevoegd aan een url na een vraagteken `(?)`.

> voorbeeld van hoe ik parameters heb gebruikt:

1. Ik heb eerst de basis url om objecten op te halen:

https://collectionapi.metmuseum.org/public/collection/v1/objects

2. Vervolgens heb ik `parameters ` toegevoegd om specifiekere informatie op te vragen, in dit geval objecten binnen een bepaalde afdeling.

- `DepartmentIds` is de parameter die door de Met Museum API wordt gebruikt om objecten van specifieke afdelingen op te halen.

<img width="661" alt="Schermafbeelding 2024-08-06 om 02 00 32" src="https://github.com/user-attachments/assets/c8c5b6ca-e956-4b8c-bd22-6accc1f5ebd9">

Nu ik dit weet ga ik dynamisch de parameter toevoegen in de code.
- `template literals` in JS maken het mogelijk om variabelen eenvoudig in een` string `te plaatsen ${}.

```server.js
const fetchDepartmentObjects = async (departmentId) => {
  const objectsUrl = `https://collectionapi.metmuseum.org/public/collection/v1/objects?departmentIds=${departmentId}`;
  const data = await fetchJson(objectsUrl);
  return data.objectIDs.slice(0, 10); // Haal de eerste 10 objecten op
};
```
1. Definieren van de functie

`fetchDepartmentObjects` is een `asynchrone functie `die **de parameter ** `departmentId` ontvangt. Deze `parameter `vertegenwoordigt de ID van de afdeling waarvoor ik de objecten wil ophalen

2. definieren van de url met template literals

Binnen de `template literal` voeg ik de `waarde `van `departmentId` dynamisch toe aan de url met `${departmentId}`.

- Door de` departmentID` dynamisch aan de url toe te voegen, kunnen objecten van een specifieke afdeling worden opgehaald en weergegeven.

`Breakdown samenvatting `

De parameter `departmentIds` in de url wordt gebruikt om objecten van een specifieke afdeling op te halen. De waarde van `departmentId`, die gelijk is aan de id van de afdeling, wordt dynamisch aan deze parameter toegevoegd. Dit zorgt er dus voor dat de API de objecten retourneert die tot die specifieke afdeling behoren.

**voorbeeld:** als `departmentId` gelijk is aan 5 wordt de url >

<img width="731" alt="Schermafbeelding 2024-08-06 om 02 49 25" src="https://github.com/user-attachments/assets/ae0790e4-b800-4663-823f-eeefe96d09f6">

wat de objecten van afdeling 5 ophaalt!!

De data wordt opgehaald van de url de repsonse omgezet in json en de eerste 10 object ID's uit de lijst worden geretourneerd.

<details><summary>Volledige code breakdown</summary>

- `fetchDepartmentObjects `is een asynchrone functie die de objecten binnen een afdeling ophaalt.
- `departmentId `is een parameter die de ID van de afdeling vertegenwoordigt
- `objectsUrl` maakt de URL aan voor het ophalen van objecten binnen een specifieke afdeling door de departmentId parameter toe te voegen.
-` data.objectIDs.slice(0, 10)` retourneert de eerste 10 object ID's uit de opgehaalde data.

</details>


***


3. Object details ophalen

 URL: https://collectionapi.metmuseum.org/public/collection/v1/objects/[objectID]

Deze url geeft de details van een specifiek kunstwerk. Ik voeg de objectID toe als een parameter in de url.

- `fetchObjectDetails` is een asynchrone functie die de details van een individueel kunstwerk ophaalt.
- `objectId` is een parameter die de ID van het kunstwerk vertegenwoordigt.
- `objectUrl `maakt de URL aan voor het ophalen van de details van een specifiek kunstwerk door de objectId parameter toe te voegen.
- `data `retourneert de opgehaalde data.

