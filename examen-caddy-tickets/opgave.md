# Examen — Halcyon Events gastenlijst

**Halcyon Events** organiseert conferenties en festivals. Aan de ingang staat telkens iemand met
een geprinte gastenlijst en een balpen. Dat loopt elke editie mis: dubbele namen, gasten die al
binnen zijn, en een lijst die na afloop onleesbaar is.

Ze lieten een kleine webapplicatie bouwen waarmee het onthaalteam gasten kan inchecken. De code is
klaar, maar staat nog op de laptop van de ontwikkelaar. Jij zet ze als DevOps engineer online
achter een reverse proxy.

Je werkt hiervoor op een remote Linux machine. De gegevens vind je hierboven terug.

---

## Architectuur

De applicatie bestaat uit drie onderdelen:

| Onderdeel     | Technologie    | Poort |
| ------------- | -------------- | ----- |
| Gastenlijst API | **PHP**      | 9000  |
| Webinterface  | **Caddy**      | 80    |
| Database      | **PostgreSQL** | 5432  |

Traefik beslist op basis van het pad waar een aanvraag naartoe gaat:

```
                        ┌──> /      ──> Caddy ──> statische webinterface
internet ──> Traefik ───┤
                        └──> /api   ──> Caddy ──> PHP ──> PostgreSQL
```

**Let op:** hier gaan *beide* paden naar Caddy. PHP werkt namelijk anders dan NodeJS of Go —
zie hieronder.

---

## Gastenlijst API

De API is geschreven in **PHP** en bestaat uit één bestand: `backend/index.php`.
Alle endpoints draaien onder `/api`:

| Endpoint                     | Methode | Omschrijving                      |
| ---------------------------- | ------- | --------------------------------- |
| `/api/guests`                | GET     | Lijst van alle gasten             |
| `/api/guests`                | POST    | Gast toevoegen                    |
| `/api/guests/{id}/checkin`   | POST    | Gast in- of uitchecken            |
| `/api/guests/{id}`           | DELETE  | Gast verwijderen                  |
| `/api/verify`                | GET     | Toont welke opslag gebruikt wordt |

De API draait standaard **in-memory**. Ze kan ook verbinden met een **PostgreSQL** databank via
deze environment variabelen:

```
STORAGE=postgres
POSTGRES_HOST=
POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PWD=
```

> Je hoeft de PHP code **niet** aan te passen om deze oefening op te lossen.

---

## Hoe PHP anders werkt dan NodeJS of Go

Dit is het belangrijkste nieuwe idee van deze oefening. Lees het rustig.

Een NodeJS of Go applicatie is **zelf een webserver**: ze luistert op een poort en antwoordt
rechtstreeks op HTTP aanvragen.

PHP werkt klassiek anders. De officiële `php:8.3-fpm` image bevat **PHP-FPM** (FastCGI Process
Manager). PHP-FPM spreekt **geen HTTP** — het spreekt het FastCGI protocol. Je kan er dus niet
zomaar met een browser naartoe surfen.

Daarom heb je een webserver nodig die:

1. de HTTP aanvraag ontvangt
2. die vertaalt naar FastCGI
3. doorstuurt naar PHP-FPM op poort **9000**
4. het antwoord terugstuurt naar de bezoeker

In deze oefening is **Caddy** die webserver. Caddy doet hier dus twee dingen: statische bestanden
serveren én PHP-aanvragen doorgeven aan PHP-FPM.

---

## Webinterface — Caddy

De webinterface is een statische website (HTML, JavaScript, Tailwind CSS) in de map `frontend`.

Je gebruikt de `caddy:2.8` image. Caddy configureer je met een bestand dat je zelf aanmaakt:
een **`Caddyfile`**.

<details>
<summary><b>💡 Hint — hoe ziet een Caddyfile met PHP eruit?</b> (klik om te openen)</summary>

Een Caddyfile is opgebouwd uit een adres, gevolgd door directives tussen accolades.
Voor deze oefening heb je er drie nodig: `root`, `php_fastcgi` en `file_server`.

```caddyfile
:80 {
    # Waar de statische bestanden staan (binnen de Caddy container)
    root * /srv

    # Alles onder /api wordt afgehandeld door PHP-FPM.
    # "api" is hier de naam van je PHP service in docker-compose.
    handle /api* {
        root * /app
        rewrite * /index.php
        php_fastcgi api:9000
    }

    # Al de rest: gewone bestanden serveren
    handle {
        file_server
    }
}
```

Twee zaken om te onthouden:

- `php_fastcgi api:9000` stuurt door naar de **PHP-FPM container**, niet naar een map.
- PHP-FPM moet het PHP-bestand zelf ook kunnen lezen. Beide containers hebben dus toegang
  nodig tot `backend/index.php` — denk aan een volume in je docker-compose.

Je plaatst het Caddyfile in de container op `/etc/caddy/Caddyfile`.

</details>

<details>
<summary><b>💡 Hint — mijn /api geeft "File not found" of een lege pagina</b> (klik om te openen)</summary>

Dat betekent bijna altijd dat **PHP-FPM het bestand niet vindt**.

Caddy stuurt een *pad* door naar PHP-FPM, en PHP-FPM zoekt dat bestand op **zijn eigen** schijf.
Als `index.php` in de Caddy container op `/app/index.php` staat maar in de PHP container ergens
anders, dan mislukt dat.

Zorg dus dat `backend/index.php` in **beide** containers op **hetzelfde pad** staat.
Bijvoorbeeld door in je docker-compose bij allebei hetzelfde volume te mounten:

```yaml
volumes:
    - ./backend:/app
```

</details>

---

## Database

Voor de database gebruik je **PostgreSQL** met de image `postgres:16`.

- Alle data moet persistent opgeslagen worden in een named volume `postgres-data`.
- Het bestand `postgres-init.sql` moet uitgevoerd worden bij het opstarten van de database.
  Dit maakt automatisch de tabel `guests` aan en vult ze met enkele gasten.

Lees de documentatie van de PostgreSQL image op Docker Hub: daar staat met welke environment
variabelen je een database, gebruiker en wachtwoord aanmaakt, en in welke map init scripts
terechtkomen.

> **Belangrijk:** de standaard `php:8.3-fpm` image kan **niet** met PostgreSQL praten.
> PHP praat met databanken via *extensies*, en die voor PostgreSQL zit er niet standaard in.
> Je zal dus een eigen image moeten bouwen.

<details>
<summary><b>💡 Hint — PHP zegt "could not find driver" of "Kon niet verbinden met de databank"</b> (klik om te openen)</summary>

Controleer eerst welke database-drivers je container kent:

```bash
docker compose exec api php -m | grep pdo
```

Zie je enkel `pdo_sqlite`, dan ontbreekt de PostgreSQL extensie.

De officiële PHP images bevatten een hulpscript `docker-php-ext-install` om extensies bij te
installeren. Voor PostgreSQL heb je ook een systeembibliotheek nodig (`libpq-dev`):

```dockerfile
FROM php:8.3-fpm

RUN apt-get update \
    && apt-get install -y libpq-dev \
    && docker-php-ext-install pdo_pgsql \
    && rm -rf /var/lib/apt/lists/*
```

Vervang daarna in je docker-compose `image: php:8.3-fpm` door een `build:` van deze map.

</details>

---

## Reverse proxy

De reverse proxy draait op **Traefik**, image `traefik:v3.6.7`.

- De applicatie moet bereikbaar zijn via [**{{domain-1}}**](http://{{domain-1}}/)
- Het Traefik dashboard moet bereikbaar zijn via [**{{domain-2}}**](http://{{domain-2}}/)

Omdat Caddy hier zowel de statische bestanden als `/api` afhandelt, heb je in Traefik maar
**één router** nodig die alles naar Caddy stuurt.

---

## Belangrijk alvorens te starten

Maak een commit voor elke opdracht waarvoor je code toevoegt of aanpast en verzorg je commit
messages. Neem het nummer van de taak mee in je commit message.

Je hoeft je commits niet te pushen naar de origin. Je hebt hier geen rechten toe.

---

## Opdracht

Werk de stappen in volgorde af. **Elke stap die je afwerkt telt mee**, ook als je niet tot het
einde raakt. Zorg dus dat wat je oplevert werkt, voor je aan de volgende stap begint.

### Deel 1 — De webinterface online krijgen

1. SSH naar je host.

2. Ga naar de map `examen-gastenlijst` in je home directory.

3. Maak een `Caddyfile` aan die de statische bestanden uit `frontend` serveert.
   - Gebruik `caddy:2.8` als image

4. Zet **Traefik** op als reverse proxy.
   - Plaats Traefik in een map `traefik` in je home directory
   - Gebruik `traefik:v3.6.7`
   - Expose het dashboard op [**{{domain-2}}**](http://{{domain-2}}/)

5. Maak een `docker-compose.yml` bestand aan met een service voor `web` (Caddy).

6. Zorg dat de website bereikbaar is via [**{{domain-1}}**](http://{{domain-1}}/).
   Je ziet nu de gastenlijst-interface, maar de badge bovenaan meldt dat de API
   onbereikbaar is. Dat is normaal — die bouw je in deel 2.

### Deel 2 — De PHP API koppelen

7. Voeg een service `api` toe aan je docker-compose voor de PHP backend.
   - Vertrek van `php:8.3-fpm`
   - PHP-FPM luistert op poort 9000
   - Je zal hiervoor een **eigen image** moeten bouwen (zie deel 3, stap 13)

8. Breid je `Caddyfile` uit zodat `/api` doorgestuurd wordt naar PHP-FPM.

9. Controleer of de badge bovenaan de webinterface `opslag: memory` toont.
   Voeg daarna via de webinterface een gast toe en check die in.

### Deel 3 — Persistente opslag

10. Voeg **PostgreSQL** toe aan je netwerk.
    - Gebruik `postgres:16`
    - Sla alle data op in het named volume `postgres-data`

11. Zorg dat `postgres-init.sql` uitgevoerd wordt bij het opstarten van de database.

12. Configureer alle secrets in een `.env` bestand, zoals in de les gezien.

13. Bouw een eigen image voor de PHP container zodat PHP met PostgreSQL kan praten.
    De standaard `php:8.3-fpm` image kan dat namelijk **niet** — zie de hint hieronder.

14. Configureer de API zodat die de PostgreSQL databank gebruikt.
    De badge bovenaan de webinterface toont dan `opslag: postgres`, en je ziet de
    gasten uit het init script verschijnen.

15. Zorg dat de website online blijft, ook na het afsluiten van je SSH-sessie.

---

## Bonusopdrachten (optioneel)

Deze stappen zijn **niet verplicht**. Werk ze enkel af als de opdracht hierboven volledig
werkt — een werkende basis is meer waard dan een half afgewerkte bonus.

<details>
<summary><b>Bonus A — Healthcheck op de database</b></summary>

Als de API sneller opstart dan PostgreSQL, kan de eerste verbinding mislukken.

Voeg een `healthcheck` toe aan je PostgreSQL service (kijk naar het commando `pg_isready`)
en laat de API daar met `depends_on` + `condition: service_healthy` op wachten.

</details>

<details>
<summary><b>Bonus B — Automatische herstart</b></summary>

Zorg dat al je containers automatisch opnieuw opstarten als de server herstart,
met de juiste `restart` policy in je docker-compose bestand.

Test het met `sudo reboot` en kijk of de site vanzelf terugkomt.

</details>

---

Wanneer je klaar bent, druk je op **verbeter oefening**.
Je zal feedback krijgen indien er nog fouten zijn.
