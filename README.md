# Portfolio — Amine El Harrak

Site statique d'une page : `index.html`, sans framework ni étape de build.

## Voir en local

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000.

## Publier sur GitHub Pages

1. Créer un dépôt nommé `aelharrak.github.io`.
2. Y pousser `index.html`, `404.html`, `favicon.png`, `apple-touch-icon.png`, `og.png` et tout le dossier `assets/`.
3. Le site est servi sur https://aelharrak.github.io/ (Settings → Pages si besoin).

`404.html` utilise des chemins absolus (`/assets/...`) : il suppose un site servi à la racine du domaine, comme `aelharrak.github.io`.

Si le site est publié à une autre adresse, mettre à jour `canonical`, `og:url` et `og:image` dans `index.html`.

## Fichiers

- `assets/fonts/` : polices auto-hébergées (Schibsted Grotesk, JetBrains Mono).
- `assets/shots/` : captures réelles d'OrbiSys et TermiX.