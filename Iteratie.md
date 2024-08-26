# Iteratie

## `Analysefase: inventariseren wat er moet gebeuren`
In de analysefase heb ik de opdracht grondig geanalyseerd om een duidelijk beeld te krijgen van wat er precies gedaan moest worden. Ik ben begonnen met het onderzoeken van de The Met API om te bepalen welke data beschikbaar is en hoe ik deze kan gebruiken op mijn website. Hierbij heb ik aandacht besteed aan de verschillende endpoints die The Met API biedt, zoals afdelingen, objecten, en kunstwerkdetails. Door deze API grondig te onderzoeken, kon ik bepalen welke gegevens ik nodig had om de verschillende pagina's op mijn website te vullen. Dit heeft erg geholpen bij het schetsen van een sitemap en datastructuur als opzet om te beginnen met bouwen.

Daarnaast heb ik de huisstijl van The Met geanalyseerd om ervoor te zorgen dat mijn ontwerp in lijn is met de visuele identiteit van het museum. Dit hielp me bij het maken van cruciale ontwerpkeuzes, zoals de kleurenschema's, typografie en algemene lay-out van de website.

https://github.com/Naddybs/the-met-redesign/wiki/Analyseren-%F0%9F%94%8D#opdrachtomschrijving

***

## `Ontwerpfase: methoden en technieken voor het ontwerp`
Tijdens de ontwerpfase heb ik verschillende methoden en technieken gebruikt om een duidelijk beeld te krijgen van wat ik moest bouwen. Ik heb wireframes gemaakt om de lay-out en structuur van de pagina's te visualiseren, inclusief de hoofdstructuur van de hoofdpagina, de afdelingenpagina en de detailpagina voor kunstwerken. Deze wireframes dienden als opzet voor het bouwen van de website en hielpen mij bij het maken van beslissingen over de plaatsing van inhoud en navigatie elementen.

Daarnaast heb ik een sitemap en dataflow gemaakt om de interactie tussen de verschillende pagina's en de API te begrijpen. Hierdoor kon ik zien hoe de gegevens door het systeem zouden stromen en welke routes ik moest definiëren om de website te laten werken. Dit proces zorgde ervoor dat ik de code goed kon structureren en organiseren.

https://github.com/Naddybs/the-met-redesign/wiki/Ontwerpen%F0%9F%91%A9%E2%80%8D%F0%9F%8E%A8#server-structuur--data

***

## `Bouwfase: Realiseren van het ontwerp`
De bouwfase heb ik stap voor stap opgebouwd met behulp van Node.js, Express, en EJS. Door gebruik te maken van The Met API heb ik data opgehaald via fetch methoden en dynamisch weergegeven op de pagina's. Het e-mailformulier op de detailpagina is gebouwd met de Web3Forms API, waarbij ik POST-verzoeken heb gebruikt om e-mails te verzenden. De website is ontwikkeld met een mobile-first benadering en progressively enhanced, wat betekent dat de kernfunctionaliteit werkt zonder JS, maar dat de ervaring wordt verbeterd voor gebruikers met JS ondersteuning. CSS werd gebruikt om de huisstijl van The Met te implementeren, en JS voegde extra interactiviteit toe, zoals filteren en directe feedback bij formulierinzendingen.

https://github.com/Naddybs/the-met-redesign/wiki/Bouwen%F0%9F%91%B7%E2%80%8D%E2%99%80%EF%B8%8F

***

## `Testfase: testen en verbeteren van het ontwerp`
Tijdens de testfase heb ik verschillende methoden en technieken ingezet om de website te testen en te verbeteren. Allereerst heb ik een gebruikerstest uitgevoerd waarin ik mijn zus als testpersoon heb gevraagd om de website te gebruiken en feedback te geven op de navigatie en toegankelijkheid. Op basis van haar feedback, zoals dat de afdelingenpagina op een telefoon onoverzichtelijk was, heb ik een accordion toegevoegd voor de mobiele weergave om de gebruiksvriendelijkheid te verbeteren.

Daarnaast heb ik de website getest op toegankelijkheid en performance door Lighthouse te gebruiken. Hierbij kwam naar voren dat er ruimte was voor verbetering, bijvoorbeeld door afbeeldingen te comprimeren en tekstcompressie toe te passen.

https://github.com/Naddybs/the-met-redesign/wiki/Testen
https://github.com/Naddybs/the-met-redesign/wiki/Testen#performance--toegankelijkheid

***

## `Integratiefase: live zetten van de website`
In de integratiefase heb ik mijn website live gezet via Render. Om de website online te krijgen, heb ik de nodige commando's in de terminal uitgevoerd om mijn Express app te starten en ervoor te zorgen dat alle routes correct werden weergegeven.

https://github.com/Naddybs/the-met-redesign/wiki/Integreren



