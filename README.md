# Site personnel de Léonard Moulin

Reconstruction du site `leonardmoulin.site.ined.fr` (hors ligne depuis la cyberattaque de l'Ined, novembre 2026), prête à être publiée avec GitHub Pages.

## Contenu

| Fichier | Page | Source de la reconstruction |
|---|---|---|
| `index.md` | Accueil | Wayback Machine, capture du 16 mars 2026 (version la plus récente archivée) |
| `publications.md` | Publications | Texte de la version en ligne la plus récente (2026), liens repris de la capture de septembre 2024, DOI des articles 2025-2026 retrouvés via Crossref |
| `work.md` | Work in progress | Version en ligne la plus récente (2026) |
| `cv.md` | Curriculum Vitae | Wayback Machine, capture d'août 2025 (identique à la version 2026) |
| `dissemination.md` | Scientific dissemination | Wayback Machine, capture de juillet 2025 |
| `_archive/` | — | Toutes les captures brutes retrouvées, datées (non publiées sur le site) |

## Publier sur GitHub Pages (≈ 5 minutes)

1. Sur GitHub, créer un dépôt **public** nommé exactement `VOTRE-IDENTIFIANT.github.io`.
2. Déposer tout le contenu de ce dossier à la racine du dépôt (bouton *Add file → Upload files*, ou `git push`).
3. *Settings → Pages* : Source = *Deploy from a branch*, branche `main`, dossier `/ (root)`.
4. Le site est en ligne au bout d'une à deux minutes sur `https://VOTRE-IDENTIFIANT.github.io`.

Pour un autre nom de dépôt (par ex. `site`), le site sera servi à `https://VOTRE-IDENTIFIANT.github.io/site/` : ajouter alors `baseurl: /site` dans `_config.yml`.

## À compléter

- [ ] **Photo** : déposer `assets/photo.jpg`, puis décommenter la ligne `<img …>` en haut de `index.md`. Aucune photo n'a pu être récupérée dans les archives.
- [ ] **HDR** : déposer le PDF dans `files/HDR_Moulin_vol1.pdf` (les liens de l'accueil et de la page Publications pointent déjà vers ce fichier). L'ancienne adresse sur le site de l'Ined n'est plus accessible.
- [ ] **Liens manquants**, que l'archive n'a pas conservés : *The Conversation* 2025 (« Scolarité : le privé fait-il mieux que le public ? »), chapitres MSH Paris-Saclay 2025 et Céreq Échanges 2024, livrable LINEup D2.1.
- [ ] **« Grade retention… » (Empirical Economics)** : la page Publications l'indique comme *forthcoming* (DOI attribué) alors que la page Work in progress l'indique encore en *revise and resubmit*. Les deux pages étaient déjà ainsi sur l'ancien site.
- [ ] **Scientific dissemination** : la version archivée date de juillet 2025. Ajouter les interventions plus récentes.
- [ ] Facultatif : lien LinkedIn / GitHub en pied de page (bloc commenté dans `_config.yml`).

## Modifier le site

Chaque page est un simple fichier Markdown. Une modification enregistrée sur GitHub (même directement dans l'interface web) est publiée automatiquement.
