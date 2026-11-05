# CLAUDE.md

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
