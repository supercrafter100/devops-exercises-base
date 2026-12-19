# Examen — Meridian Freight statusbord

**Meridian Freight** is een transportbedrijf dat vracht verscheept tussen Antwerpen, Rotterdam en
Hamburg. Klanten bellen de hele dag met dezelfde vraag: *"waar zit mijn zending?"*

Om die telefoons te verminderen liet Meridian een statusbord bouwen: een klein overzicht waarop
het planningsteam de status van elke zending kan bijhouden. De ontwikkelaar heeft de applicatie
in **Rust** geschreven en is daarna aan een ander project begonnen.

Jij zet de applicatie als DevOps engineer online achter een reverse proxy.
Je werkt hiervoor op een remote Linux machine. De gegevens vind je hierboven terug.

---

## Architectuur

De applicatie bestaat uit drie onderdelen:

| Onderdeel  | Technologie | Poort |
| ---------- | ----------- | ----- |
| Status API | **Rust**    | 4000  |
| Statusbord | **Nginx**   | 80    |
| Database   | **Redis**   | 6379  |

Traefik beslist op basis van het pad waar een aanvraag naartoe gaat:

```
                        ┌──> /      ──> Nginx    ──> statisch statusbord
internet ──> Traefik ───┤
                        └──> /api   ──> Rust API ──> Redis
```

---

## Status API

De API is geschreven in **Rust** en luistert op poort **4000**.
Alle endpoints draaien onder `/api`:

| Endpoint                | Methode | Omschrijving                      |
| ----------------------- | ------- | --------------------------------- |
| `/api/shipments`        | GET     | Lijst van alle zendingen          |
| `/api/shipments`        | POST    | Zending registreren               |
| `/api/shipments/{id}`   | DELETE  | Zending verwijderen               |
| `/api/verify`           | GET     | Toont welke opslag gebruikt wordt |

De API draait standaard **in-memory**: alles staat in het geheugen en is weg bij een herstart.
Ze kan ook verbinden met **Redis** via deze environment variabelen:

```
STORAGE=redis
REDIS_HOST=
REDIS_PORT=6379
```

> Je hoeft de Rust code **niet** aan te passen om deze oefening op te lossen.

---

## Statusbord

Het statusbord is een statische website (HTML, JavaScript, Tailwind CSS) in de map `frontend`.
Ze praat met de API via HTTP REST calls en verwacht de API op `/api` op dezelfde origin.

Het statusbord wordt gehost met **Nginx**, image `nginx:1.25`. Nginx hoeft niets door te sturen:
het serveert enkel de statische bestanden. Het routeren van `/api` is de taak van Traefik.

De standaard map voor statische bestanden in de Nginx image is `/usr/share/nginx/html`.

---

## De Rust container bouwen

Rust is, net als Go, een **gecompileerde** taal: je bouwt eerst een uitvoerbaar bestand (een
binary) en daarna start je dat bestand.

Rust gebruikt **Cargo** als build tool. De belangrijkste commando's:

- `cargo build --release` — compileert een geoptimaliseerde binary
- de binary komt terecht in `target/release/server`

Je gebruikt de `rust:1.83` image om te bouwen.

> **Let op:** de eerste build duurt enkele minuten. Rust compileert alle dependencies mee.
> Dat is normaal — ga ondertussen verder met een ander onderdeel.

<details>
<summary><b>💡 Hint — hoe ziet een Dockerfile voor Rust eruit?</b> (klik om te openen)</summary>

De eenvoudigste versie compileert en start in dezelfde image:

```dockerfile
FROM rust:1.83

WORKDIR /app

# De volledige broncode kopiëren
COPY . .

# Compileer een geoptimaliseerde binary
RUN cargo build --release

EXPOSE 4000
CMD ["./target/release/server"]
```

**Let op:** `cargo build` maakt een bestand aan, `CMD` start dat bestand. Dat zijn twee aparte
stappen. Gebruik dus niet `CMD ["cargo", "run"]` — dat werkt wel, maar het compileert opnieuw
bij elke start en heeft de volledige Rust toolchain nodig.

Zie ook de **bonusopdracht** onderaan voor een veel kleinere variant.

</details>

---

## Database

Voor de database gebruik je **Redis** met de image `redis:7`.

Redis is een key-value datastore: hij bewaart data in het geheugen en schrijft periodiek naar
disk. Alle data moet persistent opgeslagen worden in een named volume `redis-data`, gekoppeld
aan de datamap van Redis (`/data`).

---

## Reverse proxy

De reverse proxy draait op **Traefik**, image `traefik:v3.6.7`.

- De applicatie moet bereikbaar zijn via [**{{domain-1}}**](http://{{domain-1}}/)
- Het Traefik dashboard moet bereikbaar zijn via [**{{domain-2}}**](http://{{domain-2}}/)

Op **hetzelfde domein** ({{domain-1}}) moeten twee containers bediend worden:
alles onder `/api` gaat naar de Rust API, al de rest naar Nginx.

---

## Belangrijk alvorens te starten

Maak een commit voor elke opdracht waarvoor je code toevoegt of aanpast en verzorg je commit
messages. Neem het nummer van de taak mee in je commit message.

Je hoeft je commits niet te pushen naar de origin. Je hebt hier geen rechten toe.

---

## Opdracht

Werk de stappen in volgorde af. **Elke stap die je afwerkt telt mee**, ook als je niet tot het
einde raakt. Zorg dus dat wat je oplevert werkt, voor je aan de volgende stap begint.

### Deel 1 — Het statusbord online krijgen

1. SSH naar je host.

2. Ga naar de map `examen-statusbord` in je home directory.

3. Bouw een container voor het **statusbord**.
   - Gebruik `nginx:1.25` als base image
   - De statische bestanden staan in de map `frontend`

4. Zet **Traefik** op als reverse proxy.
   - Plaats Traefik in een map `traefik` in je home directory
   - Gebruik `traefik:v3.6.7`
   - Expose het dashboard op [**{{domain-2}}**](http://{{domain-2}}/)

5. Maak een `docker-compose.yml` bestand aan met een service voor `web`.

6. Zorg dat het statusbord bereikbaar is via [**{{domain-1}}**](http://{{domain-1}}/).
   De badge bovenaan meldt nu nog dat de API onbereikbaar is — dat is normaal.

### Deel 2 — De Rust API bouwen en koppelen

7. Bouw een container voor de **Status API**.
   - Gebruik `rust:1.83` als base image
   - De API draait op poort 4000

8. Voeg de API toe aan je `docker-compose.yml` als service `api`.

9. Zorg dat Traefik alle aanvragen naar `/api` doorstuurt naar de Rust container,
   en al de rest naar Nginx.

10. Controleer of de badge bovenaan het statusbord `opslag: memory` toont.
    Registreer daarna via het statusbord een zending en verwijder ze weer.

### Deel 3 — Persistente opslag

11. Voeg **Redis** toe aan je netwerk.
    - Gebruik `redis:7`
    - Sla alle data op in het named volume `redis-data`, gekoppeld aan `/data`

12. Configureer alle secrets en instellingen in een `.env` bestand, zoals in de les gezien.

13. Configureer de API zodat die Redis gebruikt.
    De badge bovenaan het statusbord toont dan `opslag: redis`.

14. Test of de data blijft bestaan: registreer een zending, herstart de API container met
    `docker compose restart api`, en kijk of de zending er nog staat.

15. Zorg dat het statusbord online blijft, ook na het afsluiten van je SSH-sessie.

---

## Bonusopdrachten (optioneel)

Deze stappen zijn **niet verplicht**. Werk ze enkel af als de opdracht hierboven volledig
werkt — een werkende basis is meer waard dan een half afgewerkte bonus.

<details>
<summary><b>Bonus A — Multi-stage build voor de Rust container</b></summary>

De image uit de hint hierboven is meer dan **1 GB**, want de volledige Rust toolchain zit erin
terwijl je die na het bouwen niet meer nodig hebt.

Met een **multi-stage build** compileer je in de ene image en kopieer je enkel de binary naar een
kleine tweede image:

```dockerfile
FROM rust:1.83 AS builder
...

FROM debian:bookworm-slim
COPY --from=builder /app/target/release/server /usr/local/bin/server
```

Werk dit uit en vergelijk daarna de grootte met `docker images`.

</details>

<details>
<summary><b>Bonus B — Redis persistentie controleren</b></summary>

Redis schrijft standaard periodiek een snapshot naar disk.

Zoek op wat het `save` commando doet, en configureer Redis zodat er een snapshot geschreven
wordt na 60 seconden als er minstens 1 wijziging was.

Controleer je instelling met:

```bash
docker exec <container> redis-cli CONFIG GET save
```

</details>

<details>
<summary><b>Bonus C — Automatische herstart</b></summary>

Zorg dat al je containers automatisch opnieuw opstarten als de server herstart,
met de juiste `restart` policy in je docker-compose bestand.

</details>

---

Wanneer je klaar bent, druk je op **verbeter oefening**.
Je zal feedback krijgen indien er nog fouten zijn.
