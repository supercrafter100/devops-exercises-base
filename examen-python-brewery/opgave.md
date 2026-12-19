# Examen — Solstice Brewing Co. brouwsels

**Solstice Brewing Co.** is een stadsbrouwerij die tien verschillende bieren tegelijk in productie
heeft. Welke batch in welke fase zit, staat vandaag met stift op een whiteboard in de brouwzaal.
Bij de laatste verhuis is dat whiteboard schoongeveegd. Niemand wist nog wat er in tank 4 zat.

Er is een kleine webapplicatie gebouwd om de batches op te volgen. Beide onderdelen zijn in
**Python** geschreven. Jij zet ze als DevOps engineer online achter een reverse proxy.

Je werkt hiervoor op een remote Linux machine. De gegevens vind je hierboven terug.

---

## Architectuur

Deze applicatie is volledig in Python geschreven — er is dus **geen** statische website zoals in
de vorige oefeningen. De webinterface is zelf een Python applicatie die de pagina's op de server
opbouwt en als kant-en-klare HTML doorstuurt.

| Onderdeel    | Technologie      | Poort |
| ------------ | ---------------- | ----- |
| Batch API    | **Python/Flask** | 8000  |
| Webinterface | **Python/Flask** | 3000  |
| Database     | **MongoDB**      | 27017 |

```
                        ┌──> /      ──> Webinterface ──┐
internet ──> Traefik ───┤                              │ (REST)
                        └──> /api   ──> Batch API   <──┘
                                             │
                                             └──> MongoDB
```

De webinterface praat dus **zelf** met de API — niet via de browser van de bezoeker. Ze moet
daarom weten waar de API te vinden is.

---

## Batch API

De API is een **Flask** applicatie en luistert op poort **8000**.
Alle endpoints draaien onder `/api`:

| Endpoint                    | Methode | Omschrijving                      |
| --------------------------- | ------- | --------------------------------- |
| `/api/batches`              | GET     | Lijst van alle brouwsels          |
| `/api/batches`              | POST    | Brouwsel toevoegen                |
| `/api/batches/{id}/stage`   | POST    | Fase van een brouwsel wijzigen    |
| `/api/batches/{id}`         | DELETE  | Brouwsel verwijderen              |
| `/api/verify`               | GET     | Toont welke opslag gebruikt wordt |

De API draait standaard **in-memory**. Ze kan ook verbinden met **MongoDB** via deze
environment variabelen:

```
STORAGE=mongodb
MONGODB_HOST=
MONGODB_DB=
MONGODB_USER=
MONGODB_PWD=
```

De Python dependencies staan in `backend/requirements.txt`.

---

## Webinterface

De webinterface is ook een **Flask** applicatie en luistert op poort **3000**.
Ze rendert de pagina's op de server met Jinja2 templates en haalt de data op bij de API.

Ze moet weten hoe ze de API kan bereiken. Dat stel je in met:

```
API_URL=
```

Dat is bijvoorbeeld `http://api:8000` als je API-service `api` heet in je docker-compose bestand.

Staat deze variabele verkeerd, dan toont de webinterface bovenaan **"API onbereikbaar"**.
Dat is dus meteen je controle of de koppeling werkt.

De Python dependencies staan in `frontend/requirements.txt`.

> Je hoeft de Python code **niet** aan te passen om deze oefening op te lossen.

---

## De Python containers bouwen

Python is een **geïnterpreteerde** taal, net als NodeJS: je compileert niets, maar je moet wel
eerst de dependencies installeren.

Je gebruikt de `python:3.12-slim` image voor **beide** containers.

De dependencies installeer je met:

```
pip install -r requirements.txt
```

<details>
<summary><b>💡 Hint — hoe ziet een Dockerfile voor Python eruit?</b> (klik om te openen)</summary>

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Eerst enkel requirements.txt kopiëren en installeren.
# Zo hoeft Docker dit niet opnieuw te doen als enkel je code wijzigt.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Daarna de rest van de broncode
COPY . .

EXPOSE 8000
CMD ["python", "app.py"]
```

Let op: de twee containers hebben elk een **andere** poort en een **eigen** requirements.txt.
Je maakt dus twee Dockerfiles — één in `backend`, één in `frontend`.

</details>

---

## Database

Voor de database gebruik je **MongoDB** met de image `mongo:4.4`.

- Alle data moet persistent opgeslagen worden in een named volume `mongodb-data`.
- Het bestand `mongo-init.js` moet uitgevoerd worden bij het opstarten van de database.
  Dit maakt automatisch de database, een gebruiker en enkele brouwsels aan:

```
database:      brewery
gebruikersnaam: brewery
wachtwoord:     SolsticeBrouwt2026!
```

Lees de documentatie van de MongoDB image op Docker Hub: daar staat in welke map init scripts
terechtkomen en welke environment variabelen je nodig hebt.

---

## Reverse proxy

De reverse proxy draait op **Traefik**, image `traefik:v3.6.7`.

- De applicatie moet bereikbaar zijn via [**{{domain-1}}**](http://{{domain-1}}/)
- Het Traefik dashboard moet bereikbaar zijn via [**{{domain-2}}**](http://{{domain-2}}/)

Op **hetzelfde domein** ({{domain-1}}) moeten twee containers bediend worden:
alles onder `/api` gaat naar de Batch API, al de rest naar de webinterface.

---

## Belangrijk alvorens te starten

Maak een commit voor elke opdracht waarvoor je code toevoegt of aanpast en verzorg je commit
messages. Neem het nummer van de taak mee in je commit message.

Je hoeft je commits niet te pushen naar de origin. Je hebt hier geen rechten toe.

---

## Opdracht

Werk de stappen in volgorde af. **Elke stap die je afwerkt telt mee**, ook als je niet tot het
einde raakt. Zorg dus dat wat je oplevert werkt, voor je aan de volgende stap begint.

### Deel 1 — De twee Python containers bouwen

1. SSH naar je host.

2. Ga naar de map `examen-brouwerij` in je home directory.

3. Bouw een container voor de **Batch API**.
   - Gebruik `python:3.12-slim` als base image
   - De API draait op poort 8000

4. Bouw een container voor de **webinterface**.
   - Gebruik `python:3.12-slim` als base image
   - De webinterface draait op poort 3000

5. Zet **Traefik** op als reverse proxy.
   - Plaats Traefik in een map `traefik` in je home directory
   - Gebruik `traefik:v3.6.7`
   - Expose het dashboard op [**{{domain-2}}**](http://{{domain-2}}/)

6. Maak een `docker-compose.yml` bestand aan met services voor:
   - `api`
   - `web`

### Deel 2 — De onderdelen koppelen

7. Zorg dat de webinterface bereikbaar is via [**{{domain-1}}**](http://{{domain-1}}/),
   en dat `/api` naar de Batch API gaat.

8. Configureer `API_URL` zodat de webinterface de API kan bereiken.
   Bovenaan de pagina mag **niet** langer "API onbereikbaar" staan.

9. Voeg via de webinterface een brouwsel toe, wijzig de fase en verwijder het weer.

### Deel 3 — Persistente opslag

10. Voeg **MongoDB** toe aan je netwerk.
    - Gebruik `mongo:4`
    - Sla alle data op in het named volume `mongodb-data`

11. Zorg dat `mongo-init.js` uitgevoerd wordt bij het opstarten van de database.

12. Configureer alle secrets in een `.env` bestand, zoals in de les gezien.

13. Configureer de API zodat die de MongoDB databank gebruikt.
    De badge bovenaan toont dan `opslag: mongodb`, en je ziet de brouwsels uit
    het init script verschijnen.

14. Zorg dat de website online blijft, ook na het afsluiten van je SSH-sessie.

---

## Bonusopdrachten (optioneel)

Deze stappen zijn **niet verplicht**. Werk ze enkel af als de opdracht hierboven volledig
werkt — een werkende basis is meer waard dan een half afgewerkte bonus.

<details>
<summary><b>Bonus A — Draaien met een echte webserver</b></summary>

Flask waarschuwt bij het opstarten: *"This is a development server. Do not use it in a
production deployment."*

Zoek op wat **Gunicorn** is, voeg het toe aan `requirements.txt`, en start beide applicaties
ermee in plaats van met `python app.py`.

Tip: Gunicorn heeft de naam van je Python bestand en de Flask variabele nodig,
bijvoorbeeld `app:app`.

</details>

<details>
<summary><b>Bonus B — Healthcheck op de database</b></summary>

Als de API sneller opstart dan MongoDB, kan de eerste verbinding mislukken.

Voeg een `healthcheck` toe aan je MongoDB service en laat de API daar met
`depends_on` + `condition: service_healthy` op wachten.

</details>

<details>
<summary><b>Bonus C — Kleinere images</b></summary>

Vergelijk `python:3.12-slim` met de gewone `python:3.12` image via `docker images`.

Voeg daarna een `.dockerignore` bestand toe zodat mappen als `__pycache__` niet
mee in je image terechtkomen.

</details>

---

Wanneer je klaar bent, druk je op **verbeter oefening**.
Je zal feedback krijgen indien er nog fouten zijn.
