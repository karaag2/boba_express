# Boba Express Niamey

Maquette fonctionnelle d'un site vitrine avec prise de commande, réalisée pour une proposition client à Boba Express, une enseigne de bubble tea et de milkshakes à Niamey (Niger). Le client compose sa boisson, remplit son panier et envoie sa commande sur WhatsApp, déjà mise en forme pour l'équipe.

**Démo :** https://bobaexpress-niamey.vercel.app

![Page d'accueil de Boba Express Niamey](docs/apercu.webp)

## Ce que fait le site

- **Carte :** 16 boissons classées par catégorie, avec recherche et une page par produit.
- **Personnalisation :** taille, taux de sucre, glace et toppings, avec le prix recalculé à chaque choix.
- **Panier :** conservé dans le navigateur, donc retrouvé après un rechargement.
- **Commande :** retrait dans l'un des 4 points de vente ou livraison selon la zone, puis envoi d'un message WhatsApp structuré (référence, articles, frais, total).
- **Référencement local :** plan du site, robots, données structurées et images de partage générées par Next.js.
- **Thèmes et accessibilité :** choix du thème mémorisé, mise en page adaptée au mobile.

![La carte, avec recherche et catégories](docs/menu.webp)

## Stack

Next.js 16 (App Router, React Compiler), React 19, TypeScript, Tailwind CSS 4, Framer Motion.

## Architecture

```text
app/                 pages, métadonnées, sitemap, robots, images de partage
  menu/[slug]/       une page statique par produit
components/          sections de la page, panier, personnalisation, commande
lib/
  data.ts            carte, prix, zones de livraison, points de vente
  types.ts           types du domaine (produit, option, commande)
  cart-context.tsx   état du panier et persistance locale
  whatsapp.ts        construction du message et du lien wa.me
```

Il n'y a pas de serveur ni de base de données : la carte est un fichier TypeScript typé, et WhatsApp sert de canal de commande. Pour changer un prix ou une zone de livraison, il suffit de modifier `lib/data.ts`.

## Lancer en local

Prérequis : Node.js 20.9 ou plus récent.

```bash
git clone https://github.com/karaag2/boba_express.git
cd boba_express
npm install
npm run dev
```

Le site répond sur http://localhost:3000. Aucune variable d'environnement n'est nécessaire.

## Statut

Maquette réalisée pour une proposition client. La démo est en ligne.

## Crédits

Design inspiré par Boba Bliss. Visuels fournis par Boba Express Niamey.
