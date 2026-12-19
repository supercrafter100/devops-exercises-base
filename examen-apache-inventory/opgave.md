# Examen — Northwind Hardware magazijnbeheer

**Northwind Hardware NV** is een groothandel in bevestigingsmateriaal met een magazijn in Genk.
Tot vandaag houdt de magazijnchef de voorraad bij in een Excel-bestand op een USB-stick. Dat is
één keer te vaak misgelopen.

Een externe ontwikkelaar heeft daarom een kleine magazijnapplicatie geschreven. De code is af,
maar niemand bij Northwind weet hoe je die deployt. Jij bent ingehuurd als DevOps engineer om de
applicatie **containerized** en **reproduceerbaar** online te zetten achter een reverse proxy.

Je werkt hiervoor op een remote Linux machine. De gegevens vind je hierboven terug.

---

## Architectuur

De applicatie bestaat uit drie onderdelen:

| Onderdeel     | Technologie   | Poort |
| ------------- | ------------- | ----- |
| Inventory API | **Go**        | 4000  |
| Webinterface  | **Apache2**   | 80    |
| Database      | **MariaDB**   | 3306  |

Alles wordt naar buiten gebracht via een **Traefik** reverse proxy. Traefik beslist op basis van
het pad waar een aanvraag naartoe gaat:

```
                        ┌──> /      ──> Apache2 ──> statische webinterface
internet ──> Traefik ───┤
                        └──> /api   ──> Go API   ──> MariaDB
```

Apache2 hoeft dus **niets door te sturen**: het serveert enkel de statische bestanden.
Het routeren van `/api` is de taak van Traefik.

---

## Inventory API

De API is geschreven in **Go** en luistert op poort **4000**.
Alle endpoints draaien onder `/api`:

| Endpoint            | Methode | Omschrijving                        |
| ------------------- | ------- | ----------------------------------- |
| `/api/parts`        | GET     | Lijst van alle onderdelen           |
| `/api/parts`        | POST    | Nieuw onderdeel toevoegen           |
| `/api/parts/{id}`   | DELETE  | Onderdeel verwijderen               |
| `/api/verify`       | GET     | Toont welke opslag gebruikt wordt   |

De API draait standaard **in-memory**: de voorraad staat enkel in het geheugen en is weg bij een
herstart. De API kan ook verbinden met een **MariaDB** databank. Dat stel je in met deze
environment variabelen:

```
STORAGE=mysql
MYSQL_HOST=
MYSQL_DB=
MYSQL_USER=
MYSQL_PWD=
```

> Je hoeft de Go code **niet** aan te passen om deze oefening op te lossen.

---

## Webinterface

De webinterface is een statische website (HTML, JavaScript, Tailwind CSS) in de map `frontend`.
Ze praat met de API via HTTP REST calls en verwacht de API op `/api` **op dezelfde origin**.

De webinterface wordt gehost met **Apache2**. Je gebruikt de `httpd:2.4` image.

Apache2 heeft hier maar één taak: de statische bestanden serveren. Je hoeft **geen enkele
Apache configuratie aan te passen** — je moet de bestanden enkel op de juiste plaats in de image
zetten.

<details>
<summary><b>💡 Hint — waar moeten de bestanden staan?</b> (klik om te openen)</summary>

De `httpd:2.4` image serveert standaard alles wat in deze map staat:

```
/usr/local/apache2/htdocs/
```

Je Dockerfile is dus heel kort — kopieer de inhoud van `frontend` naar die map:

```dockerfile
FROM httpd:2.4
COPY frontend/ /usr/local/apache2/htdocs/
```

Meer is niet nodig. Apache luistert standaard al op poort 80.

</details>

---

## Database

Voor de database gebruik je **MariaDB** met de image `mariadb:11.4`.

- Alle data moet persistent opgeslagen worden in een named volume `mariadb-data`.
- Het bestand `mysql-init.sql` moet uitgevoerd worden bij het opstarten van de database.
  Dit maakt automatisch de tabel `parts` aan en vult ze met enkele onderdelen.

Lees de documentatie van de MariaDB image op Docker Hub: daar vind je met welke environment
variabelen je een database, gebruiker en wachtwoord aanmaakt, en in welke map init scripts
terechtkomen.

---

## Reverse proxy

De reverse proxy draait op **Traefik**, image `traefik:v3.6.7`.

- De applicatie moet bereikbaar zijn via [**{{domain-1}}**](http://{{domain-1}}/)
- Het Traefik dashboard moet bereikbaar zijn via [**{{domain-2}}**](http://{{domain-2}}/)

Op **hetzelfde domein** ({{domain-1}}) moeten twee containers bediend worden:

- alles onder `/api` gaat naar de **Go API**
- al de rest gaat naar **Apache2**

Je hebt dus twee Traefik routers nodig die naar hetzelfde domein luisteren, maar met een
verschillende regel.

---

## De Go container bouwen

Go is een **gecompileerde** taal. Dat werkt anders dan NodeJS: je installeert geen dependencies
die je daarna interpreteert, maar je bouwt één uitvoerbaar bestand (een binary).

Je gebruikt de `golang:1.23` image om te bouwen.

<details>
<summary><b>💡 Hint — hoe ziet een Dockerfile voor Go eruit?</b> (klik om te openen)</summary>

De eenvoudigste versie compileert en start de applicatie in dezelfde image:

```dockerfile
FROM golang:1.23

WORKDIR /app

# Eerst de dependency-bestanden kopiëren en downloaden.
# Zo hoeft Docker dit niet opnieuw te doen als enkel je code wijzigt.
COPY go.mod go.sum ./
RUN go mod download

# Daarna de rest van de broncode
COPY . .

# Compileer naar een binary met de naam "server"
RUN go build -o server .

EXPOSE 4000
CMD ["./server"]
```

**Let op:** `go build` maakt een bestand aan, `CMD` start dat bestand. Dat zijn twee aparte
stappen — een veelgemaakte fout is `CMD ["go", "run", "."]` gebruiken, wat werkt maar traag is
en de Go compiler in je productie-image nodig heeft.

Zie ook de **bonusopdracht** onderaan voor een efficiëntere variant.

</details>

---

## Belangrijk alvorens te starten

Maak een commit voor elke opdracht waarvoor je code toevoegt of aanpast en verzorg je commit
messages. Neem het nummer van de taak mee in je commit message.

Je hoeft je commits niet te pushen naar de origin. Je hebt hier geen rechten toe.

---

## Opdracht

Werk de stappen in volgorde af. **Elke stap die je afwerkt telt mee**, ook als je niet tot het
einde raakt. Zorg dus dat wat je oplevert werkt, voor je aan de volgende stap begint.

### Deel 1 — De applicatie draaiend krijgen

1. SSH naar je host.

2. Ga naar de map `examen-inventory` in je home directory.

3. Bouw een container voor de **Inventory API**.
   - Gebruik `golang:1.23` als base image
   - De API draait op poort 4000

4. Bouw een container voor de **webinterface**.
   - Gebruik `httpd:2.4` als base image
   - De statische bestanden staan in de map `frontend`

5. Zet **Traefik** op als reverse proxy.
   - Plaats Traefik in een map `traefik` in je home directory
   - Gebruik `traefik:v3.6.7`
   - Expose het dashboard op [**{{domain-2}}**](http://{{domain-2}}/)

6. Maak een `docker-compose.yml` bestand aan voor de applicatie met services voor:
   - `api`
   - `web`

7. Zorg dat de website bereikbaar is via [**{{domain-1}}**](http://{{domain-1}}/).

8. Start de applicatie met Docker Compose en controleer of de webinterface opent.

### Deel 2 — De API bereikbaar maken

9. Zorg dat Traefik alle aanvragen naar `/api` doorstuurt naar de Go container,
   en al de rest naar Apache2.
   Controleer daarna of de badge bovenaan de webinterface `opslag: memory` toont —
   dan bereikt de webinterface de API.

10. Voeg via de webinterface een onderdeel toe en verwijder het weer.

### Deel 3 — Persistente opslag

11. Voeg **MariaDB** toe aan je netwerk.
    - Gebruik `mariadb:11.4`
    - Sla alle data op in het named volume `mariadb-data`

12. Zorg dat `mysql-init.sql` uitgevoerd wordt bij het opstarten van de database.

13. Configureer alle secrets in een `.env` bestand, zoals in de les gezien.

14. Configureer de API zodat die de MariaDB databank gebruikt.
    De badge bovenaan de webinterface toont dan `opslag: mysql`.

15. Zorg dat de website online blijft, ook na het afsluiten van je SSH-sessie.

---

## Bonusopdrachten (optioneel)

Deze stappen zijn **niet verplicht**. Werk ze enkel af als de opdracht hierboven volledig
werkt — een werkende basis is meer waard dan een half afgewerkte bonus.

<details>
<summary><b>Bonus A — Multi-stage build voor de Go container</b></summary>

De image uit de hint hierboven is ruim **800 MB**, want de volledige Go compiler zit erin
terwijl je die na het bouwen niet meer nodig hebt.

Met een **multi-stage build** compileer je in de ene image en kopieer je enkel de binary naar een
kleine tweede image. Het resultaat is een image van enkele tientallen MB.

Zoek op wat `FROM ... AS builder` en `COPY --from=builder` doen, en herschrijf je Dockerfile.
Gebruik `debian:bookworm-slim` als tweede image.

Vergelijk daarna de grootte met `docker images`.

</details>

<details>
<summary><b>Bonus B — Healthcheck op de database</b></summary>

Als de API sneller opstart dan MariaDB, kan de eerste verbinding mislukken.

Voeg een `healthcheck` toe aan je MariaDB service en laat de API daar met
`depends_on` + `condition: service_healthy` op wachten.

</details>

<details>
<summary><b>Bonus C — Gzip compressie via Traefik</b></summary>

Traefik kan antwoorden comprimeren voor ze naar de bezoeker gaan. Dat gebeurt met een
**middleware** — je hoeft hiervoor niets aan Apache2 te wijzigen.

Zoek in de Traefik documentatie op wat de `compress` middleware doet, voeg ze toe aan je
webinterface-router, en controleer het resultaat met:

```bash
curl -s -I -H "Accept-Encoding: gzip" http://{{domain-1}}/
```

Je zou een `Content-Encoding: gzip` header moeten zien.

</details>

---

Wanneer je klaar bent, druk je op **verbeter oefening**.
Je zal feedback krijgen indien er nog fouten zijn.
