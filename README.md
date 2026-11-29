# Mon Glow Up

Appli web installable (PWA) pour suivre un programme glow up : menus et recettes sur 7 jours, liste de courses, sport avec démos, routines skincare, calendrier de soins, soins de rêve, suivi (poids, mensurations, eau, sommeil, humeur, photos), bilan de la semaine et badges.

- **Installer** : ouvrir le lien dans Safari (iPhone) ou Chrome (Android), puis « Sur l'écran d'accueil ».
- **Hors ligne** : un service worker (`sw.js`) garde l'appli en cache.
- **Données** : tout reste sur le téléphone (`localStorage` et IndexedDB pour les photos). Rien n'est envoyé à un serveur. Sauvegarde et import depuis l'onglet Suivi.
- **Rappels** : l'onglet Suivi génère un fichier agenda (.ics) avec des alarmes quotidiennes.

Fichiers : `index.html` (toute l'appli), `manifest.webmanifest`, `sw.js`, `icons/`.

Pour publier une mise à jour, changer aussi `VERSION` dans `sw.js`.
