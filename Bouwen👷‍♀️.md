## principes & conventies

### Gebruiken van API's & endpoints
<details><summary>Hoe heb ik dit gedaan?</summary>
Ik heb gebruik gemaakt van externe API's (The Met Museum API, Web3Forms API) om dynamische data op te halen en deze te implementeren in de website.
 
- [Voorbeeld data ophalen MET API](https://github.com/Naddybs/the-met-redesign/wiki/Bouwen%F0%9F%91%B7%E2%80%8D%E2%99%80%EF%B8%8F#1-afdelingen-ophalen)

- [voorbeeld route definieren](https://github.com/Naddybs/the-met-redesign/wiki/Bouwen%F0%9F%91%B7%E2%80%8D%E2%99%80%EF%B8%8F#hoofdpagina-route)

</details>

### Progressive enhancement
<details><summary>Hoe heb ik dit gedaan?</summary>
Ik heb laag voor laag verbeteringen toegevoegd. De kernfunctionaliteiten werken zonder JS of css.

- [Voorbeeld core functionality](https://github.com/Naddybs/the-met-redesign/wiki/Bouwen%F0%9F%91%B7%E2%80%8D%E2%99%80%EF%B8%8F#laag-1--core-functionaity)
- [Voorbeeld JS enhancement](https://github.com/Naddybs/the-met-redesign/wiki/Bouwen%F0%9F%91%B7%E2%80%8D%E2%99%80%EF%B8%8F#javascript-enhancing)


</details>

### Responsive design - mobile first
<details><summary>Hoe heb ik dit gedaan?</summary>
De basisstijlen zijn gericht op mobiele apparaten. Ik heb media queries toegepast om de layout aan te passen voor ipads en desktops.

> Voorbeeld code
<img width="200" alt="Schermafbeelding 2024-08-26 om 03 37 10" src="https://github.com/user-attachments/assets/4ea87d1b-d5e4-4d73-8fbf-9940e162ee45">

</details>

### Clientside scripting
<details><summary>Hoe heb ik dit gedaan?</summary>

Het e-mailformulier is enhanced met JS om directe feedback te geven bij het invulen van de velden en om een loading state weer te geven tijdens het verzenden van gegevens.

- [Voorbeeld JS enhancement](https://github.com/Naddybs/the-met-redesign/wiki/Bouwen%F0%9F%91%B7%E2%80%8D%E2%99%80%EF%B8%8F#javascript-enhancing)
- [Voorbeeld DOM manipulation filtersysteem](https://github.com/Naddybs/the-met-redesign/wiki/Bouwen%F0%9F%91%B7%E2%80%8D%E2%99%80%EF%B8%8F#javascript)

</details>

### Semantische HTML & accessibility

<details><summary>Hoe heb ik dit gedaan?</summary>
Ik gebruik tags met semantische waarde om de structuur van de pagina te verduidelijken.

> Voorbeeld
[Accessibility](https://github.com/Naddybs/the-met-redesign/wiki/Bouwen%F0%9F%91%B7%E2%80%8D%E2%99%80%EF%B8%8F#javascript)

</details>


***
## Conventies
### Consistente structuur & naamgeving
### Het gebruiken van comments
### CSS nesting

***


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

### `5 augustus`

[Data fetch commit](https://github.com/Naddybs/the-met-redesign/commit/325b2c71af2121afc8993a46b165c46fd0bb2f49)

## Data ophalen met fetch- inleiding

### `Wat is fetch?`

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


## `1. Afdelingen ophalen`

Dit is de url van de Met API die ik heb gebruikt om alle afdelingen (departments) op te halen. De url geeft een lijst met afdelingen in het museum.

```server.js
const departmentsUrl = 'https://collectionapi.metmuseum.org/public/collection/v1/departments';
```

Vervolgens heb ik een functie aangemaakt om de afdelingen op te halen:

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

## `2. objecten binnen een afdeling ophalen (parameters)`

Url: https://collectionapi.metmuseum.org/public/collection/v1/objects?departmentIds=[departmentId]

`Deze url geeft een lijst van objecten binnen een bepaalde afdeling. Ik voeg hier de departmentID toe als parameter in de url.`

### Wat zijn parameters en hoe gebruik ik deze

`Parameters zijn waarden die je kunt toevoegen aan een url om specifieke informatie op te vragen of verzenden.` Ze kunnen worden gebruikt om een API te vertellen welke specifieke gegevens je nodig hebt. `Parameters` worden vaak toegevoegd aan een url na een vraagteken `(?)`.

> voorbeeld van hoe ik parameters heb gebruikt:

1. Ik heb eerst de basis url om objecten op te halen:

- https://collectionapi.metmuseum.org/public/collection/v1/objects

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
### 1. Definieren van de functie

`fetchDepartmentObjects` is een `asynchrone functie `die de parameter `departmentId` ontvangt. Deze `parameter `vertegenwoordigt de ID van de afdeling waarvoor ik de objecten wil ophalen

### 2. definieren van de url met template literals

Binnen de `template literal` voeg ik de `waarde `van `departmentId` dynamisch toe aan de url met `${departmentId}`.

- Door de` departmentID` dynamisch aan de url toe te voegen, kunnen objecten van een specifieke afdeling worden opgehaald en weergegeven.

### `Breakdown samenvatting `

De parameter `departmentIds` in de url wordt gebruikt om objecten van een specifieke afdeling op te halen. De waarde van `departmentId`, die gelijk is aan de id van de afdeling, wordt dynamisch aan deze parameter toegevoegd. Dit zorgt er dus voor dat de API de objecten retourneert die tot die specifieke afdeling behoren.

**voorbeeld:** als `departmentId` gelijk is aan 5 wordt de url >

<img width="731" alt="Schermafbeelding 2024-08-06 om 02 49 25" src="https://github.com/user-attachments/assets/ae0790e4-b800-4663-823f-eeefe96d09f6">

wat de objecten van afdeling 5 ophaalt!!

De data wordt opgehaald van de url de repsonse omgezet in json en de eerste 10 object ID's uit de lijst worden geretourneerd (slice).

<details><summary>Volledige code breakdown</summary>

- `fetchDepartmentObjects `is een asynchrone functie die de objecten binnen een afdeling ophaalt.
- `departmentId `is een parameter die de ID van de afdeling vertegenwoordigt
- `objectsUrl` maakt de URL aan voor het ophalen van objecten binnen een specifieke afdeling door de departmentId parameter toe te voegen.
-` data.objectIDs.slice(0, 10)` retourneert de eerste 10 object ID's uit de opgehaalde data.

</details>


***


## `3. Object details ophalen`

Url: https://collectionapi.metmuseum.org/public/collection/v1/objects/[objectID]

Deze url geeft de details van een specifiek kunstwerk. Ik voeg de objectID toe als een parameter in de url.

```server.js
// Haal details van een individueel kunstwerk op
// haalt de details van een object op door het objectId te gebruiken als parameter en retourneer de details nadat deze zijn opgehaald
// hiermeee kun je de details van een specifiek object ophalen
const fetchObjectDetails = async (objectId) => {
  const objectUrl = `https://collectionapi.metmuseum.org/public/collection/v1/objects/${objectId}`;
  const data = await fetchJson(objectUrl);
  return data;
};
```
<details><summary>Code uitleg</summary>

Eerst definieer ik een asynchrone functie genaamd `fetchObjectDetails` die de` parameter objectId` accepteert. Deze parameter vertegenwoordigt de Id van het object waarvan ik de details wil ophalen.
- Ik gebruik hiervoor een `template literal` om de url te definieren en voeg de waarde van `objectId` dynamisch tie aan de url met `${objectId}`.

Vervolgens doet de `fetchJson helper functie`  een fetch aanroep naar de dynamisch gegenereerde url `(objectUrl)`.
- De` await` wacht tot de data is opgehaald en nadat de data is opgehaald, wordt de volledige `data geretourneerd`. Dit bevat de details van het object.

</details>
<img width="757" alt="Schermafbeelding 2024-08-08 om 19 49 40" src="https://github.com/user-attachments/assets/80fc3c4b-fbc5-4a23-8345-2d7b5b84a8e2">

***

# Routes definiëren 
### `7 & 8 augustus`
[Routes & index commit](https://github.com/Naddybs/the-met-redesign/commit/4b487ee0bbf599cc917160d4285b0dc739455689)

Routes bepalen hoe de server moet reageren op verschillende url paden die de gebruiker bezoekt. Ik leg hieronder verder uit hoe ik routes definieer en gebruik.

### Hoofdpagina route

```server.js
app.get('/', async (req, res) => {
  const departments = await fetchDepartments();
  res.render('index', { departments, objects: [] });
});
```
- Eerst definieer ik de route voor de hoofdpagina met `app.get ('/')`. Dit betekent dat wanneer iemand de url` 'http://localhost:3000/'` bezoekt, deze route wordt aangeroepen.
- Vervolgens heb ik een `asynchrone functie` gemaakt die een verzoek `(req)` ontvangt en een antwoord `(res) `terugstuurt.
- Ik roep de `fetchDepartments functie` aan om de lijst van afdelingen op te halen. 
- Tot slot wordt de `index.ejs gerenderd `en worden de afdelingen en een lege lijst van objecten doorgegeven. 

### Wat gebeurd er dus precies? 
Wanneer de hoofdpagina wordt bezocht, roept de route handler de `fetchDepartments functie` aan die ik eerder heb gedefinieerd. De `fetchDepartments functie` doet een `fetch aanroep` naar de url van de met API om afdelingen op te halen. De `respons` van de API wordt omgezet naar` JSON `en de lijst van afdelingen `(data.departments)` wordt teruggegeven. Tot slot wordt de lijst van afdelingen doorgeggeven aan de `index.ejs template en gerenderd` in de HTML pagina .

Als een gebruiker de hoofdpagina bezoekt, ziet hij dit:
<img width="367" alt="Schermafbeelding 2024-08-08 om 19 39 07" src="https://github.com/user-attachments/assets/315e2520-f739-435d-9e84-643f33c71016">

***
## Route: afdelingen pagina ('/department/:id')

Nu wil ik ervoor zorgen dat als een gebruiker op een afdeling klikt, hij naar een pagina wordt geleid waar de kunstwerken van die specifieke afdeling worden weergegeven.

```server.js
app.get('/department/:id', async (req, res) => {
  const departmentId = req.params.id;
  const objectIDs = await fetchDepartmentObjects(departmentId);

  const objects = await Promise.all(objectIDs.map(async (id) => {
    return await fetchObjectDetails(id);
  }));

  const departments = await fetchDepartments();
  res.render('index', { departments, objects });
});
```
### Code uitleg
Eerst definieer ik een route voor het pad /department/:id. Het :id gedeelte is een routeparameter. Het staat voor een dynamische waarde die kan veranderen, bijvoorbeeld /department/6 of /department/10.
- Vervolgens maak ik een asynchrone functie die een req ontvangt en res terugstuurt.

Ik definieer vervolgens departmentId wat gelijk is aan de waarde van req.param.id. 
- req.param.id haalt de waarde van de parameter id uit de url op. Dus als de url /department/6 is dan is departmentId gelijk aan 6

Daarna wordt de fetchDepartmentObjects functie aangeroepen met de parameter departmentId om de object ID's op te halen.
- Dit houdt in dat de lijst van objecten die bij een specifieke afdeling horen worden opgehaald.

Voor elke object ID in objectIDs wordt de functie fetchObjectDetails(id) aangeroepen om de details van dat specifieke object op te halen.

Tot slot wordt fetchDepartments() opnieuw aangeroepen om de lijst van afdelingen op te halen. Dit zorgt ervoor dat de meest recente lijst van afdelingen wordt weergegeven, voor het geval het is bijgewerkt.

***
# Dynamisch weergeven van data

Wanneer een gebruiker op een afdeling klikt, wordt de route '/department/:id' aangeroepen. Deze route haalt de objecten van de betreffende afdeling op en rendert de index.ejs pagina opnieuw met de opgehaalde data. Ik gebruik in de index.ejs EJS syntaxis om de afdelingen en objecten + details dynamisch weer te geven.

De index.ejs wordt gerenderd met met twee variabelen: departments en objects. Deze variabelen bevatten de lijst van afdelingen en de details van de objecten.

Wanneer je data ophaalt van een API krijg je JSON response terug. Deze bevat de gegevens die je nodig hebt. De structuur en naamgeving van deze gegevens wordt bepaald door de API.

# Pagina's scheiden eerste laag PE
### `9 augustus`

[Routes afgerond + index correct gerenderd](https://github.com/Naddybs/the-met-redesign/commit/7e5f6c0780a29099da3c5c2bcc59f7d34194833a).

[Artikel ARIA](https://trjones.dev/posts/the-difference-between-aria-label-aria-labelledby-and-aria-describedby/)

***
***
# PE laag 2 enhancen met css
### `13+14 augustus`
[Css commit](https://github.com/Naddybs/the-met-redesign/commit/ccbe1c0f0a7d611811065da0a4855cd84455ae11)
***
# Dynamisch afbeeldingen koppelen aan afdelingen
### `15 augustus`
[Commit geprobeerd met if else ](https://github.com/Naddybs/the-met-redesign/commit/0bb835719bfcb6d1307f555ce36fec81f92980fe)
The Met Api biedt geen afbeeldingen die zij gebruiken om de afdelingen te representeren. Om te vermijden dat ik handmatig afbeeldingen moet toevoegen per item ben ik naar manieren gaan zoeken om dit toch dynamisch te doen. Ik heb twee oplossingsrichtingen gevonden:
## 1. If else binnen de EJS template
Doormiddel van de if else statement heb ik specifieke afbeeldingen uit mijn assets gekoppeld aan de departmentID's. Dus als departmentId gelijk is aan 6 wordt de afbeelding die bij die afdeling hoort weergegeven.
Alhoewel dit een manier is vind ik het teveel code en is mijn index niet meer overzichtelijk.
## 2. Switch, case & return
[Switch, case & return](https://github.com/Naddybs/the-met-redesign/commit/0c11a85f011058e7716805495f0b63aa2aa715c0)
Ik heb inplaats van meerdere if statements in de ejs template, een functie aangemaakt genaamd departmentImage. Die zorgt ervoor dat de juiste afbeelding wordt weergegeven voor elke afdeling.
### Wat is een switch statement?
- een `switch statement` is een manier om een `variabele te controleren `(departmentImage) en verschillende acties uit te voeren afhankelijk van de waarde van die variabele.

### Wat is Case?
- `Case` is dan `de mogelijke waarde `van de variabele die je met switch controleert. Als de variabele gelijk is aan de waarde in de case, dan wordt de code dat erna komt uitgevoerd.

### Hoe heb ik het toegepast in mijn code?

`1. Functie aanmaken:`
- Ik heb een `functie `(departmentImage) aangemaakt die de taak heeft om de juiste afbeelding te koppelen aan een afdeling op basis van het depatmentID.

`2 Gebruik van switch:`
- Elke `case `komt overeen met de waarde van departmentID, dus als departmentID gelijk is aan 1 wordt de code binnen die case uitgevoerd.

`3. Gebruik van return:`
- `Return` stuurt een waarde terug vanuit de functie. Het retourneert de url van de juiste afbeelding die bij het departmentId hoort. Als departmentId gelijk is aan 1, zal de functie '/assets/american-dep.webp' worden "returned"

* [Artikel if else VS switch case - Medium](https://medium.com/@michellekwong2/switch-vs-if-else-1d458e7b0711#:~:text=A%20switch%20statement%20works%20much,case%20has%20to%20be%20executed.)

* [Hoe gebruik je het -Uitleg](https://www.digitalocean.com/community/tutorials/how-to-use-the-switch-statement-in-javascript)

***
# `Progressive enhancement- functionaliteiten`

***

# Afdelingen pagina enhancen met css
### `19 augustus`
[commit - mobile accordion ](https://github.com/Naddybs/the-met-redesign/commit/46a99f57ed8b392567abc46b9956e2d29e47ab4f)

### Accordion
Ik heb een accordion gemaakt voor de mobiele versie van de afdelingenpagina doormiddel van radio buttons en labels. De `radio buttons` worden gebruikt om te bepalen welke section van de accordion geopend is, je kan er maar 1 tegelijk selecteren. Door `de labels `te koppelen aan de radio buttons, kunnen gebruikers klikken om een afdelings section te openen of sluiten. Met de `:checked pseudo selector` wordt de inhoud van de accordion zichtbaar wanneer de bijbehorende radio button is geselecteerd. Het is dus functioneel zonder afhankelijk te zijn van javaScript.

### Pijl animatie
Om de accordion te verbeteren heb ik een pijl animatie toegevoegd voor `visuele aanwijzing`. Ik heb deze gemaakt door gebruik te maken van het `::after pseudo element`, dat een pijl toevoegt. Met css `transition `heb ik ervoor gezorgd dat er een rotatie plaatsvindt zodra je met je muis over de .collection-card hoverd of focust. Ook verandert hij dan van kleur, wat aangeeft dat de accordion sectie is geopend.

### Caroussel vanaf ipad scherm
Vanaf het ipad scherm heb ik de layout van de pagina aangepast om een carousel weer te geven in plaats van de accordion. Dit heb ik gedaan door binnen een media query de .collection-card elementen te verbergen en de .departments-container zo in te stellen dat deze horizontaal scrollbaar wordt.

***

# `Filterfunctie toevoegen `
### `22+23 augustus`
[Commit filtersysteem](https://github.com/Naddybs/the-met-redesign/commit/07cba7b5d37a239145232c7ac5128fe9f21f67e3)

Ik wil ervoor zorgen dat gebruikers kunstwerken kunnen zien op basis van de afdeling waartoe ze behoren. Dit maakt het makkelijker om te navigeren door kunstwerken van verschillende afdelingen.

Ik heb hiervoor een route op de server ingesteld die reageert wanneer een gebruiker een specifieke afdeling kiest. Als de gebruiker op een afdeling drukt wordt een verzoek naar de server gestuurd met de ID van die afdeling met GET. De server kijkt naar de ID van die afdeling en gebruikt deze om de juiste kunstwerken op te halen die bij die afdeling horen. De server stuurt tot slot de kunstwerken terug naar de browser zodat de gebruiker de gefilterde kunstwerken kan zien.

```server.js
// Route voor het filteren van objecten op basis van afdeling
// - Hier definieer ik een route voor het filteren van objecten op basis van afdeling
// - een query parameter is vereist om de afdeling te identificeren
// - als de query parameter niet is opgegeven, retourneer een foutmelding
// - als de query parameter is opgegeven, haal de objecten op die overeenkomen met de afdeling
app.get('/filter', async (req, res) => {
    const { departmentId } = req.query;
    if (!departmentId) {
      return res.status(400).json({ error: 'Department ID is required' });
    }
  });
```
- app.get('/filter'..) is de route op de server die wordt geactiveerd wanneer de gebruiker een afdeling selecteerd.

### Wat is een query parameter?
Wanneer je een website bezoekt en bepaalde gegevens via de url doorgeeft, gebeurt dit met een query parameter. Een query parameter is een stukje informatie dat aan het einde van een url wordt toegevoegd na een vraagteken.

`Voorbeeld:`

- De query parameter "departmentId=5" geeft aan dat je informatie wil opvragen voor afdeling 5. Het gedeelte voor het = teken is de naam van de parameter departmentID en na het = teken is de waarde van de parameter dus 5.

`Wat doet de code?`

- `const{departmentID} = req.query;`

Deze code is een techniek in javascript om waarden uit een object op een handige manier op te halen. Het zorgt ervoor dat je niet telkens naar het object hoeft te verwijzen om de waarde te krijgen. `req.query` is een object dat alle` query parameters `bevat die in de url zijn opgegeven.

- De `if statement` gebruik ik om te controleren of `departmentID` niet bestaat of leeg is, `!departmentID` oftewel als er geen departmentID is wordt er een reactie teruggestuurd met dat er een fout is opgetreden.

### Ophalen van objecten en details

```server.js
const objectIDs = await fetchDepartmentObjects(departmentId);
const objects = await Promise.all(objectIDs.map(async (id) => {
    return await fetchObjectDetails(id);
}));
```
Als de` departmentId `aanwezig is, haalt de server eerst een lijst van object ID's op die bij die afdeling horen met` fetchDepartmentObjects`. Daarna worden de details van elk object opgehaald met `fetchObjectDetails`.
Terugsturen van de resultaten:

```server.js
res.json(objects); // Stuur de gefilterde objecten als JSON naar de client
```
De opgehaalde objecten worden teruggestuurd naar de client in JSON format, zodat ze op de pagina kunnen worden weergegeven.

```server.js
} catch (error) {
    res.status(500).json({ error: 'An error occurred while fetching objects' });
}
```
Als er iets misgaat tijdens het ophalen van de gegevens, wordt een foutmelding teruggestuurd naar de client. Dit zorgt ervoor dat de gebruiker op de hoogte is van het probleem en het helpt bij het debuggen.


### Filter dropdown

```index.ejs
<section class="filter-section sticky-filter">
    <form class="filter-form">
        <label for="department-filter">Filter by Department:</label>
        <select id="department-filter" aria-label="Department filter">
            <option value="">Select Department</option>
            <% departments.forEach(department => { %>
                <option value="<%= department.departmentId %>"><%= department.displayName %></option>
            <% }) %>
        </select>
    </form>
</section>
```
Ik heb een formulier gemaakt die de dropdown bevat waaruit de gebruiker een afdeling kan selecteren. 

Ik heb eerst een container aangemaakt voor het filterformulier. `Label` geeft een beschrijving aan het `select element` en het select element is een dropdown menu waarin alle afdelingen worden weergegeven. Elk `option element` binnen de select tag vertegenwoordigt een afdeling die de gebruiker kan selecteren. De value van elke option is de unieke ID van de afdeling (departmentID) en de tekst binnen het option element is de naam van de afdeling (displayName).

### Dynamisch laden van afdelingen:

```index.ejs
<% departments.forEach(department => { %>
    <option value="<%= department.departmentId %>"><%= department.displayName %></option>
<% }) %>
```

EJS wordt hier gebruikt om door de lijst van afdelingen te lopen. De `forEach loop` loopt door elke afdeling in de departments` array`. Voor elke afdeling wordt een nieuwe` option tag` gegenereerd met de juiste `value` (departmentID) en de naam van de afdeling (displayName) als tekst.

## Javascript 
[DOM manipulation -uitleg](https://www.freecodecamp.org/news/dom-manipulation-in-javascript/)

### Hoe werkt het filtersysteem? -samenvatting

- De `forEach` loopt door elke kunstwerk (elk object in de objects array) in de lijst. 
- De `createElement('li')` maakt een nieuw HTML element, de list item die elk kunstwerk representeert. 
- De `classList.add('artwork-item')` geeft nadat het li element is gemaakt het een css class genaamd artwork-item. Dit zorgt ervoor dat het element wordt gestyled volgens de stijen die ik heb gedefinieerd in mijn css.
- Met `innerHTML` voeg ik de HTML toe aan het list item. dit omvat de img, titel, naam van de kunstenaar en een knop om het volledige kunstwerk te bekijken.
- `appendChild(artworkItem)` dit zorgt ervoor dat het nieuw gemaakte list item wordt toegevoegd aan de bestaande gallerij op de pagine (artworksGallery).

<details><summary> Super uitgebreide breakdown 😭</summary>

```JavaScript
document.addEventListener('DOMContentLoaded', () => {
```
Dit zorgt ervoor dat alles binnen de functie pas wordt uitgevoerd nadat de volledige HTML pagina is geladen.

```JavaScript
    const departmentFilter = document.getElementById('department-filter');
    const artworksGallery = document.getElementById('artworks-gallery');
```
- Dit haalt twee HTML elementen op met de `getElementById`, het `select element` waarin de gebruiker een afdeling kan kiezen. En de gallerij waarin de kunstwerken worden getoond.

```JavaScript
    departmentFilter.addEventListener('change', async () => {
        const departmentId = departmentFilter.value;
```
- Hier voeg ik een` eventListener` toe aan het filter element. De code binnen deze functie wordt uitgevoerd elke keer als de gebruiker de afdeling in de dropdown verandert. Het `change event` wordt geactiveerd wanneer de gebruiker een andere optie kiest in de dropdown.
- vervolgens wordt de `waarde` opgehaald van de geselecteerde optie in de dropdown (een specifiek departmentID).

```JavaScript
if (!departmentId) return;
```

- Dit controleert of de gebruiker een geldige afdeling heeft geselecteerd. Als er geen geldige keuze is gemaakt, stopt de functie met uitvoeren om te voorkomen dat er onnodige handelingen worden gemaakt als er niets is geselecteerd.

```JavaScript
const response = await fetch(`/filter?departmentId=${departmentId}`);
```

- Hier wordt een `fetch aanvraag` naar de server gedaan met de geselecteerde departmentId als `query parameter`. Deze aanvraag haalt de kunstwerken op die bij de gekozen afdeling horen.

```Javascript
        const objects = await response.json();
```
- Nadat de gegevens zijn opgehaald van de server, worden deze omgezet in een `JS object`. Dit object bevat de kunstwerken die zijn gefilterd op basis van de gekozen afdeling.

```JavaScript
artworksGallery.innerHTML = '';
```
- Dit zorgt ervoor dat de huidige kunstwerken in de gallerij worden gewist, zodat er ruimte is voor de nieuwe gefilterde resultaten.

```JavaScript
        objects.forEach(object => {
            const artworkItem = document.createElement('li');
            artworkItem.classList.add('artwork-item');
            artworkItem.innerHTML = `
                <img src="${object.primaryImageSmall}" alt="${object.title} by ${object.artistDisplayName}">
                <figcaption class="overlay">
                    <h3>${object.title}</h3>
                    <p>${object.artistDisplayName} - ${object.objectDate}</p>
                    <a href="/artwork/${object.objectID}" class="explore-button">Bekijk Kunstwerk</a>
                </figcaption>
            `;
            artworksGallery.appendChild(artworkItem);
        });
```
- Deze code zorgt ervoor dat wanneer een gebruiker een afdeling selecteert via de filter, alleen de kunstwerken van die specifieke afdeling worden weergegeven.

</details>
<img width="1440" alt="Schermafbeelding 2024-08-28 om 02 11 18" src="https://github.com/user-attachments/assets/4f5c6075-a923-4a0e-a558-e16cc2ed3479">

> progressively enhanced

***

# Email formulier POST
`24+25 augustus`
### Laag 1- core functionaity

Ik heb voor mijn detailpagina een `email formulier` gebouwd aan de hand van de `Web3Forms API` dat gebruiksvriendelijk, toegankelijk en progressively enhanced is. Het formulier biedt duidelijke feedback aan de gebruiker, met duidelijke aanwijzingen tijdens het invullen en verzenden.

`Web3forms` is een API service die het makkelijk maakt om formulieren te verzenden zonder dat er bavckend voor nodig is. Het enige dat je nodig hebt is een API key, en via een POST verzoek worden de gegevens van het formulier naar de API verzonden en die stuurt het door naar een vooraf ingestelde emailadres.

```index.ejs
<section class="email-form-section">
    <h2>Share this Artwork</h2>
    <form id="email-form" action="https://api.web3forms.com/submit" method="POST">
        <input type="hidden" name="access_key" value="4f79e79f-5c3d-45c0-af69-82f9ce7cb793">
        <input type="hidden" name="subject" value="Check out this artwork!">
        <input type="hidden" name="artwork_title" value="<%= object.title %>">
        <input type="hidden" name="artwork_url" value="https://the-met-redesign.onrender.com/artwork/<%= object.objectID %>">
        <input type="hidden" name="artwork_image" value="<%= object.primaryImage %>">

        <label for="email">Your Email:</label>
        <input type="email" id="email" name="email" required>

        <label for="friend-email">Friend's Email:</label>
        <input type="email" id="friend-email" name="friend-email" required>

        <label for="message">Message:</label>
        <textarea id="message" name="message" rows="4" placeholder="Write a personal message..."></textarea>

        <button type="submit">Send</button>
    </form>
</section>
```

- Ik ben begonnen met een `form` element dat een `POST verzoek` uitvoert naar de `Web3forms API`. Ik heb een aantal verborgen velden aangemaakt die informatie bevatten zoals de `access key`, het onderwerp van de email en gegevens over het kunstwerk dat de gebruiker kan delen. 
- Vervolgens heb ik `invoervelden` gemaakt waar de gebruiker zijn of haar emailadres invoert, evenals het emaildres van de ontvanger en een optioneel bericht. De velden zijn `required` dus ze moeten ingevuld worden.
- Met de `submit button` dient de gebruiker het formulier in en worden de ingevoerde gegevens verzonden naar de server.

<img width="900" alt="Schermafbeelding 2024-08-25 om 11 56 54" src="https://github.com/user-attachments/assets/09b43426-48fe-418b-a125-875c2e7b5c7f">

<img width="900" alt="Schermafbeelding 2024-08-26 om 05 41 37" src="https://github.com/user-attachments/assets/f9858674-830b-40e0-8018-ecd7c7e79db8">


### Javascript enhancing 
```JavaScript

// E-mail form setion /////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
// 1. Ik selecteer de elementen die ik nodig heb uit de DOM: email-form, form-feedback, email, friend-email en de submit button.
document.addEventListener('DOMContentLoaded', () => {
    const form = document.getElementById('email-form');
    const feedback = document.getElementById('form-feedback');
    const emailField = document.getElementById('email');
    const friendEmailField = document.getElementById('friend-email');
    const submitButton = form.querySelector('button[type="submit"]');

    // Functie om te controleren of een e-mailadres geldig is
    const isValidEmail = email => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);

    // Functie om de status van een veld bij te werken, als het e-mailadres geldig is, wordt de rand groen, anders rood
    const updateFieldState = (field) => {
        field.style.borderColor = isValidEmail(field.value) ? 'green' : 'red';
    };

    //  Dit zorgt ervoor dat de rand van de invoervelden groen of rood wordt wanneer de gebruiker iets invoert
    emailField.addEventListener('input', () => updateFieldState(emailField));
    friendEmailField.addEventListener('input', () => updateFieldState(friendEmailField));

    form.addEventListener('submit', async (e) => {
        e.preventDefault(); // Voorkomt standaard verzending
        // Controleert of beide e-mailadressen geldig zijn
        if (isValidEmail(emailField.value) && isValidEmail(friendEmailField.value)) {
        //    Als de e-mailadressen geldig zijn, wordt de knop gedeactiveerd en de tekst veranderd in 'sending...'
            submitButton.textContent = 'sending...';
            submitButton.disabled = true;
            submitButton.style.backgroundColor = '#ccc'; 
        //  Maakt een FormData object aan en voegt de waarden van de invoervelden toe
        //  Dit houdt in dat de waarden van de invoervelden worden verzonden naar de server
            const formData = new FormData(form);
            try {
                const response = await fetch(form.action, {
                    method: 'POST',
                    body: formData,
                });
        // Als de e-mail succesvol is verzonden, wordt de feedback tekst groen en wordt het formulier gereset
                if (response.ok) {
                    feedback.textContent = "Email succesfully sent!";
                    feedback.style.color = "green";
                    form.reset();
                } else {
                    throw new Error(); 
                }
            } catch {
                feedback.textContent = "There was an error. Try again.";
                feedback.style.color = "red";
            }

            //  Dit zorgt ervoor dat de knop weer actief wordt en de tekst weer wordt veranderd in 'send'
            submitButton.textContent = 'send';
            submitButton.disabled = false;
            submitButton.style.backgroundColor = '#e4002b'; 
        } else {
            feedback.textContent = 'Fill in the form correctly.';
            feedback.style.color = 'red';
        }
    });
});
```

- Ik selecteer de elementen uit de `DOM`, zoals het formulier `(email-form`), de invoervelden voor de emailadressen `(email + friend-email)`, de verzend knop (`submitbutton)` dn het feedbacj element `(form-feedback)`.
- Er is een` functie` genaamd `isValidEmail` om te controleren of een ingevoerd emailadres een geldig formaat heeft.
- Ik heb voor visuele aanwijzingen de functie `updateFieldState` toegevoegd. Deze functie verandert de kleur van de rand van het invoerveld naar groen als het correct is en naar rood als het ongeldig is.
- Als de gebruikder het formulier `indient`, wordt eerst `gecontroleerd` of beide emailadressen geldig zijn. Als dit het gevak is verandert de tekst op de button naar `sending..` en wordt de knop tijdelijk gedeactiveerd zodat het niet meerdere keren wordt verzonden.
- met behulp van een `fetch functie `worden de egegevens verzonden en zodra de verzending succesvol is ontvangt de gebruiker een groene melding met dat het succesvol is of bij een fout een rode error melding.
- als laatste wordt na verzending de knop teruggezet naar zijn oorspronkelijke staat en wordt de knop dus weer actief. Hierdoor kan de gebruiker het formulier opnieuw gebruiken zonder de pagina te refreshen.

<img width="900" alt="Schermafbeelding 2024-08-26 om 05 39 35" src="https://github.com/user-attachments/assets/69771b9b-03a1-41f3-afdd-d54a0b680ae5">

<img width="900" alt="Schermafbeelding 2024-08-26 om 05 17 24" src="https://github.com/user-attachments/assets/1ab1f18a-edfd-43b4-89b2-d9ea16702bde">



***

# Toegankelijkheid & performance 

Toegankelijkheid is van groot belang om ervoor te zorgen dat de website bruikbaar is voor alle gebruikers, inclusief diegenen met beperkingen. Hier zijn de belangrijkste maatregelen die ik heb genomen om de toegankelijkheid te verbeteren:

- semantische HTML 
```index.ejs
<header class="hero-section" role="banner">
    <section class="hero-image-bg">
        <img src="/assets/painting-1.webp" alt="" style="width:100%; max-width: 300px;"  aria-hidden="true"> 
        <img src="/assets/painting-2.webp" alt="" style="width:100%; max-width: 300px;"  aria-hidden="true">
        <img src="/assets/painting-3.webp" alt="" style="width:100%; max-width: 300px;"  aria-hidden="true">
        <img src="/assets/painting-4.webp" alt="" style="width:100%; max-width: 300px;"  aria-hidden="true">
    </section>

    <aside class="hero-overlay" aria-hidden="true"></aside> 

    <article class="hero-content">
        <h1 class="hero-title">
            <span class="red-block">The Met Museum </span>
            <span class="black-block">Collection</span>
        </h1>
    </article>
</header>
```
- ARIA attributen, voor decoratieve afbeeldinenheb ik hidden true geveven zodat screenreaders het negeren en de focus op belangrijke dingen blijft.
```index.ejs
<img src="/assets/painting-1.webp" alt="" style="width:100%; max-width: 300px;"  aria-hidden="true"> 
```
- Voor interactieve elementen zoals knoppen en formulieren heb ik aria-live="polite" gebruikt om ervoor te zorgen dat veranderingen in de inhoud (zoals foutmeldingen) op een duidelijke manier worden aangekondigd aan gebruikers van screenreaders.
```index.ejs
   <p id="form-feedback" aria-live="polite"></p>
```
- De invoervelden voor het e-mailformulier zijn zo opgezet dat ze duidelijke visuele feedback geven bij foutieve invoer. Groene randen en achtergrondkleuren geven aan dat de invoer correct is, terwijl rode randen en achtergronden wijzen op foutieve invoer. 
```css
input[type="email"]:valid, textarea:valid {
    border-color: #28a745;
    background-color: #eaffea;
}

input[type="email"]:invalid, textarea:invalid {
    border-color: #dc3545;
    background-color: #ffe6e6;
}
```


-Ik heb moderne afbeeldingsformaten zoals WebP gebruikt. Dit verkort de laadtijden, vooral op mobiele apparaten.
- Ondanks dat ik heb geprobeerd om standaard breedte- en hoogtewaarden toe te voegen aan afbeeldingen voor een stabielere lay-out, bleef de performance op sommige pagina's een uitdaging. Dit is een aandachtspunt voor toekomstige optimalisaties.

```index.ejs
<img src="/assets/painting-1.webp" alt="" style="width:100%; max-width: 300px;" aria-hidden="true">
```




