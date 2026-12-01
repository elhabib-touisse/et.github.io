# Portfolio — Elhabib Touisse

Portfolio personnel sobre (thème sombre, bilingue FR / EN, HTML/CSS pur sans étape de build), prêt à être hébergé sur **GitHub Pages**.

## Contenu

- **En-tête** : photo de profil, accroche (Machine Learning, Deep Learning, mathématiques appliquées, programmation GPU), liens vers GitHub (`elhabib-touisse`) et LinkedIn (`elhabibtouisse`), et bouton de bascule **FR / EN**.
- **Projets** : liens directs vers les dépôts GitHub (`kkbox`, `survival-analysis-aml`, `survival-ml-pycox`, `airquality`, `localisation`, `bjj-grappling-data-analysis1`).
- **Contactez-moi** : formulaire Formspree sans aucune exposition d'adresse email sur le site.

## Hébergement sur GitHub Pages

1. Créez le dépôt **`et.github.io`** (ou `portfolio`) sur votre compte `elhabib-touisse`.
   > Note : sur GitHub Pages, seul un dépôt nommé exactement `elhabib-touisse.github.io` est servi à la racine `https://elhabib-touisse.github.io/`. Un dépôt nommé `et.github.io` sous le compte `elhabib-touisse` sera accessible à l'adresse `https://elhabib-touisse.github.io/et.github.io/`.
2. Poussez ce dossier :
   ```bash
   git init
   git add .
   git commit -m "Portfolio personnel"
   git branch -M main
   git remote add origin https://github.com/elhabib-touisse/et.github.io.git
   git push -u origin main
   ```
3. Sur GitHub : **Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save**.

## Aperçu local

```bash
python3 -m http.server 8000
```
Puis ouvrez `http://localhost:8000`.
