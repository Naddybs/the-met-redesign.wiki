# Ontwerpproces
> Gedurende het project heb ik gebruik gemaakt van verschillende ontwerpmethoden zoals sitemaps, wireframes, wireflows, dataflows om een gestructureerd overzicht te krijgen van de website. 

***

### ontwerp principes
### `consistency`
- De huisstijl is door de hele website consistent gehouden door gebruik te maken van dezelfde kleuren en lettertypen.

<img width="400" alt="Schermafbeelding 2024-08-25 om 21 47 07" src="https://github.com/user-attachments/assets/4e3170f8-f4f9-466d-b3c3-1a2f1cf06cd5">


### `Progressive disclosure`
- Op de mobiele versie van de afdelingenpagina worden de afdelingen weergegeven in een accordion. Dit zorgt ervoor dat de gebruiker niet overweldigd wordt met teveel info.

<img width="400" alt="Schermafbeelding 2024-08-26 om 04 23 07" src="https://github.com/user-attachments/assets/e7139f6e-0e05-4e48-9b05-5595b1487651">


### `Responsive design`
- Ik heb de website ontworpen met een mobile first benadering. Ik heb verschillende ontwerpen aan de hand van schermformaten.
<img width="400" alt="Schermafbeelding 2024-08-26 om 04 24 33" src="https://github.com/user-attachments/assets/bc0867ed-49f5-4195-9597-39b8522bd80b">

### `Visual feedback`
- De knoppen, zoals de filterknop en de verzendknop van het e-mailformulier, geven duidelijke visuele feedback wanneer ze worden ingedrukt. Bijvoorbeeld door van kleur te veranderen of door een loading state weer te geven.
- De accordion bevat pijltjes die draaien om aan te geven dat de sectie geopend of gesloten is.
<img width="400" alt="Schermafbeelding 2024-08-26 om 04 26 01" src="https://github.com/user-attachments/assets/e1600c54-d9a1-4ab6-a233-e0c1d31aac36">


***


## Server structuur & data

### Data flow:

Tijdens de eerste fase van het project heb ik geschetst hoe ik gegevens zou ophalen via de fetchJson helperfunctie. Dit gaf me een duidelijk beeld van hoe ik data van The Met Museum API naar mijn website zou halen. Ik heb de stappen geschetst van server tot client, waarbij ik zorgvuldig heb geanalyseerd hoe de gegevens via de API door het systeem stromen. Hierdoor kon ik functies aanmaken voor de verschillende endpoints, wat de basis legde voor de verdere ontwikkeling van de website.

<img width="700" alt="Schermafbeelding 2024-08-25 om 21 41 44" src="https://github.com/user-attachments/assets/780d0eb4-b41f-4e47-9e17-4f993d318679">

***

### Sitemap:

Om de structuur van de website te definiëren, heb ik een sitemap gemaakt. Dit hielp me bij het visualiseren van de verschillende pagina’s, zoals de hoofdpagina, de afdelingenpagina en de detailpagina van kunstwerken. Door de sitemap te maken, kon ik ook de opbouw van mijn code structureren en bepalen hoe ik de data zou fetchen en de verschillende endpoints zou definiëren.

<img width="700" alt="Schermafbeelding 2024-08-25 om 21 42 02" src="https://github.com/user-attachments/assets/be2257fb-f26b-478e-b856-3477e319ca86">

***

### Wireframes & wireflows

Tijdens het project heb ik schetsen gemaakt met behulp van Figma om een overzicht te krijgen van de structuur en lay-out van de website. Deze wireframes dienden als opzet bij het ontwerpen van de pagina’s en bij het bepalen van de navigatiestromen. Ik heb deze schetsen later gecombineerd in een wireflow om de navigatie op de website duidelijk te maken en te zien hoe de verschillende pagina’s met elkaar verbonden zijn.

<img width="600" alt="Schermafbeelding 2024-08-25 om 21 47 07" src="https://github.com/user-attachments/assets/1c7b632f-a0cc-4e4e-b677-7910824cec1c">


[Bekijk hier mijn ontwerpen op Figma](https://www.figma.com/design/eVrGt0uvCHwfENAgh3CDWe/Untitled?t=XTeC7Z3vdTzAP9he-1)


***
## Cruciale ontwerpkeuzes

### Huisstijl
Een van de cruciale ontwerpkeuzes was het consistent toepassen van de huisstijl van The Met Museum. Dit omvatte het gebruik van de kenmerkende kleuren en lettertypen. Door deze consistentie kon ik een website buwen die visueel aantrekkelijk is en vertrouwd aanvoelt voor de gebruiker, wat bijdraagt aan een positieve gebruikerservaring.

### Schetsen en progressive enhancement
Bij het bouwen van de website heb ik ervoor gekozen om progressive enhancement toe te passen. Dit was een cruciale ontwerpkeuze, omdat het ervoor zorgt dat de website toegankelijk is voor een breed publiek, ongeacht de technologie die ze gebruiken. De basisfunctionaliteiten van de website, zoals het filteren van afdelingen, het bekijken van kunstwerken en het een kunstwerk sturen via de mail, werken zonder JavaScript.

Voorbeelden:

- Accordion voor afdelingen: Op mobiele apparaten heb ik een accordion gemaakt die werkt met radio buttons en labels, zodat de functionaliteit behouden blijft, zelfs zonder JavaScript. De keuze voor radio buttons in combinatie met CSS zorgt ervoor dat de secties van de accordion functioneel blijven zonder JavaScript, wat essentieel is voor gebruikers met beperkte technologie.

- Filtersysteem: Het filtersysteem is ontworpen om te functioneren zonder JavaScript. Met JavaScript-ondersteuning wordt de gebruikservaring echter verbeterd, omdat de resultaten direct worden bijgewerkt zonder de pagina te vernieuwen.

- E-mailformulier: Het e-mailformulier is toegankelijk zonder JavaScript, maar biedt verbeterde validatie en feedback wanneer JavaScript is ingeschakeld, wat de gebruikerservaring verbeterd.

<img width="700" alt="Schermafbeelding 2024-08-25 om 21 42 25" src="https://github.com/user-attachments/assets/af22d48d-5c31-4d60-aa2a-f42315b8524f">

<img width="700" alt="Schermafbeelding 2024-08-25 om 21 42 45" src="https://github.com/user-attachments/assets/2122ac46-1c6f-4991-82a6-43155861bb93">

<img width="400" alt="Schermafbeelding 2024-08-26 om 04 29 41" src="https://github.com/user-attachments/assets/d0992e1f-8eb0-473e-b249-2a5f37537aa6">

<img width="700" alt="Schermafbeelding 2024-08-26 om 04 30 27" src="https://github.com/user-attachments/assets/d33ee0dc-47b8-4ecc-884d-27fecd0c7761">




### API integratie

Een andere cruciale ontwerpkeuze was het gebruik van API integratie om dynamische en actuele gegevens van The Met Museum te gebruiken. Dit stelde me in staat om een interactieve en up-to-date website te bouwen, waarbij de inhoud continu wordt vernieuwd op basis van de laatste beschikbare data. Dit is een belangrijk aspect van de gebruikerservaring en zorgt voor een website die relevant en informatief blijft.

Voorbeelden:

- Endpoints voor Afdelingen en Kunstwerken: Door de API te gebruiken, kan ik dynamische content genereren op basis van gebruikersinteracties, zoals het selecteren van een afdeling of kunstwerk.

- Filterfunctie: Het gebruik van parameters in de API-oproepen maakt het mogelijk voor gebruikers om specifiek te filteren op afdelingen, wat de navigatie en toegang tot informatie aanzienlijk verbetert.

