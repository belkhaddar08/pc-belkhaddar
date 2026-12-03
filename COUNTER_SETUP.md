# Compteurs globaux

Le dépôt GitHub Pages est entièrement statique : il ne peut pas enregistrer durablement les compteurs. Le fichier `counter-worker.js` fournit un compteur global hébergé sur Cloudflare Workers.

## Déploiement

1. Créez un Worker Cloudflare.
2. Collez le contenu de `counter-worker.js` dans l’éditeur du Worker.
3. Dans les paramètres du Worker, créez une liaison KV nommée exactement `COUNTERS`.
4. Déployez le Worker et récupérez son URL HTTPS.
5. Remplacez dans `index.html` la constante `COUNTER_API` par cette URL, sans slash final.

### Format des requêtes

- Lire : `https://VOTRE-WORKER/counter/pc-belkhaddar-taza-visiteurs`
- Lire : `https://VOTRE-WORKER/counter/pc-belkhaddar-taza-telechargements`
- Incrémenter : `https://VOTRE-WORKER/counter/pc-belkhaddar-taza-visiteurs/up`
- Incrémenter : `https://VOTRE-WORKER/counter/pc-belkhaddar-taza-telechargements/up`

Aucune clé API ne sera placée dans `index.html`.
