# PharmaSpectra 2.0 — Bibliothèque spectroscopique locale

Application web statique en français, reconstruite à partir du document `docs/base-spectroscopique-source.pdf` fourni avec le projet.

## Contenu de la bibliothèque

Le catalogue contient uniquement les trois molécules du PDF :
- Paracétamol — C8H9NO2
- Aspirine — C9H8O4
- Ibuprofène — C13H18O2

Les structures et figures UV, IR, RMN 1H et RMN 13C disponibles dans le document ont été extraites et copiées dans `assets/pdf-reference/`. Lorsqu'un type de spectre n'existe pas dans le PDF pour une molécule, il n'est pas ajouté artificiellement.

## Base de données locale

- `data/molecules.json` : catalogue source utilisé par l'application.
- `database/pharmaspectra.db` : base SQLite portable contenant les molécules et les métadonnées des figures.
- IndexedDB du navigateur (`pharmaspectra`) : copie locale persistante du catalogue et stockage des spectres importés.

Les figures importées depuis le PDF sont des images de référence. Le document ne fournit pas les tableaux de points bruts complets : l'application ne prétend donc pas tracer des données numériques qui ne sont pas présentes.

## Lancement

Le navigateur doit ouvrir le projet via un petit serveur HTTP local (pas directement en `file://`, car le navigateur bloque généralement `fetch()` dans ce mode).

Avec Python 3 :

```bash
python3 -m http.server 8000
```

Puis ouvrir `http://localhost:8000` dans le navigateur.

Une fois le serveur démarré, la consultation du catalogue, des structures et des spectres ne nécessite aucune connexion Internet. Le serveur est local à votre ordinateur.

## Fonctionnalités conservées

- Recherche de molécules par nom, synonyme, formule ou identifiant.
- Fiches moléculaires et composition chimique.
- Consultation des figures spectrales locales.
- Import de spectres JCAMP-DX, CSV, TSV et TXT.
- Stockage local des imports via IndexedDB et export JSON.

## Architecture

```text
PharmaSpectra-main/
├── assets/pdf-reference/   # structures et spectres extraits du PDF
├── data/molecules.json     # catalogue de l'application
├── database/pharmaspectra.db # base SQLite portable
├── docs/                   # PDF source fourni
├── app.js
├── index.html
└── styles.css
```

Aucun service distant, API externe, CDN, police web ou moteur 3D distant n'est appelé par l'application pour consulter les données de la bibliothèque.

## PharmaSpectra 3.0 — première phase d'améliorations

Cette version ajoute :
- Une visionneuse de figures spectrales locale avec zoom, déplacement, remise à l'échelle et téléchargement de l'image.
- Une lecture guidée du spectre IR du paracétamol, reprenant les sept annotations visibles sur la figure du PDF (page 2).
- Une indication explicite de la provenance et de la limite des attributions : elles proviennent des annotations du document et ne constituent pas une analyse automatique d'un spectre brut.

Les figures restent des images de référence. Aucun point numérique n'est créé à partir de ces images dans cette version. La numérisation calibrée des courbes et l'analyse automatique seront développées dans une phase ultérieure.
