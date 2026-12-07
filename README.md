# LiliMath sur iPhone

LiliMath 2.2a (logiciels de maths DOS, 1999) tel quel, lancé dans le navigateur avec [js-dos](https://js-dos.com). Rien à installer : tout est dans ce dépôt.

## Mettre en ligne (GitHub Pages)

1. Crée un dépôt GitHub (par ex. `lilimath`) et envoie-y **tout le contenu de ce dossier** (y compris `.nojekyll`).
2. Dépôt → **Settings** → **Pages** → *Source* : `Deploy from a branch`, branche `main`, dossier `/ (root)` → **Save**.
3. Après une minute : `https://TON-PSEUDO.github.io/lilimath/`.
4. Sur iPhone, ouvre ce lien dans Safari, puis **Partager → Sur l’écran d’accueil**.

## Contenu

- `index.html` : page de lancement
- `lilimath.jsdos` : LiliMath déjà installé dans `C:\LILIMATH` (lance `LILIMATH.BAT`)
- `js-dos.js`, `js-dos.css`, `emulators/` : l’émulateur (js-dos 8.5.4, licence GPL-2.0)

## Droits

D’après le LISEZMOI d’origine, LiliMath est gratuit pour les établissements publics et à titre individuel, et peut être distribué gratuitement par les professeurs à leurs élèves. Garde cet usage non commercial et conserve les fichiers de documentation fournis dans `lilimath.jsdos`.
