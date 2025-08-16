# Kleine Boefies — Shopify 2.0 Theme

Volledig aanpasbaar, lichtgewicht theme voor een kinderkleding- en accessoireswebshop.

## Snel starten

1. Download `kleine-boefies-theme.zip` en pak uit.
2. Maak een nieuwe GitHub repository, bijvoorbeeld `kleine-boefies-theme`.
3. Commit alle bestanden en push naar GitHub.
4. In Shopify Admin: **Online winkel > Thema's > Upload thema** en upload de zip, of gebruik de [Shopify CLI].
5. Ga naar **Thema-instellingen** om kleuren, lettertypes, promo-balk en logo in te stellen.
6. Zet secties op de homepage (Hero, Uitgelichte collectie, Rijke tekst). Koppel je collecties en klaar!

## Kenmerken

- Online Store 2.0 (JSON templates + secties overal)
- Kleuren & typografie via Thema-instellingen
- Sticky header, promotiebalk, nieuwsbrief, twee footer-menu's
- Productpagina met varianten, SKU, delen en optionele maattabel
- Collectie- en zoekpagina met productgrid
- Schone, moderne basisstijl met CSS-variabelen

## Shopify CLI (optioneel)

```bash
# Vereisten: Node.js + Shopify CLI
shopify theme dev
shopify theme push
```

## Aanpassen

- **Kleuren/Fonts**: `config/settings_schema.json`
- **Stijlen**: `assets/theme.css` en inline CSS in `layout/theme.liquid`
- **Secties**: `sections/*.liquid`
- **Templates**: `templates/*.json`

## Licentie
MIT — vrij te gebruiken en aan te passen.
