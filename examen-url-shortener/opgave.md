# Examen URL shortener

ACME Marketing wil een eigen URL shortener bouwen om marketingcampagnes te kunnen opvolgen.
De applicatie is reeds ontwikkeld door het development team.

Het is jouw taak om deze applicatie correct te deployen via Docker en beschikbaar te maken via een reverse proxy.
Je werkt hiervoor op een remote Linux machine.

---

## Architectuur

De applicatie bestaat uit twee onderdelen:
- Back-end API
- Front-end webinterface
Daarnaast wordt Redis gebruikt voor het opslaan van verkorte URLs.
Alle onderdelen moeten bereikbaar zijn via een reverse proxy.

---

## Backend API

De API is een NodeJS applicatie en luistert op poort **4000**.
Alle API endpoints zijn beschikbaar onder `/api`

De API kan werken in twee modi:

- in-memory (standaard)
- Redis storage

Om Redis te activeren moeten volgende environment variabelen ingesteld worden:

```
STORAGE=redis
REDIS_HOST=
REDIS_PORT=6379
```

---

## Front-end

De front-end is een statische website gebouwd met HTML, JavaScript en Tailwind CSS.
De front-end communiceert met de API via HTTP REST calls.
De front-end verwacht dat de API bereikbaar is via `/api`

De front-end bevat een interface om:
- een lange URL in te geven
- een verkorte URL aan te maken
- de verkorte URL te testen

De front-end moet gehost worden met Nginx.

---

## Database

Voor de database gebruiken we **Redis**.

Redis is een key-value datastore.

Je maakt gebruik van de `redis:7` image.

Zorg ervoor dat alle Redis data persistent opgeslagen wordt in een Docker volume genaamd `redis-data`

---

## Reverse proxy

Alle onderdelen worden beschikbaar gemaakt via een reverse proxy.
De reverse proxy draait op **Traefik**.
Je maakt gebruik van `traefik:v3.6.7` als image

Het Traefik dashboard moet publiek toegankelijk zijn via: [**{{domain-2}}**](http://{{domain-2}}/)

---

## Belangrijk alvorens te starten

- Maak een commit voor elke opdracht waarvoor je code toevoegt of aanpast.
- Gebruik duidelijke commit messages en vermeld telkens het nummer van de taak.

Je hoeft je commits niet te pushen naar de origin.

---

## Opdracht

1. SSH naar je host
2. Ga naar de map `examen-url-shortener` in je home directory
3. Bouw een container voor de back-end  
   - Gebruik `node:20-bullseye` als base image  
   - De API draait op poort 4000  
4. Bouw een container voor de front-end  
   - Gebruik `nginx:1.25` als base image  
   - De front-end is een statische website  
5. Zet Traefik op als reverse proxy  
   - Plaats Traefik in een map `traefik` in je home directory  
   - Gebruik `traefik:v3.6.7`  
   - Expose het dashboard op [**{{domain-2}}**](http://{{domain-2}}/)  
6. Maak een docker compose bestand aan voor de applicatie  
   Voeg services toe voor:
   - api
   - frontend
7. Zorg ervoor dat de website bereikbaar is via: [**{{domain-1}}**](http://{{domain-1}}/)
8. Start de applicatie met Docker Compose en controleer of de website werkt
9. Voeg Redis toe aan je netwerk via een Docker container  
   - Gebruik `redis:7`  
   - Gebruik een named volume `redis-data`
10. Configureer alle secrets in een `.env` bestand
11. Configureer de API zodat deze Redis gebruikt als storage
12. Test de applicatie via de webinterface. Maak een verkorte URL aan en test of de redirect werkt
13. Zorg dat de website online blijft, ook na het afsluiten van de SSH-sessie

---

Wanneer je klaar bent, druk je op **verbeter oefening**.
Je zal feedback krijgen indien er nog fouten zijn.
