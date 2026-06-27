# Rallipeli Beta 1 — flat GitHub Pages build

Tämä ZIP on tarkoitettu GitHub Pagesiin niin, että **ei ole subfoldereita**.

Lataa kaikki ZIPin tiedostot repon juureen:

- `index.html`
- `style.css`
- `game.js`
- `multiplayer.js`
- `manifest.json`
- `favicon.svg`
- `favicon.png`
- `favicon-180.png`
- `rallipeli-logo.svg`
- `rallipeli-social-card.png`

## GitHub Pages

1. Pura ZIP.
2. Upload kaikki tiedostot samaan GitHub-repon juureen.
3. Settings → Pages → Deploy from branch → main → root.
4. Avaa Pages-linkki.

## Moninpeli

Supabase Realtime on valmiiksi koodissa. SQL-tauluja ei tarvita tähän buildiin.

Moninpeli toimii, kun kaksi pelaajaa avaa saman linkin, jossa on sama `?room=...`.
Share-nappi lisää tämän automaattisesti, kun olet moninpelissä.

## Huom

WhatsApp/Discord embed-kuva näkyy kunnolla vasta julkisesta URLista, ei paikallisesta file-osoitteesta.
