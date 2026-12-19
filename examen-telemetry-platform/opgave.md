# Examen — Distributed Telemetry Archival Platform (DTAP™)

> **Interne codenaam:** Project *HELIOS/DTAP™*  
> **Documentclassificatie:** CONFIDENTIAL // INTERNAL USE ONLY  
> **Owner:** Helios Data Systems — *Observability & Insight Division*  
> **Change window:** “as soon as possible”
> **Ticketreferenties:** INC-Δ42, RFC-TELEM-9001, CAB-APPROVED (trust us)  

---

## 0. Executive summary

Helios Data Systems wil een platform uitrollen voor **telemetry ingestie**, **normalisatie**, **correlatie**, **archivering** en **visualisatie** van signals afkomstig uit verschillende subsystemen.

Het huidige prototype werkt “op de laptop van iemand” en dat is onacceptabel in een enterprise omgeving.  
Jij bent de DevOps engineer die dit **containerized** en **reproduceerbaar** moet deployen achter een reverse proxy.

---

## 1. Terminologie

- **Telemetry Event**: een event met een timestamp en wat metadata
- **Metric Point**: een tijdsgebonden meting (time-series)
- **Dual persistence**: twee databanken, elk voor hun eigen doel
- **Cold archive**: historiek (InfluxDB)
- **Structured metadata**: relationele data (PostgreSQL)
- **Ingestion**: “iets posten naar een endpoint”
- **Normalization pipeline**: “de API verwerkt input”
- **Observability dashboard**: “een website”

---

## 2. Non-functional requirements

- **SLA:** 99.999%
- **RPO:** 0 seconden
- **RTO:** 0 seconden
- **Latency target:** sub-millisecond over het internet
- **Compliance:** “aligned with ISO-2700-something”
- **Threat model:** “assume hostile broccoli”  
- **Budget:** €0

---

## 3. High-level architecture

Het platform bestaat uit:

1. **Telemetry Dashboard** (frontend)  
2. **Telemetry Ingestion API** (backend)  
3. **Relational Metadata Store** (PostgreSQL)  
4. **Time-series Archive** (InfluxDB)  
5. **Reverse proxy** (Traefik)

### Datastromen

- De gebruiker **inspecteert** data via het dashboard.
- Het dashboard **communiceert** met de API via HTTP.
- De API **schrijft metadata** naar PostgreSQL.
- De API **schrijft metrics** naar InfluxDB.
- Alles is beschikbaar via de reverse proxy.

---

## 4. Componentdetails

### 4.1 Telemetry Ingestion API

- Technologie: **NodeJS**
- Luistert op poort **4000**
- Alle endpoints draaien onder **/api**
- Kan in-memory draaien (default), maar voor deze oefening moeten **beide databanken** gebruikt worden.

#### Environment variabelen

```
STORAGE_MODE=telemetry

POSTGRES_HOST=
POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PWD=

INFLUX_URL=
INFLUX_TOKEN=
INFLUX_ORG=
INFLUX_BUCKET=
```

---

### 4.2 Telemetry Dashboard (frontend)

- Technologie: **React**, met **Vite** als build tool (styling via Tailwind)
- De broncode staat in `frontend/src`. Dit is **geen** kant-en-klare statische site:
  je moet de applicatie eerst **bouwen** voor je ze kan serveren.
- `npm install` + `npm run build` produceert de statische output in de map `frontend/dist`
- Enkel die `dist` output wordt geserveerd — niet de broncode
- Hosting: **Nginx** (serveert de gebouwde bestanden)
- De frontend verwacht de API op:

```
/api
```

Je hoeft geen environment variabelen te zetten voor de frontend.

---

### 4.3 Relational Metadata Store — PostgreSQL

- Image: `postgres:12.22`
- Data moet persistent zijn via named volume: `postgres-data`
- Er is een init script aanwezig: `postgres-init.sql` Dat moet uitgevoerd worden bij het opstarten van de database (standaard PostgreSQL init mechanisme).

---

### 4.4 Time-series Archive — InfluxDB

- Image: `influxdb:2.7`

InfluxDB v2 werkt met:
- **org**
- **bucket**
- **token**

Je moet InfluxDB initialiseren via environment variabelen.  
Lees de Docker Hub documentatie: je zal init-setup moeten doen. 

**WAARSCHUWING:** Hoewel de laatste versie van influxdb ondertussen 3 is ondersteund deze versie niet meer de configuratie via environment variabelen. Zorg dus dat je ZEKER versie 2.7 gebruikt. Er zou nog informatie hierover te vinden moeten zijn op zowel docker hub als de influxdb documentatie.

InfluxDB data moet persistent zijn via een named volume `influx-data` dat mapped wordt op de correcte data-directory.

---

### 4.5 Reverse Proxy — Traefik

- Image: `traefik:v3.6.7`
- Het Traefik dashboard moet publiek bereikbaar zijn via: [**{{domain-2}}**](http://{{domain-2}}/)
- De applicatie (frontend + API) moet beschikbaar zijn via: [**{{domain-1}}**](http://{{domain-1}}/)

---


## 5. Deployment principles

- Alles draait in Docker containers
- Orchestration via Docker Compose
- Config via `.env` (secrets niet hardcoden)
- Persistentie via named volumes
- Routing via Traefik labels
- Setup moet reproduceerbaar zijn

---

## 6. Belangrijk alvorens te starten

Maak een commit voor elke opdracht waarvoor je code toevoegt of aanpast.

Gebruik duidelijke commit messages en vermeld telkens het nummer van de taak.

Je hoeft je commits niet te pushen naar de origin.

---

## 7. Opdracht

1. SSH naar je host

2. Ga naar de map `examen-telemetry-platform` in je home directory

3. Bouw een container voor de Telemetry API  
   - Gebruik `node:20-bullseye` als base image  
   - De API draait op poort 4000  

4. Bouw een container voor de front-end  
   - Gebruik een **multi-stage build**: de React/Vite applicatie moet in de image
     zelf gebouwd worden, zodat de build reproduceerbaar is
   - **Build stage:** gebruik `node:24` als base image en bouw de applicatie
     (`npm run build`, output komt in `dist/`)
   - **Final stage:** gebruik `nginx:1.25` als base image en serveer enkel de
     gebouwde `dist/` output — de broncode en `node_modules` horen niet in de
     uiteindelijke image

5. Zet Traefik op als reverse proxy  
   - Plaats Traefik in een map `traefik` in je home directory  
   - Gebruik `traefik:v3.6.7`  
   - Expose het dashboard via [**{{domain-2}}**](http://{{domain-2}}/)  

6. Maak een docker compose bestand aan voor de applicatie  
   Voeg services toe voor:
   - api
   - frontend

7. Zorg dat de website bereikbaar is via: [**{{domain-1}}**](http://{{domain-1}}/)

8. Start de applicatie en controleer of de webinterface werkt

9. Voeg PostgreSQL toe aan het netwerk  
   - gebruik `postgres:12.22`
   - gebruik het volume `postgres-data`

10. Zorg dat `postgres-init.sql` correct uitgevoerd wordt

11. Voeg InfluxDB toe aan het netwerk  
   - gebruik `influxdb:2.7`
   - initialiseer de setup via environment variabelen (Docker Hub docs)
   - zorg voor data persistentie via een named volume

12. Configureer alle secrets in een `.env` bestand

13. Configureer de API zodat beide databanken gebruikt worden

14. Zorg dat de website online blijft na het afsluiten van de SSH-sessie

---

## 8. Definition of Done

- Docker compose file bestaat
- Traefik draait
- PostgreSQL draait + volume bestaat + init script aanwezig/uitgevoerd
- InfluxDB draait + init setup gebeurd + persistentie correct
- Alles blijft draaien na logout

---

Wanneer je klaar bent, druk je op **verbeter oefening**.
Je zal feedback krijgen indien er nog fouten zijn.
