# Sito personale — Mario Pezzella

Sito statico (una sola pagina). Nessun framework, nessuna build: sono file semplici,
facilissimi da modificare a mano.

## File
- `index.html`        → tutta la pagina (testo, stile e SEO sono qui dentro)
- `mario-pezzella.jpg`→ la tua foto
- `og-image.jpg`      → anteprima per la condivisione sui social
- `robots.txt`        → dice ai motori di ricerca che possono indicizzare tutto
- `sitemap.xml`       → mappa del sito per Google
- `cv.pdf`            → (DA AGGIUNGERE) il tuo CV compilato, per il pulsante "Download full CV"

## Pubblicare gratis su GitHub Pages (consigliato — hai già un account GitHub)
1. Crea un repository PUBBLICO chiamato ESATTAMENTE:  MarioPezzella.github.io
2. Carica tutti questi file nel repository (pulsante "Add file → Upload files").
3. Vai in Settings → Pages. In "Build and deployment" scegli:
   Source = Deploy from a branch, Branch = main, cartella = / (root). Salva.
4. Dopo 1–2 minuti il sito sarà online su:  https://mariopezzella.github.io

## Modifiche future
Apri `index.html` direttamente su github.com (icona matita), modifica il testo e
premi "Commit". Il sito si aggiorna da solo in un minuto. Ogni sezione è commentata.

## Aggiornare la SEO
Se un giorno userai un dominio tuo (es. www.mariopezzella.it), sostituisci
`https://mariopezzella.github.io/` con il nuovo indirizzo in tre punti:
`index.html` (tag <link canonical>, i meta og:/twitter:), `robots.txt` e `sitemap.xml`.
Poi registra il sito su Google Search Console per farlo indicizzare più in fretta.
