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

***

### Web3Forms API
Naast The Met API heb ik ook de Web3Forms API onderzocht voor het implementeren van een e-mailformulier op de detailpagina van de website. Met Web3Forms kan je formuliergegevens verzenden zonder dat je een eigen backend hoeft te bouwen.

Hoe werkt het?
- Het e-mailformulier maakt gebruik van een POST verzoek om de ingevoerde gegevens naar de Web3Forms API te sturen.
<img width="400" alt="Schermafbeelding 2024-08-26 om 02 07 18" src="https://github.com/user-attachments/assets/8d9e675e-4bf3-433b-8be1-d546a5c839f2">

- Je krijgt een access key voor authenticatie en specifieke informatie
<img width="400" alt="Schermafbeelding 2024-08-26 om 02 08 06" src="https://github.com/user-attachments/assets/a2ef1f97-c5f1-42fb-8a00-6abe5aa42568">

- Het formulier werkt zonder JS 

***

## Styleguide en merkidentiteit
[The Met- brandguide](https://www.metmuseum.org/articles/brand-identity)

<details><summary> Hoe heb ik het toegepast?</summary>
<img width="691" alt="Schermafbeelding 2024-08-25 om 07 48 41" src="https://github.com/user-attachments/assets/342f412e-c0bc-4295-ae9b-7bbe2c16d520">
</details>


