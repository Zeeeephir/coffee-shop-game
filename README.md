# Petit Grain ☕

Un jeu de gestion de café cosy, moderne et animé, jouable directement dans le navigateur — sans installation ni dépendance.

## Jouer

Ouvrez [`index.html`](https://zeeeephir.github.io/coffee-shop-game/) dans un navigateur, ou lancez le dépôt en local avec un serveur statique, par exemple :

```bash
python3 -m http.server 8000
```

Puis visitez `http://localhost:8000`.

## Comment jouer

1. Cliquez **Ouvrir le café** pour lancer le service.
2. Quand un client arrive, cliquez **Préparer**, puis servez sa commande avant qu’il perde patience.
3. Gagnez des pièces, maintenez votre réputation et investissez dans des améliorations.
4. Fermez le café pour faire le bilan et réclamer le bonus d’objectif, puis passez au jour suivant.

La progression est enregistrée automatiquement dans le stockage local du navigateur. Le son peut être coupé avec le bouton 🔊.

## Contenu

- 5 produits et commandes avec temps de préparation différents
- Clients, patience, réputation, pourboires et objectifs journaliers
- 4 améliorations de café et progression entre les journées
- Effets sonores générés dans le navigateur, animations, célébration et interface adaptative
- Aucune bibliothèque externe requise (la police web est optionnelle)

## Publication

Le workflow GitHub Actions de ce dépôt publie le site sur GitHub Pages à chaque mise à jour de `main`. Activez **Settings → Pages → Build and deployment → GitHub Actions** si Pages n’est pas encore activé.