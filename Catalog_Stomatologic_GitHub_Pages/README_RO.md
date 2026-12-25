# Catalog stomatologic — varianta GitHub Pages

## Structura
- `index.html`, `styles.css`, `app.js`: aplicația web.
- `catalog.json`: lista comună de sisteme.
- `images/`: fotografiile implanturilor și Ti-base-urilor.
- `icons/`: pictograma aplicației.
- `manifest.webmanifest` și `service-worker.js`: instalare pe telefon și cache offline.

## Cum adaugi un sistem
1. Copiază cele două fotografii în folderul `images/`.
2. Deschide `catalog.json` și adaugă un obiect în lista `systems`.
3. Folosește exact numele fișierelor fotografiilor în `frontImage` și `backImage`.
4. Încarcă pe GitHub fișierul JSON și fotografiile noi, apoi fă Commit changes.
5. Deschide/actualizează site-ul pe telefon. Catalogul citește JSON-ul actualizat de pe GitHub.

## Exemplu de catalog.json
```json
{
  "systems": [
    {
      "id": "straumann-blt",
      "name": "Straumann BLT",
      "category": "MUA",
      "description": "Observații opționale",
      "frontImage": "images/straumann-implant.jpg",
      "backImage": "images/straumann-tibase.jpg"
    }
  ]
}
```

Categorii acceptate în filtre: `MUA`, `IM`, `Altele`.

## Publicare GitHub Pages
1. Extrage arhiva pe calculator.
2. Încarcă pe GitHub **conținutul folderului** `Catalog_Stomatologic_GitHub_Pages`, nu arhiva ZIP.
3. Păstrează `index.html` direct în rădăcina repository-ului.
4. În repository: Settings → Pages → Build and deployment → Deploy from a branch.
5. Alege branch `main` și folder `/(root)`, apoi Save.
6. Deschide adresa publicată de GitHub Pages.

## Important
- Acest site este un catalog de citire. Nu are buton de adăugare în aplicație, deoarece GitHub Pages nu permite aplicației să scrie direct în repository.
- Actualizarea se face prin încărcarea fotografiilor și editarea `catalog.json` pe GitHub.
- Dacă repository-ul este public, fotografiile și codul pot fi văzute de oricine.
- Nu redenumi fotografiile fără să actualizezi și căile din `catalog.json`.
