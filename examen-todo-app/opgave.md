# Examen todo app
Je werkt voor ACME corp. ACME corp heeft recent een todo module laten ontwikkelen. Je wordt gevraagd om een DevOps pipeline uit te werken en de todo module te hosten via een Reverse Proxy. Hiervoor zal je op een remote Linux machine werken. Je vindt de gegevens terug hierboven.

Er zijn twee onderdelen: een back-end en een front-end. Er is geen authenticatie.


## API
De API is een NodeJs applicatie die de API host. De API luistert op poort 4000. De API draait in een subfolder /api/. De API draait standaard in-memory. Met andere woorden, de todos worden enkel opgeslagen in geheugen, niet op disk. De back-end kan ook een connectie maken naar een MongoDB databank. Die stel je in met volgende environment variabelen:

```
MONGODB_HOST
MONGODB_DB
MONGODB_USER
MONGODB_PWD 
STORAGE=mongodb
```

## Front-end
De front-end is een HTML5 statische applicatie. Deze pagina's communiceren met de back-end aan de hand van HTTP REST calls. In de front-end interface heb je het overzicht van todos en kan je een todo toevoegen of verwijderen. De front-end interface wordt als statische site gehost.

De hosting gebeurd best met de nginx:1.25 image

## Reverse proxy
Alle onderdelen worden via de reverse proxy naar de host beschikbaar gesteld. De reverse proxy draait op Traefik. Het is jouw taak om de Traefik reverse proxy op te zetten. 

## Database
Voor de database gebruiken we MongoDB. Zorg ervoor dat het bestand `mongo-init.js` uitgevoerd wordt bij het opstarten van de database. Dit zal automatisch een database en user aanmaken met de volgende gegevens:
- database: examen
- gebruikersnaam: examen
- wachtwoord: examenwachtwoord

## Belangrijk alvorens de opdracht te starten:

Maak een commit voor elke opdracht waarvoor je code toevoegt of aanpast en verzorg je commit messages. Neem de nummer van de taak in je commit message mee. 
Je hoeft je commits niet te pushen naar de origin. Je hebt hier geen rechten toe.

## Opdracht:

1. SSH naar je host

2. CD naar de map die is aangemaakt met de oefening. Deze map zal `examen-todo` noemen en staat in je home directory

3. Bouw een container voor de back-end. De back-end draait op NodeJS. Je maakt gebruik van de `node:20-bullseye` base image.

4. Bouw een container voor de front-end. De front-end draait op Nginx. Je maakt gebruik van de `nginx:1.25` base image.

5. Zet Traefik op als reverse proxy in een folder "traefik" in de home directory van je gebruiker". Je maakt gebruik van de `traefik:v3.6.7` image. Expose het traefik dashboard naar het internet op het adres [**{{domain-2}}**](http://{{domain-2}}/).

7. Maak een docker compose file aan voor de todo applicatie. In deze docker compose voeg je services toe voor: api en frontend. Zorg dat de api en front-end beschikbaar zijn op [**{{domain-1}}**](http://{{domain-1}}/).

8. Voer docker compose uit en kijk of je de website kan opstarten.

9. Voeg MongoDB toe aan je netwerk door middel van een docker container. Je maakt gebruik van de `mongo:4.4.6` base image. Zorg ervoor dat alle data van mongodb opgeslagen wordt op de docker volume genaamd mongodb-data.

10. Configureer alle secrets in een .env bestand zoals we in de les gezien hebben.

11. Surf naar de front-end interface van de site: [**{{domain-1}}**](http://{{domain-1}}/) en voeg een todo toe.

12. Configureer de API zodat die deze MongoDB databank gebruikt.

13. Zorg dat de website online blijft, ook na het afsluiten van de SSH-sessie.

-- --
Wanneer je klaar bent, druk je op verbeteren. Je zal dan feedback krijgen indien er nog iets fout is.
