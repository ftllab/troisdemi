# troisdemi-site

Page officielle unique de **TroisDemi** (flashcards CPGE), publiée par GitHub Pages :
https://ftllab.github.io/troisdemi/

## Contenu

- `index.html` — page unique (hero, captures, fonctionnement, contenu, profondeur par filière, prix, limites, FAQ), JSON-LD `SoftwareApplication` + `FAQPage`.
- `style.css` — thème sombre repris de l'app.
- `assets/` — icône et 3 captures App Store.
- `robots.txt`, `sitemap.xml`, `llms.txt`.

## Déploiement

Push sur `main` → GitHub Pages reconstruit (source : branche `main`, dossier `/`).

## Modifier un prix ou un chiffre

Mettre à jour `index.html` (section Prix, tableau des filières, JSON-LD), `llms.txt`, puis commit + push.
Vérifier après déploiement :
`curl -sI https://ftllab.github.io/troisdemi/` (200) et `curl -s https://ftllab.github.io/troisdemi/ | grep -c '1 779'`.
