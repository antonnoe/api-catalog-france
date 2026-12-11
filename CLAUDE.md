# CLAUDE.md

## eerst kijken of een andere sessie bezig is

Vóór elk werk in deze repo (bouwen, keuren, pushen), ook als de vraag alleen "status" is:

1. `git fetch origin`, dan `git log origin/main --since=24.hours --format='%h %ci %s %(trailers:key=Claude-Session,valueonly)'` en `git ls-remote --heads origin` voor open takken.
2. Staan er commits of open takken van een andere sessie (een andere Claude-Session-link dan de jouwe), doe dan niets en meld Anton eerst welke sessie het werk leidt, met de link. Merge-commits van Anton en geautomatiseerde commits (cron, bots) tellen niet mee.
3. Een vraag of "status" is geen opdracht om te bouwen.

Aanleiding: op 9-12-2026 bouwden twee chats tegelijk aan recht-infofrankrijk en maakten elkaars werk kapot. Deze regel geldt voor elke sessie, in of buiten een claude.ai-project.


Repo: api-catalog-france

## Wat dit is
API Catalogus Frankrijk: een statische testpagina met een lijst van Franse open API's (apis.json) en twee live proeven, een adreszoeker en een risicocheck per gemeente.

## Live adres
Niet in de repo vastgelegd.

## Opbouw
- index.html: de pagina (filter op categorie, BAN-adreszoeker, Géorisques-risicocheck, API-lijst).
- script.js: laadt apis.json en roept de BAN-, geo.api.gouv.fr- en Géorisques-API's rechtstreeks aan vanuit de browser.
- apis.json: de catalogus, op dit moment vijf API's (ban, georisques, dvf, gpu, sirene).
- styles.css en LICENSE (Creative Commons BY-NC-ND 4.0).

## Techniek
Plain HTML, CSS en JavaScript zonder bouwstap, zonder package.json en zonder framework.

## Externe diensten en namen van omgevingsvariabelen
- api-adresse.data.gouv.fr (BAN), geo.api.gouv.fr en georisques.gouv.fr, alle drie zonder sleutel.
- Omgevingsvariabelen: geen.

## Hoe het live gaat
Niet in de repo vastgelegd (geen vercel.json, CNAME of workflow).

## Regels en besluiten
Nog geen vastgelegd.

## Laatst nagelopen
Laatst nagelopen: 5 november 2026
