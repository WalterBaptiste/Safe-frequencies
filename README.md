# SPECTR — Safe Frequencies
Prototype v0.1, décembre 2026. Site statique en français, sans collecte des réponses au quiz.

## Essayer
Ouvrir `index.html` dans un navigateur. Aucun serveur ni dépendance externe nécessaire. Les liens vers les associations requièrent Internet.

## Publier avec GitHub Pages
1. Créer un dépôt **public** nommé `Safe-frequencies` sur GitHub.
2. Ajouter `index.html` et ce README à la racine de la branche `main`.
3. Dans Settings → Pages, choisir Deploy from a branch, `main`, `/ (root)`, Save.
4. Attendre que GitHub affiche l'URL de publication, puis vérifier le site sur téléphone.
5. Générer le QR code à partir de cette URL exacte (et le tester avant impression). Le QR code reste réutilisable tant que l'URL ne change pas.

## Avant diffusion
- Faire relire les situations et textes par l'équipe et, si possible, les associations concernées. Aucun partenariat ni validation n'est revendiqué.
- Ajouter uniquement les images originales dont les droits de republication numérique sont vérifiés. Les liens vers les affiches officielles sont déjà présents.
- Confirmer le dispositif d'aide sur place, les personnes référentes et les informations locales avant d'ajouter des coordonnées SPECTR.
- Tester au clavier et avec un lecteur d'écran, et sur téléphone. Le prototype intègre des mesures d'accessibilité mais n'a pas fait l'objet d'un audit.
- Le quiz ne transmet ni ne stocke les réponses. Les hébergeurs et sites externes peuvent traiter des données techniques.

## Modifier
Les objets `R`, `themes` et `Q` en fin de fichier contiennent les ressources, catégories et questions. Les couleurs sont définies dans `:root`.
