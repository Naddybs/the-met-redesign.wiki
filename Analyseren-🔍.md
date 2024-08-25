# `The Metropolitan Museum of Art: redesign`

***
## Inleiding

_The metropolitan Museum of Art oftewel the The Met is een van de grootste kunstmusea ter wereld. Het museum heeft meer dan 2 miljoen kunstwerken die een periode van meer dan 5000 jaar bestaan. The Met is toegewijd aan het bevorderen van kunsteducatie en het delen van rijkdom van wereldculturen door middel van hun uitgebreide collectie en diverse programma's._

<img width="613" alt="Schermafbeelding 2024-08-02 om 16 59 33" src="https://github.com/user-attachments/assets/9a25f19a-b441-4c86-b67a-5fa134b53d52">


***
### Opdrachtomschrijving

Voor mijn herkansende opdracht ontwerp en bouw ik een website waarbij gebruikers de collectie van The Met kunnen bekijken. De website moet een overichtspagina bevtten waar gebruikers in de collectie kunnen zoeken, filteren en/of sorteren. Daarnaast moeten gebruikers kunnen doorklikken naar de detailpagina's van individuele kunstwerken. Er moet ook een formulier zijn waarmee gebruikers kunstwerken kunnen delen via e-mail.

### Doelstelling

Het doel van deze opdracht is om een functionele en gebruiksvriendelijke website te bouwen die toegang biedt tot de collectie van The Met, gebruikmakend van hun openbare API. De website moet gebruikmaken van progressive enhancement, en voldoen aan toegankelijkheidsstandaarden.

***

### The Met API
Voordat ik begin met schetsen wil ik eerst begrijpen welke data van de API beschikbaar is en hoe ik deze kan gebruiken. The Met Museum API biedt verschilende endpoints, zoals:
- Het ophalen van afdelingen 
<img width="400" alt="Schermafbeelding 2024-08-26 om 01 57 33" src="https://github.com/user-attachments/assets/d5d152b2-c96a-49b0-99ad-1434f4c96c64">


- Het verkrijgen van objecten binnen een afdeling 
<img width="400" alt="Schermafbeelding 2024-08-26 om 01 58 18" src="https://github.com/user-attachments/assets/074a6caf-5cc1-4d3c-b81e-33b2d7b41aaa">

- Het opvragen van details van individuele kunstwerken 
<img width="400" alt="Schermafbeelding 2024-08-26 om 01 57 58" src="https://github.com/user-attachments/assets/17299292-2624-4381-a769-b25f9b714668">



Voorbeeld van het gebruik van The Met API:

Afdelingen ophalen: Met het endpoint GET /departments kon ik een lijst van alle afdelingen binnen The Met Museum verkrijgen. Deze informatie is essentieel voor het dynamisch weergeven van afdelingen op de hoofdpagina van de website.
Objecten binnen een afdeling ophalen: Door de parameter departmentIds te gebruiken in de URL, zoals in GET /objects?departmentIds=[id], kon ik specifiek objecten ophalen die behoren tot een bepaalde afdeling. Dit is gebruikt om de kunstwerken van een geselecteerde afdeling op de afdelingenpagina weer te geven.
Details van een kunstwerk ophalen: Voor het weergeven van gedetailleerde informatie over een specifiek kunstwerk op de detailpagina heb ik het endpoint GET /objects/[objectID] gebruikt. Dit gaf mij alle benodigde informatie zoals de titel, kunstenaar, medium, en afmetingen van het kunstwerk.
Door het analyseren van deze API-endpoints kon ik een duidelijk plan opstellen voor het implementeren van dynamische dataweergave op mijn website, waardoor gebruikers real-time informatie konden opvragen en bekijken.

Verkennen van Web3Forms API
Naast The Met API heb ik ook de Web3Forms API onderzocht voor het implementeren van een e-mailformulier op de detailpagina van de website. Web3Forms is een eenvoudig te gebruiken service waarmee je formuliergegevens kunt verzenden zonder dat je een eigen backend hoeft te bouwen.

Werking van Web3Forms API:

POST-verzoek: Het e-mailformulier maakt gebruik van een POST-verzoek om de ingevoerde gegevens naar de Web3Forms API te sturen. Hiervoor heb ik de actie-URL van het formulier ingesteld op https://api.web3forms.com/submit.
Gebruik van verborgen velden: Om ervoor te zorgen dat de juiste informatie wordt verzonden, heb ik verborgen velden toegevoegd aan het formulier, zoals access_key voor authenticatie en specifieke gegevens over het kunstwerk (zoals titel, URL en afbeelding).
Progressive Enhancement: Hoewel het formulier zonder JavaScript werkt, heb ik JavaScript toegevoegd om de gebruikerservaring te verbeteren. Dit omvat real-time validatie van e-mailadressen en visuele feedback bij het succesvol of onsuccesvol verzenden van het formulier.
Door het verkennen van zowel The Met API als Web3Forms API in de analysefase, kon ik een solide basis leggen voor de verdere ontwikkeling van mijn website. Deze API's hebben me in staat gesteld om dynamische en interactieve functies te integreren die de gebruikerservaring verbeteren.

## Styleguide en merkidentiteit
[The Met- brandguide](https://www.metmuseum.org/articles/brand-identity)

<details><summary> Hoe heb ik het toegepast?</summary>
<img width="691" alt="Schermafbeelding 2024-08-25 om 07 48 41" src="https://github.com/user-attachments/assets/342f412e-c0bc-4295-ae9b-7bbe2c16d520">
</details>


