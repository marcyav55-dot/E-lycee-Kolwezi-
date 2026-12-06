# Lualaba Explorer

Site vitrine statique présentant le Lualaba comme destination touristique. Le dépôt utilise actuellement un fichier HTML principal : `index.html`.

## Contenu de la page

- Navigation vers les sections Services, À propos et Contact.
- Présentation du Lualaba.
- Blocs de présentation des expériences et destinations.
- Appel à contacter le service par e-mail.
- Image distante chargée depuis Unsplash.

## Lancer localement

Aucune compilation n'est nécessaire. Ouvrez simplement `index.html` dans un navigateur ou lancez un serveur statique :

```bash
python -m http.server 8000
```

Puis ouvrez http://localhost:8000.

## Points à vérifier avant publication

- Remplacer ou confirmer l'adresse e-mail de contact actuellement inscrite dans le HTML.
- Vérifier les droits d'utilisation des images distantes.
- Vérifier toutes les informations commerciales et touristiques.
- Les chiffres affichés dans la section « À propos » sont des contenus statiques du prototype et doivent être validés avant toute communication publique.
- Ajouter une feuille de style et des contrôles responsive si le projet évolue au-delà de sa structure HTML actuelle.

## Déploiement

Le site peut être publié comme site statique sur GitHub Pages, Netlify ou Vercel, avec `index.html` à la racine.
