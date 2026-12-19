# ProjetX

Regarder des vidéos ensemble, synchronisés, sans compte.

- Une salle, un code, un lien d'invitation.
- L'hôte pilote la lecture ; il peut l'ouvrir aux invités.
- Sources : YouTube, fichiers vidéo directs, Vimeo, TikTok, pages web.
- Aucune vidéo ne transite par nos serveurs : la connexion se fait entre navigateurs (PeerJS / WebRTC).

## Lancer en local

Ce site est statique, aucune étape de build :

    python3 -m http.server 8000

puis ouvrir http://localhost:8000

## Structure

- `index.html` : page unique (accueil, invitation, salle)
- `css/app.css` : styles (tokens de couleur sur `:root`)
- `js/app.js` : logique de salle, synchro, chat, file d'attente
