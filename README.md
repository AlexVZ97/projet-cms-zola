# Site de présentation du projet CMS Zola

Site vitrine de notre projet tutoré « Interface Web pour un générateur de site statique » (BUT Informatique DWM, IUT Nancy-Charlemagne). Il présente le projet et l'équipe, et rassemble tous nos rendus.

Site en ligne : https://alexvz97.github.io/projet-cms-zola/

## Organisation

| Fichier | Contenu |
|---|---|
| `content/_index.md` | Page d'accueil : sujet, équipe, liens |
| `content/le-projet.md` | Contexte, solution, architecture, avancement |
| `content/rendus.md` | Tableau des rendus |
| `static/documents/` | Documents en PDF (rapports, diaporamas) |
| `static/images/` | Images |
| `templates/` | Mise en page |

## Ajouter un rendu

1. Copier le fichier PDF dans `static/documents/`.
2. Ajouter une ligne en haut du tableau de `content/rendus.md`, avec le lien `../documents/nom-du-fichier.pdf`.
3. Faire un commit et un push sur `main` : le site est publié automatiquement par GitHub Actions.

## Lancer le site en local

```bash
zola serve
```

Le site est accessible sur http://127.0.0.1:1111.
