+++
title = "Le projet"
description = "Pourquoi un CMS pour un site statique, et comment nous le construisons."
+++

## Le contexte

Le site [repair-cafes-lorraine.org](https://repair-cafes-lorraine.org/) est un **site statique** : il est généré à partir de fichiers Markdown stockés sur GitHub. Pour modifier un horaire ou publier une actualité, il faut aujourd'hui éditer un fichier et faire un commit. Les bénévoles du réseau n'ont pas ces compétences.

Pour travailler sans toucher au vrai site, nous avons reconstruit une version réduite avec **Zola** : le [site de démonstration](https://alexvz97.github.io/repair-cafe-site/).

## Notre solution

Nous construisons un **CMS headless basé sur Git** :

1. le bénévole se connecte avec son compte GitHub ;
2. il modifie un contenu dans un formulaire, sans voir le code ;
3. le CMS enregistre la modification dans le dépôt GitHub (un commit) ;
4. une GitHub Action recompile le site avec Zola et le publie.

Le CMS est **générique** : tout ce qui est propre à un site (types de contenu, champs, menu) est décrit dans un **fichier de configuration YAML**. Il pourra donc gérer n'importe quel site Zola ; le site des Repair Cafés sert de démonstration.

## L'architecture

![Architecture du CMS](../images/architecture.png)

- **Interface** : Vue.js, dans le navigateur
- **Serveur** : Node.js et Express, connexion OAuth avec GitHub
- **Stockage** : le dépôt GitHub du site, sans base de données
- **Publication** : GitHub Actions et GitHub Pages
- **Hébergement du CMS** : Docker en local ou hébergeur gratuit

## Où en sommes-nous ?

| Étape | État |
|---|---|
| Analyse des besoins | Terminée |
| Site de démonstration Zola | En ligne |
| Premier prototype du serveur | Terminé : il lit et modifie une fiche dans le dépôt GitHub |
| Conception détaillée (maquettes, configuration, OAuth) | À venir |
| Développement du CMS | À venir |
| Démonstration et soutenance finale | À venir |

![Le prototype du serveur](../images/prototype.png)
