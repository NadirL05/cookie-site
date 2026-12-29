# SEO_CHANGELOG — www.cooksbrad.fr

Journal des changements SEO, du plus récent au plus ancien.

## 2026-12-28 — Title de la page bar mobile (AGE-206)

PR #4, accord de Nadir du 28/12/2026.

| Page | Fichier | Avant | Après |
|---|---|---|---|
| `/bar-mobile/` | `src/pages/bar-mobile.astro` | 72 caractères | 59 |

`src/layouts/Layout.astro` reprend ce texte dans `title`, `og:title` et `twitter:title`.

Vérification : `npm run build`, puis longueur de `<title>` dans `dist/bar-mobile/index.html` (60 caractères au plus). Retour arrière : `git revert` du commit.

## 2026-12-25 — Méta descriptions (AGE-199)

Source : signalement Ahrefs du 19/12/2026, longueurs mesurées en ligne le 24/12/2026, accord de Nadir du 25/12/2026. Branche `seo/meta-descriptions-2026-12-25`.

| Page | Fichier | Avant | Après |
|---|---|---|---|
| `/` | `src/pages/index.astro` | 158 caractères | 148 |
| `/contact/` | `src/pages/contact.astro` | 68 | 153 |
| `/histoire/` | `src/pages/histoire.astro` | 66 | 146 |

`src/layouts/Layout.astro` reprend ces textes dans `description`, `og:description` et `twitter:description`. Aucun délai de réponse ni prix n'est annoncé.

Non traité : les redirections 307 des URL sans slash final, en attente de la liste Ahrefs.

Vérification : `npm run build`, puis longueur de `<meta name="description">` dans `dist/` (155 caractères au plus). Retour arrière : `git revert` du commit.
