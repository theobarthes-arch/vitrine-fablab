# vitrine-fablab

Fiches projets de la vitrine Innovation du fablab, accessibles par tag NFC.

## Comment ça marche

- Chaque maquette de la vitrine a un tag NFC qui ouvre l'adresse de sa fiche :
  `https://theobarthes-arch.github.io/vitrine-fablab/p/<numéro>/`
- Chaque fiche est un fichier du dossier [`_fiches`](_fiches) : `1.md` pour le tag n°1, `2.md` pour le tag n°2, etc.
- Les photos vont dans le dossier [`images`](images), les vidéos (.mp4, idéalement moins de 25 Mo) dans le dossier [`videos`](videos).
- Le site se met à jour tout seul environ une minute après chaque modification.

## Modifier une fiche

1. Ouvrir le fichier dans `_fiches`, cliquer sur le crayon (« Edit this file »).
2. Modifier le texte après les deux-points. Garder l'indentation telle quelle.
3. Cliquer sur « Commit changes ».

## Ajouter une fiche

1. Copier le contenu de [`MODELE_FICHE.md`](MODELE_FICHE.md).
2. Dans `_fiches`, « Add file › Create new file », le nommer `2.md` (numéro du tag), coller et remplir.
3. Écrire l'adresse `…/vitrine-fablab/p/2/` dans le tag, tester, puis verrouiller le tag.

## Fichiers techniques (pas besoin d'y toucher)

`_layouts` (mise en page), `assets/style.css` (style), `_config.yml` (réglages), `index.html` (liste des projets).
Le site n'est pas indexé par les moteurs de recherche (`robots.txt` et balise `noindex`).
