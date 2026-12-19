# Examen blog
De VeggieFanaten willen graag een eigen blog beginnen over hun ervaringen met groenten. Ze zijn naar jou gekomen om dit te realiseren. Je wordt gevraagd om een DevOps pipeline uit te werken en de blog module te hosten via een Reverse Proxy. Hiervoor zal je op een remote Linux machine werken. De gegevens hiervoor vind je hierboven terug.

Er zijn drie onderdelen van deze applicatie: een back-end, een admin pagina en een front-end. Alleen de admin pagina vereist authenticatie.

## Frontend

De frontend is een NodeJS applicatie. Deze zal draaien op poort **4000**. De NodeJS applicatie zal wanneer een pagina wordt opgevraagd de blogs opvragen van de API en dan met de hulp van EJS de pagina renderen op de server en terugsturen. De communicatie tussen de API en deze frontend applicatie gebeuren via REST. Deze applicatie moet natuurlijk weten hoe het de API kan bereiken. Dit doe je met de volgende environment variabelen:

```
API_URL=
```

Deze zal bijvoorbeeld 'http://localhost:8000' zijn als we de applicatie lokaal zouden draaien. 

## API

De API is ook een NodeJS applicatie die de API host. Deze luisterd op poort **8000**. De aPI draait in een subfolder /api/. De API draait standaard in-memory. Met andere woorden, de blog posts worden enkel opgeslagen in geheugen, niet op disk. De back-end kan ook een connectie maken naar een PostgreSQL databank. Die stel je in met de volgende environment variabelen:

```
STORAGE=postgres
POSTGRES_USER=
POSTGRES_PWD=
POSTGRES_HOST=
POSTGRES_DB=
```

## Admin

De admin pagina wordt gebruikt om nieuwe blog posts aan te maken en bestaande te verwijderen. De admin pagina moet je in de subfolder /admin/ draaien. Ook zal er authenticatie op moeten. De VeggieFanaten hebben gevraagd om de volgende gegevens te gebruiken voor het account:
```
gebruikersnaam: bloemkool
wachtwoord: SuperLekkerEten!
```

## Reverse proxy
Alle onderdelen worden via de reverse proxy naar de host beschikbaar gesteld. De reverse proxy draait op Traefik. Het is jouw taak om de Traefik reverse proxy mee op te zetten

## Database
Voor de database gebruiken we PostgreSQL. Zorg ervoor dat het bestand `postgres-init.sql` uitgevoerd wordt bij het opstarten van de database. Dit zal automatisch de tabel aanmaken en enkele posts.

## Belangrijk alvorens de opdracht te starten

Maak een commit voor elke opdracht waarvoor je code toevoegt of aanpast en verzorg je commit messages. Neem de nummer van de taak in je commit message mee. 
Je hoeft je commits niet te pushen naar de origin. Je hebt hier geen rechten toe.

## Opdracht

1. SSH naar je host

2. CD naar de map die is aangemaakt met de oefening. Deze map zal `examen-blog` noemen en staat in je home directory

3. Bouw een container voor de back-end. De back-end draait op NodeJS. Je maakt gebruik van de `node:20-bullseye` base image.

4. Bouw een container voor de front-end. De front-end container draait ook op NodeJS. Ook hier maak je gebruik van de `node:20-bullseye` base 

5. Zet Traefik op als reverse proxy in een folder "traefik" in de home directory van je gebruiker. Je maakt gebruik van de `traefik:v3.6.7` image. Expose het traefik dashboard naar het internet op het adres [**{{domain-2}}**](http://{{domain-2}}/). 

6. Maak een docker compose file aan voor de todo applicatie. In deze docker compose voeg je services toe voor: api en frontend. Zorg dat de api en front-end beschikbaar zijn op [**{{domain-1}}**](http://{{domain-1}}/).

7. Voer docker compose uit en kijk of je de website kan opstarten.

8. Voeg PostgreSQL toe aan je netwerk door middel van een docker container. Je maakt gebruik van de `postgres:12.22` image. Zorg ervoor dat alle data van PostgreSQL opgeslagen wordt op de docker volume genaamd postgres-data

9. Configureer alle secrets in een .env bestand zoals we in de les gezien hebben

10. Voeg de admin interface toe aan jet docker compose bestand. De admin interface draait op Nginx. Je maakt gebruik van de `nginx:1.25` image. Je mag voor dit onderdeel **GEEN** custom image bouwen. Gebruik dus enkel wat je tot je beschikking hebt in je docker compose bestand om dit onderdeel werkende te krijgen.

11. Surf naar de admin interface van de site [**{{domain-1}}/admin**](http://{{domain-1}}/admin) en voeg een nieuwe blog post toe of verwijder hem.

12. Configureer de API zodat die deze PostgreSQL databank gebruikt.

13. Zorg dat de website online blijft, ook na het afsluiten van de SSH-sessie

-- --
Wanneer je klaar bent, druk je op verbeteren. Je zal dan feedback krijgen indien er nog iets fout is. 
