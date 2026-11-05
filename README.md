# OpenMacWallpapers — les fonds d’écran d’OpenMac

Réglages › Fond d'écran › **Collection** lit ce dépôt (par défaut `Alexismdlz/OpenMacWallpapers`, branche `main` ;
autre dépôt : `{"depot": "compte/nom", "branche": "main"}` dans `~/.config/openmac/fonds.json`).

On ne télécharge d'abord que les aperçus (une archive de quelques centaines de Ko). Le fond choisi est téléchargé
à la définition de l'écran (la plus petite version qui le couvre), réduit en JPEG, puis supprimé dès qu'on change
de fond. La collection ne garde jamais qu'un fond sur le disque.

## Ranger les images

```
01 macOS Tahoe/
    Tahoe-Light.png            -Light / -Dark (ou -Day / -Night) : une paire clair / sombre
    Tahoe-Dark.png
    Tahoe Beach Dawn.png       un fond simple
02 macOS Sequoia/
    Sequoia-Light-6K.jpg       -4K / -5K / -6K : plusieurs définitions du même fond
    Sequoia-Light-5K.jpg
50 Paysages/
    Yosemite.jpg
    Montagnes/Lac.jpg          les sous-dossiers comptent dans leur section
```

- **Un dossier = une section.** Le nombre devant fixe l'ordre et n'est pas affiché (« 01 macOS Tahoe » → « macOS Tahoe »).
- **Le nom du fichier = le nom affiché**, sans la variante ni la définition.
- **Formats** : `.jpg`, `.png`, `.webp`. Pas de `.heic` (le gestionnaire de fond ne sait pas l'afficher).
- **Taille** : 100 Mo au plus par fichier (limite de l'API de GitHub).

## Le catalogue

`collection.json` et `apercus.tar`, à la racine, sont fabriqués par :

```bash
openmac-fonds fabriquer ~/Projets/OpenMacWallpapers
```

Ou automatiquement à chaque envoi, avec l'action GitHub : copier `catalogue.yml` dans `.github/workflows/` et
`bin/openmac-fonds` d'OpenMac dans `.outils/openmac-fonds`.

## Dépôt privé

Recommandé (les images d'Apple n'ont pas à être publiques). OpenMac le lit avec le jeton des mises à jour
(`~/.config/openmac/jeton-maj`) : ajouter ce dépôt au jeton, permission **Contents : lecture seule**.

## Les fonds livrés avec OpenMacOS

Un fichier `.inclus` dans un dossier (ici `00 OpenMacOS 27`) : ses fonds sont aussi livrés avec OpenMac
(`system/backgrounds/openmac` du dépôt OpenMac, en JPEG, nommés « Golden-Gate-Light.jpg »…). La collection les montre,
mais ne les télécharge pas et ne propose pas de les supprimer.

Les images sont la propriété d'Apple : dépôt privé, usage personnel.
