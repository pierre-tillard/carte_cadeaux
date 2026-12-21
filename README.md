# Cartes cadeaux – Le Soin by Anne-Eva

Petite web-app pour créer une carte cadeau en 4 étapes (langue → soin → durée → noms) et la partager en PDF au format DL (210 × 99 mm).

100 % statique : aucun serveur, aucune dépendance externe à part Google Fonts.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | toute l'appli (HTML, CSS, JS) |
| `jspdf.umd.min.js` | génération du PDF (jsPDF 2.5.1, licence MIT), servi en local |
| `logo.png` | logo dessiné sur la carte |
| `icon-180.png`, `icon-512.png` | icône de l'écran d'accueil |
| `manifest.webmanifest` | ouverture en plein écran une fois installée |

## Tester en local

Lance un petit serveur : en ouvrant `index.html` directement en `file://`, le navigateur bloque l'export du canvas.

```sh
python3 -m http.server 8000
# puis http://localhost:8000
```

## Mettre en ligne avec GitHub Pages

```sh
git init
git add .
git commit -m "Cartes cadeaux"
git branch -M main
git remote add origin git@github.com:<ton-login>/cartes-cadeaux.git
git push -u origin main
```

Puis sur GitHub : **Settings › Pages › Build and deployment** → Source : *Deploy from a branch*, Branch : `main` / `/ (root)` → Save.
Au bout d'une minute, l'appli est en ligne sur `https://<ton-login>.github.io/cartes-cadeaux/`.

Le dépôt peut rester privé seulement avec un compte GitHub Pro ; sinon il doit être public (le site, lui, est de toute façon public).

## Installer sur l'iPhone

1. Ouvrir le lien dans **Safari**.
2. Bouton **Partager** → **Sur l'écran d'accueil**.
3. L'icône apparaît et l'appli s'ouvre en plein écran.

## Partage

- **Partager la carte** : ouvre le menu de partage de l'iPhone (WhatsApp, Messages, Mail…) avec le PDF joint. Sur un navigateur qui ne gère pas le partage de fichiers (la plupart des ordinateurs), le PDF est téléchargé à la place.
- **Télécharger le PDF** : enregistre le fichier.
- **Appui long sur la carte** : l'enregistrer ou l'envoyer en image.

## Modifier les textes

Tout est en haut du script dans `index.html` :

- `TITLES` : titres des soins, en français et en anglais
- `LABELS` : « Carte cadeau », « Offert à », etc.
- `LANGS`, `SOINS`, `DUREES` : choix proposés à chaque étape

L'adresse et le téléphone sont dans la fonction `draw()`.
