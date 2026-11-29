# links.cecillie.fr

Page de liens de [Cécile Ricordeau](https://www.cecillie.fr), illustratrice française (alternative à <https://linktr.ee/cecillie>).

Propulsé par [Links](https://github.com/Cecilapp/Links) ([Cecil](https://cecil.app), Tailwind CSS et Font Awesome).

## Utilisation

> [!IMPORTANT]
> PHP 8.3 et [Composer](https://getcomposer.org) sont requis.

```bash
composer install
composer serve   # prévisualisation (php cecil.phar serve --open)
composer build   # génération dans _site/ (php cecil.phar build)
```

- Configuration du site et réseaux sociaux : [`cecil.yml`](cecil.yml)
- Liste des liens : `items` du bloc `links` dans [`pages/index.md`](pages/index.md)
- Avatar : [`assets/avatar.png`](assets/avatar.png)
- Thème CSS : [`assets/tailwind.css`](assets/tailwind.css), puis `composer css:build` ; committer le fichier généré `assets/styles.css` (le déploiement ne compile pas le CSS)

## Déploiement

Le site est généré et déployé sur GitHub Pages à chaque push sur `main` par le workflow [`build.yml`](.github/workflows/build.yml) (simple génération sur les pull requests).

La version de Cecil utilisée est fixée par la variable `CECIL_VERSION` (dans `.github/workflows/build.yml`, `netlify.toml` et `vercel.json`).

## Mise à jour

```bash
composer update
```

Les thèmes Cecil et les GitHub Actions sont aussi mis à jour via Dependabot.
