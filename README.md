# Poker Lineup – page d'accueil

Page statique de `https://poker-lineup.com` (GitHub Pages, fichier `CNAME`). Aucun secret ni code d'app.

- Aperçu : `python3 -m http.server 4180 --bind 127.0.0.1` puis http://127.0.0.1:4180 (arrêt : Ctrl+C).
- Mettre à jour : modifier les fichiers, `git commit`, `git push` : republié en une minute.
- Politique de confidentialité : dépôt `poker-lineup-legal` (`privacy.poker-lineup.com`).
- `friend/` : page d'une invitation d'ami (`/friend#CODE`), envoyée par l'app ; son bouton ouvre l'app (`com.pokerlineup://friend?c=CODE`). Ne pas changer son adresse.
- **Jour de la sortie sur les stores** : mettre les liens App Store et Google Play dans `friend/index.html` (« Don't have the app yet? ») et dans la FAQ de `index.html`.
