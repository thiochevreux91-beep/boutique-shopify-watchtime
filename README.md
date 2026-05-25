# WatchTime — Boutique Shopify

![Licence MIT](https://img.shields.io/badge/licence-MIT-blue.svg)
![Shopify](https://img.shields.io/badge/Shopify-compatible-96bf48.svg)

Boutique en ligne de montres de luxe et de collection, propulsée par Shopify.

## À propos

WatchTime est une boutique spécialisée dans la vente de montres haut de gamme : montres vintage, contemporaines et de collection. Ce dépôt contient les personnalisations du thème, les scripts et la configuration de la boutique.

## Structure du projet

```
├── theme/          # Personnalisations du thème Shopify (Liquid)
├── scripts/        # Scripts utilitaires (import produits, exports)
├── config/         # Configuration de la boutique
└── docs/           # Documentation interne
```

## Prérequis

- Compte Shopify (plan Basic ou supérieur)
- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli) `npm install -g @shopify/cli`
- Node.js 18+

## Démarrage rapide

```bash
# Cloner le dépôt
git clone https://github.com/<votre-username>/boutique-shopify-watchtime.git
cd boutique-shopify-watchtime

# Installer les dépendances
npm install

# Lancer le thème en développement
shopify theme dev --store=<votre-boutique>.myshopify.com
```

## Collections principales

| Collection        | Description                          |
|-------------------|--------------------------------------|
| Montres vintage   | Pièces d'avant 1990                  |
| Montres modernes  | Collection contemporaine             |
| Éditions limitées | Séries numérotées et collaborations  |
| Accessoires       | Bracelets, outils, coffrets cadeaux  |

## Contribuer

Les contributions sont les bienvenues ! Consultez [CONTRIBUTING.md](CONTRIBUTING.md) avant d'ouvrir une PR.

## Licence

MIT
