# CLAUDE.md

Repo: if-funnel-en-tabel-generator-v2

## Wat dit is
Beheertool en insluitpagina's voor de funnel (tegels) en de tabel van Infofrankrijk ("Infofrankrijk Funnel & Tabel Manager", package if-funnel-manager 2.0.0). In het beheerscherm bewerk je tegels en tabelrijen, met back-ups en herstel. De insluitpagina's lees je met een iframe in de website in.

## Live adres
https://if-funnel-en-tabel-generator-v2.vercel.app (beheer op /admin, insluiten op /embed, /embed/tiles en /embed/table)

## Opbouw
- index.html: beheerscherm (route / en /admin)
- embed.html: tegels en tabel samen (route /embed)
- embed-tiles.html: alleen tegels (route /embed/tiles)
- embed-table.html: alleen tabel (route /embed/table)
- api/data.js: enige API-route (/api/data), leest en schrijft de gegevens
- seed-data.json: startgegevens (tiles en table) voor import
- vercel.json: routes
- package.json
- README.md (alleen een streepje, geen inhoud)

## Techniek
Platte HTML, CSS en JavaScript, één serverless-functie (Node, ES-modules) op Vercel. Enige pakket: @vercel/blob. Script: dev (vercel dev). Gegevens staan als funnel-data.json in Vercel Blob. Bij elke opslag wordt eerst een back-up gemaakt (backup-<datum>.json, maximaal 10 bewaard). Acties: GET ?action=embed (openbaar), ?action=backups en ?action=restore&key=... (beheer), POST met action save of import (beheer). Het beheerscherm bewaart het ingevoerde wachtwoord in localStorage (if_auth_token).

## Externe diensten en namen van omgevingsvariabelen
- Vercel Blob (opslag van gegevens en back-ups). De toegangsvariabele van Blob (standaardnaam BLOB_READ_WRITE_TOKEN) wordt door het pakket zelf gelezen en staat niet in de code.
- ADMIN_PASSWORD: wachtwoord voor het beheer, verstuurd als Bearer-token.
- Lettertypen zelf gehost (fonts/), links naar infofrankrijk.com (registreren, aanmelden) en YouTube-insluiting in de tabel.

## Hoe het live gaat
Vercel, met routes uit vercel.json (versie 2): /api/* naar de functie, /embed, /embed/tiles, /embed/table, /admin en / naar de HTML-pagina's. Geen workflow in de repo.

## Regels en besluiten
Nog geen vastgelegd

## Laatst nagelopen
Laatst nagelopen: 5 november 2026
