# Pointeuse : suivi des heures de travail (PWA)

**Démo : [pointeuse-psi.vercel.app](https://pointeuse-psi.vercel.app)**

Application web installable (PWA) pour **pointer ses heures d'arrivée et de départ**, suivre son temps travaillé à la minute près et **exporter des synthèses en PDF**. Aucune inscription, aucun serveur : les données restent sur l'appareil.

## Fonctionnalités

- **Pointage** arrivée / départ en un geste, durée en cours affichée en direct.
- **Synthèses** par jour, semaine, quinzaine ou mois, avec totaux.
- **Historique** des sessions, avec suppression confirmée.
- **Export PDF** des synthèses (jsPDF), prêt à envoyer.
- **Hors ligne** : service worker avec cache des ressources, installable sur l'écran d'accueil (Android, iOS, desktop).
- **Confidentialité** : stockage local (`localStorage`), rien ne quitte le navigateur.

## Choix techniques

- **Zéro framework, zéro build** : HTML, CSS et JavaScript natifs dans un seul fichier, pour un chargement instantané, maintenance minimale.
- **PWA** : `manifest.json` (mode standalone, icônes 192/512), `sw.js` (cache versionné, activation immédiate des mises à jour).
- **Robustesse** : détection d'un `localStorage` indisponible (navigation privée, stockage bloqué) avec message clair.
- **Déploiement** : statique sur Vercel (`vercel.json`).

## Lancer en local

```bash
npx serve .
# puis ouvrir http://localhost:3000
```

Le service worker nécessite `localhost` ou HTTPS.

## Stack

HTML · CSS · JavaScript · Service Worker · Web App Manifest · jsPDF · Vercel

## Auteur

**Oumar Bah Touré**, Software & AI Engineer : [Portfolio](https://bahoumartoure.vercel.app) · [LinkedIn](https://www.linkedin.com/in/bahoumartoure)
