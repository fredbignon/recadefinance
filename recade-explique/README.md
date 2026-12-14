# La Récade explique : format des épisodes

Série vidéo hebdomadaire (mercredi) : une question économique ou financière, expliquée simplement.

Fichier : `AAAA-MM-JJ-titre-court.md` dans ce dossier.

```yaml
---
title: "La question de l'épisode"
date: 2026-12-09
excerpt: "Une phrase d'accroche."
visuel: "Mot ou chiffre"                                  # couverture de la tuile
visuel_legende: "Quelques mots"                           # sous le visuel
video_url: "assets/video/recade-explique-epN-sujet.mp4"
poster: "assets/video/recade-explique-epN-sujet.jpg"   # image affichée avant lecture
video_vertical: true                                    # vidéo au format Reel
---

Le texte qui résume l'épisode, 3 ou 4 paragraphes courts.
```

La vidéo va dans `assets/video/`. Puis `python3 scripts/build.py` et `git push`.

## Photo de couverture (facultative)

Environ une publication sur trois peut avoir une photo à la place du visuel typographique.
Elle vient du catalogue d'images (`Catalogue images claires`), redimensionnée en 1000 x 625 dans
`assets/couvertures/`. Pour l'utiliser, ajouter dans l'en-tête :

```yaml
couverture: "assets/couvertures/nom-de-l-image.jpg"
```
