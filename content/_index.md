+++
title = "Une interface web pour gérer un site statique"
description = "Nous construisons un CMS qui permet à des bénévoles, sans compétences techniques, de modifier le contenu d'un site généré avec Zola, sans toucher au code ni à Git."

[extra]
demo = "https://alexvz97.github.io/repair-cafe-site/"
+++

## Le sujet

Le réseau des Repair Cafés de Lorraine publie son site avec un **générateur de site statique** : les pages sont écrites en Markdown, stockées dans un dépôt GitHub, puis transformées en site web. Ce fonctionnement est rapide, sûr et gratuit à héberger, mais il oblige à modifier des fichiers et à utiliser Git, ce que les bénévoles ne savent pas faire.

Notre projet est une **interface web (un CMS)** qui leur permet de modifier les actualités, les fiches des Repair Cafés et les pages du site avec de simples formulaires. Le CMS enregistre les modifications dans le dépôt GitHub, et le site est publié automatiquement. [En savoir plus sur le projet](le-projet/)

## L'équipe

| Membre | Rôle principal |
|---|---|
| Ndeye Khady Gueye | Page d'accueil et actualités ; écran « Actualités » du CMS |
| André Alan Vergara de Loera | Pages « Visiter » et « Le Réseau Lorraine » ; écran « Pages » et envoi d'images |
| Alejandro Villalobos Zaragoza | Structure du site et déploiement ; serveur du CMS et accès à GitHub |
| Félicien Kinnig | Fiches des Repair Cafés ; écran « Fiches » et structure de l'interface |

**Tuteur :** M. Gérôme Canals

## Liens utiles

- [Site de démonstration](https://alexvz97.github.io/repair-cafe-site/) : notre version réduite du site des Repair Cafés, générée avec Zola
- [Dépôt du site de démonstration](https://github.com/AlexVZ97/repair-cafe-site)
- [Prototype du serveur du CMS](https://github.com/AlexVZ97/cms-zola)
- [Tous nos rendus](rendus/)
