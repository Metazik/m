# Izem Coco — site izem.store

Depuis décembre 2026, le site est le fichier `index.html` à la racine du dépôt, écrit à la main
(HTML + CSS + JS dans un seul fichier). Il n'est plus généré par `tools/build.py` :
**ne pas lancer `build.py`**, il écraserait le nouveau site avec l'ancien.

- `index.html` : la page d'accueil (vidéos, produits, commande WhatsApp, FAQ, contact).
- `assets/` : logo, icônes, vidéo du haut de page, faces avant des 3 étuis (120, 96, 72 pièces).
- `videos/` : les 15 vidéos Izem (`videos/v/`) et la galerie `/videos/`.

## À régler en haut du script de `index.html`
- `WHATSAPP` : numéro WhatsApp, format international sans « + ».
- `PRIX_BOITE` : prix d'une boîte de 1 kg en DH.
- `VIDEOS` : la liste des 15 vidéos (numéro, fichier, titre, description, catégorie, durée).
