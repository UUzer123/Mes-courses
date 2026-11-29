# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Une seule personne, l'auteur de l'app, qui l'utilise au quotidien pour préparer et faire ses courses. Situation typique : debout dans un magasin, une main sur le téléphone, parfois à la maison pour préparer la liste. L'app n'est pas (à ce stade) destinée à d'autres utilisateurs.

## Product Purpose

Garder la liste de courses du moment, classée par rayon, sans effort : réutiliser ses produits habituels et ajouter en un geste les ingrédients d'un plat. Le succès : faire ses courses vite, sans rien oublier, sans devoir ouvrir un compte ni gérer l'app.

## Positioning

Une liste de courses sobre, hors ligne et sans compte, construite autour de trois choses : les rayons et les produits habituels, les recettes en un appui, et aucune friction ni publicité.

## Operating Context

Application web installable (PWA) en un seul fichier HTML, hébergée sur GitHub Pages et utilisée sur téléphone. Les données restent sur l'appareil (stockage local). Le scan de code-barres interroge Open Food Facts, seul échange avec l'extérieur. Constaté dans le code : interface en français, mode sombre unique.

## Capabilities and Constraints

- Liste par rayon, avec quantités, cases à cocher, mode magasin (grandes lignes) et annulation.
- Mes produits : rayons dépliables et réordonnables, menu produit (note, prix, rayon, renommer, fiche produit), scan de code-barres.
- Mes recettes : création sur une page dédiée, ingrédients tirés des produits ou nouveaux, lien et notes ; le + ajoute le plat à la liste, un nouvel appui en ajoute un autre.
- Contrainte confirmée : rester simple et épuré.
- Non décidé : publication sur le Play Store, éventuel onglet « Me soutenir ».

## Product Principles

- Sobriété d'abord : chaque élément doit mériter sa place ; pas de décor sans fonction.
- Un geste par action courante, utilisable d'une main.
- Hors ligne et sans compte : rien ne dépend d'un service ou d'une connexion pour faire ses courses.
- Les actions importantes sont annulables.
