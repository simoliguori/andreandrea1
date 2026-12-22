# Sito di Andrea Riccio

Sito Jekyll di una pagina, italiano e inglese. I contenuti si modificano da Pages CMS (`/admin/` rimanda al pannello). Ogni push su `main`, anche dal pannello, pubblica il sito con `.github/workflows/pages.yml`: chiedi conferma prima del push.

## Prima di modificare
Fai `git pull`: il pannello salva direttamente su `main`.

## Provare in locale
```bash
gem install jekyll
jekyll serve   # poi http://localhost:4000
```

## Dove sta cosa
- `index.html` — tutta la pagina: CSS, markup Liquid e script
- `_data/*.yml` — testi delle sezioni · `_eventi/` e `_video/` — un file per evento o video
- `_includes/` — date nelle due lingue, testo inglese, fasce fotografiche
- `.pages.yml` — campi del pannello · `uploads/` — foto caricate dal pannello

## Regole
- Un campo nuovo va aggiunto in tre punti: `.pages.yml`, il file in `_data/` (o la raccolta) e `index.html`.
- I campi `_en` vuoti ripiegano sull'italiano: in `index.html` usa `{% include en.html t=... %}`.
- Percorsi sempre con `relative_url`, così il sito funziona anche in una sottocartella.
- Gli eventi passano da "Prossimi" a "Passati" da soli (build notturna e script nella pagina): non spostarli a mano.
- Le foto oltre 600 KB sono ridotte durante la pubblicazione, non nel repo.
