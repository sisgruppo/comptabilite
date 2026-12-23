# Comptabilité web (version statique GitHub Pages)

Application 100 % statique (HTML + JS), sans serveur ni base de données centrale.
Aucun appel à Ollama / Qwen : `server.py` n'est pas nécessaire.

## Hébergement
1. Créer un dépôt public sur GitHub.
2. Déposer le contenu de ce dossier à la racine du dépôt (`index.html`, `donnees.js`, `donnees/db.json`, `.gitignore`, `README.md`).
3. Dans **Settings → Pages → Build and deployment**, choisir **Deploy from a branch** puis `main` / `/ (root)`.
4. URL obtenue : `https://<ton-compte>.github.io/<nom-du-depot>/`

## Fonctionnement des données
- Chaque visiteur dispose de **sa propre base** dans le `localStorage` de son navigateur (`compta_db_v1`).
- Au premier chargement, l'application lit `donnees/db.json` (ici vide `{}`) et crée toutes les tables vides.
- Les données **ne sont pas partagées** entre les amis et ne sont pas stockées sur GitHub.
- Chacun peut sauvegarder sa base avec **Exporter JSON** ou **Imprimer / CSV**, et la réinitialiser avec **Réinitialiser données**.

## Sécurité
Le `.gitignore` empêche d'ajouter par erreur les bases `.db`, `.xlsx`, le dossier `CLIENT/` ou les fichiers extraits de l'application d'origine. Ne publie jamais de données comptables réelles dans un dépôt public.
