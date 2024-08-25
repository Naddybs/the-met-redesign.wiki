# Ontwerpproces

_Gedurende het project heb ik gebruik gemaakt van verschillende ontwerpmethoden zoals sitemaps, wireframes, wireflows, dataflows om een gestructureerd overzicht te krijgen van de website. _

## Server structuur & data

### Data flow:

Tijdens de eerste fase van het project heb ik geschetst hoe ik gegevens zou ophalen via de fetchJson helperfunctie. Dit gaf me een duidelijk beeld van hoe ik data van The Met Museum API naar mijn website zou halen. Ik heb de stappen geschetst van server tot client, waarbij ik zorgvuldig heb geanalyseerd hoe de gegevens via de API door het systeem stromen. Hierdoor kon ik functies aanmaken voor de verschillende endpoints, wat de basis legde voor de verdere ontwikkeling van de website.

### Sitemap:

Om de structuur van de website te definiëren, heb ik een sitemap gemaakt. Dit hielp me bij het visualiseren van de verschillende pagina’s, zoals de hoofdpagina, de afdelingenpagina en de detailpagina van kunstwerken. Door de sitemap te maken, kon ik ook de opbouw van mijn code structureren en bepalen hoe ik de data zou fetchen en de verschillende endpoints zou definiëren.

### Wireframes & wireflows

Tijdens het project heb ik schetsen gemaakt met behulp van Figma om een overzicht te krijgen van de structuur en lay-out van de website. Deze wireframes dienden als opzet bij het ontwerpen van de pagina’s en bij het bepalen van de navigatiestromen. Ik heb deze schetsen later gecombineerd in een wireflow om de navigatie op de website duidelijk te maken en te zien hoe de verschillende pagina’s met elkaar verbonden zijn.

### Huisstijl
Een van de cruciale ontwerpkeuzes was het consistent toepassen van de huisstijl van The Met Museum. Dit omvatte het gebruik van de kenmerkende kleuren en lettertypen. Door deze consistentie kon ik een website buwen die visueel aantrekkelijk is en vertrouwd aanvoelt voor de gebruiker, wat bijdraagt aan een positieve gebruikerservaring.

### Schetsen en progressive enhancement
Bij het bouwen van de website heb ik ervoor gekozen om progressive enhancement toe te passen. Dit was een cruciale ontwerpkeuze, omdat het ervoor zorgt dat de website toegankelijk is voor een breed publiek, ongeacht de technologie die ze gebruiken. De basisfunctionaliteiten van de website, zoals het filteren van afdelingen, het bekijken van kunstwerken en het een kunstwerk sturen via de mail, werken zonder JavaScript.

Voorbeelden:

- Accordion voor afdelingen: Op mobiele apparaten heb ik een accordion gemaakt die werkt met radio buttons en labels, zodat de functionaliteit behouden blijft, zelfs zonder JavaScript. De keuze voor radio buttons in combinatie met CSS zorgt ervoor dat de secties van de accordion functioneel blijven zonder JavaScript, wat essentieel is voor gebruikers met beperkte technologie.

- Filtersysteem: Het filtersysteem is ontworpen om te functioneren zonder JavaScript. Met JavaScript-ondersteuning wordt de gebruikservaring echter verbeterd, omdat de resultaten direct worden bijgewerkt zonder de pagina te vernieuwen.

- E-mailformulier: Het e-mailformulier is toegankelijk zonder JavaScript, maar biedt verbeterde validatie en feedback wanneer JavaScript is ingeschakeld, wat de gebruikerservaring verbeterd.

### API integratie

Een andere cruciale ontwerpkeuze was het gebruik van API integratie om dynamische en actuele gegevens van The Met Museum te gebruiken. Dit stelde me in staat om een interactieve en up-to-date website te bouwen, waarbij de inhoud continu wordt vernieuwd op basis van de laatste beschikbare data. Dit is een belangrijk aspect van de gebruikerservaring en zorgt voor een website die relevant en informatief blijft.

Voorbeelden:

- Endpoints voor Afdelingen en Kunstwerken: Door de API te gebruiken, kan ik dynamische content genereren op basis van gebruikersinteracties, zoals het selecteren van een afdeling of kunstwerk.

- Filterfunctie: Het gebruik van parameters in de API-oproepen maakt het mogelijk voor gebruikers om specifiek te filteren op afdelingen, wat de navigatie en toegang tot informatie aanzienlijk verbetert.

