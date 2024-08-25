# Ontwerpproces

### Serverstructuur & Data flow
In het begin van mijn project heb ik voor mezelf geschetst hoe ik gegevens zou ophalen via fetchJson met behulp van een helperfunctie. Deze schetsen gaven me inzicht in hoe ik dit voor elke pagina zou aanpakken. Door de stappen van server tot client te visualiseren, kon ik een helder beeld krijgen van de gegevensstroom en hoe ik dit in mijn code moest implementeren.

Na deze stap heb ik een dataflow-diagram gemaakt om te zien hoe de gegevens via de API door het systeem stromen. Dit gaf me de mogelijkheid om functies aan te maken voor de verschillende API-endpoints, zoals het ophalen van afdelingen, objecten en details van kunstwerken.

### Sitemap
De sitemap fungeerde als basis voor de opbouw van mijn code. Het stelde me in staat om de structuur van de website in kaart te brengen, met als belangrijkste onderdelen de hoofdpagina, de afdelingenpagina, en de detailpagina van kunstwerken. Dankzij de sitemap had ik een goed overzicht van de navigatie en structuur van mijn website, wat hielp bij het bepalen hoe ik de data zou ophalen en de API-endpoints zou definiëren. Dit zorgde ervoor dat de gegevens op de juiste manier werden geladen en weergegeven op elke pagina.

## Enhancing van de Website

### Wireframes & Wireflows
Gedurende het project heb ik schetsen gemaakt op Figma om een overzicht te krijgen van de structuur en lay-out van de website. Deze wireframes hielpen me om een duidelijk beeld te krijgen van de informatiestructuur en de manier waarop ik de huisstijl wilde implementeren. Door steeds meer staten van de pagina's te schetsen en deze te verbinden in een wireflow, kon ik de navigatiestromen van de website visualiseren. Dit gaf me een goed beeld van de gebruikerservaring en hoe de verschillende onderdelen van de website samenwerkten.

### Huisstijl
De huisstijl van de website is consequent doorgevoerd door gebruik te maken van de kleuren en typografie van The Met Museum. Dit waarborgt de visuele identiteit en zorgt ervoor dat de gebruikers een vertrouwde en professionele ervaring hebben. De kleuren en lettertypen zijn zorgvuldig gekozen om zowel esthetisch aantrekkelijk als goed leesbaar te zijn, wat bijdraagt aan de algehele gebruikerservaring.

### Schetsen en Progressive Enhancement
Ik heb Progressive Enhancement toegepast om ervoor te zorgen dat de website voor zoveel mogelijk gebruikers toegankelijk is, ongeacht de technologie die ze gebruiken. Dit betekent dat de basisfunctionaliteit van de website, zoals het filteren van afdelingen en het bekijken van kunstwerken, zonder JavaScript werkt. Gebruikers die moderne browsers gebruiken, profiteren echter van verbeterde functionaliteit en interactiviteit dankzij JavaScript.

* Accordion voor Afdelingen: Voor mobiele apparaten heb ik een toegankelijk accordion gemaakt met radio buttons en labels. Dit zorgt ervoor dat de website functioneel blijft zonder afhankelijk te zijn van JavaScript. Gebruikers kunnen de inhoud van de accordion openen en sluiten zonder dat er JavaScript nodig is, wat de toegankelijkheid verbetert.

* Filtersysteem: Het filtersysteem werkt zonder JavaScript, maar voor gebruikers met JavaScript-ondersteuning heb ik het systeem zo ontworpen dat de getoonde kunstwerken direct worden bijgewerkt wanneer ze een afdeling selecteren. Dit biedt een soepelere en meer interactieve gebruikerservaring.

* E-mailformulier: Het e-mailformulier is ontworpen om te werken zonder JavaScript, waardoor de basisfunctionaliteit behouden blijft. Gebruikers kunnen het formulier invullen en verzenden, zelfs als JavaScript is uitgeschakeld. Voor gebruikers met JavaScript-ondersteuning heb ik echter extra validatie en feedback toegevoegd, zodat ze direct visuele bevestiging krijgen als ze de velden correct invullen of als er een fout optreedt.

### Breakdown schetsen 
Voor deze functionaliteiten heb ik vooraf breakdown-schetsen gemaakt om de opbouw van de code te plannen en mogelijke problemen te identificeren. Deze schetsen hielpen me te bepalen hoe ik de kernfunctionaliteit kon behouden, zelfs zonder JavaScript. Het gebruik van Progressive Enhancement zorgt ervoor dat de website toegankelijk en gebruiksvriendelijk blijft, ongeacht de technische mogelijkheden van de gebruiker.




