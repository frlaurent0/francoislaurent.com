# francoislaurent.com

Site vitrine de Francois Laurent : accueil mixte IT-OT / image & vidéo.

- `index.html` : accueil (déchirure IT-OT / photo, deux portes)
- `it.html` : parcours IT / IT-OT, compétences, CV à télécharger
- `assets/` : photo, texture papier, logos
- `cv/` : déposer ici les PDF des CV (noms attendus ci-dessous)

## CV attendus dans `cv/`

- `Francois-LAURENT_CV-IT-OT_FR.pdf`
- `Francois-LAURENT_CV-IT-OT_short_FR.pdf`
- `Francois-LAURENT_CV-IT-OT_EN.pdf`

Vérifier avant de les publier ce qu'ils contiennent (téléphone, adresse) : le site sera public.

## Le lien « Images & vidéo »

Pointe vers `https://photo.francoislaurent.com`, qui n'existe pas encore.
**Aucune modification DNS n'est faite** : la bascule IONOS / SmugMug se fera plus tard, étape par étape.

## Voir le site en local

Le plus simple : double-cliquer sur `index.html` dans le dossier du site.

Avec un petit serveur local (Windows, PowerShell), depuis le dossier du site :

    cd C:\chemin\vers\francoislaurent.com
    py -m http.server 8000

puis ouvrir http://localhost:8000 (Ctrl+C pour arrêter).
Sous Windows, `python3` ouvre le Microsoft Store : utiliser `py` (ou `python`).
