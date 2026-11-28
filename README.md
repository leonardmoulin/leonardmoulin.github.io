# leonardmoulin.github.io

Personal academic website of Léonard Moulin — https://leonardmoulin.github.io

## Modifier le site

| Pour modifier… | Ouvrir le fichier |
|---|---|
| La présentation (page d'accueil) | `index.md` |
| Les publications | `_data/publications.yml` |
| Les travaux en cours | `_data/work.yml` |
| Le CV | `_data/cv.yml` |
| La page Outreach | `dissemination.md` |
| Nom, affiliations, liens (Scholar, ORCID…), photo, menu, thèmes de recherche | `_config.yml` |
| Couleurs et polices | `assets/main.scss` (en haut du fichier) |

Sur GitHub : ouvrir le fichier, cliquer sur le crayon (« Edit »), modifier, puis « Commit changes ». Le site se met à jour en une à deux minutes.

- **Photo** : déposer l'image dans `assets/img/` (par ex. `photo.jpg`), puis écrire `photo: assets/img/photo.jpg` dans `_config.yml`.
- **CV en PDF** : déposer le fichier dans `files/`, puis écrire `cv_pdf: files/NOM_DU_FICHIER.pdf` dans `_config.yml`.
- **PDF d'un article** : déposer le fichier dans `files/` et mettre `url: files/NOM_DU_FICHIER.pdf` dans l'entrée correspondante.
