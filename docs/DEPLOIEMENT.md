# Publication de www.cooksbrad.fr

Le site est servi par le Worker Cloudflare `cooksbrad`. Le projet Cloudflare Pages du même nom et Vercel ne servent pas www.cooksbrad.fr. Fusionner sur `main` ne publie rien : la publication est manuelle et demande l'accord de Nadir.

## Réglages

| Réglage | Fichier | Valeur |
|---|---|---|
| Slash final des pages | `wrangler.jsonc` | `force-trailing-slash` |
| Page inconnue | `wrangler.jsonc` | `404-page` (sert `404.html`) |
| Date de compatibilité | `wrangler.jsonc` | `2026-11-20` |
| Adresse workers.dev et aperçus | `wrangler.jsonc` | désactivés |
| En-têtes de sécurité et de cache | `public/_headers` | chemins des pages avec slash final |

Les domaines `www.cooksbrad.fr` et `cooksbrad.fr`, le DNS et les redirections se gèrent dans Cloudflare, hors de ce dépôt.

## Publier

Depuis la racine, sur `main` à jour. L'accès Cloudflare vient de `npx wrangler login` ou de la variable `CLOUDFLARE_API_TOKEN`, jamais d'un fichier du dépôt. Si l'accès couvre plusieurs comptes, indiquer le bon avec `CLOUDFLARE_ACCOUNT_ID`.

```sh
npm ci
npm run build
npx wrangler@4 versions upload --dry-run
npx wrangler@4 versions upload --message "cookie-site main <commit>"
npx wrangler@4 versions deploy <identifiant-de-version>@100%
```

L'envoi (`upload`) ne change pas le site. Seule la dernière commande met la version en ligne. Ces deux commandes ne modifient ni les domaines ni le DNS.

## Contrôler

Attendre environ 30 secondes, puis vérifier que les pages du sitemap répondent 200, qu'une adresse inconnue répond 404 et que les en-têtes de sécurité sont présents.

## Revenir en arrière

`npx wrangler@4 versions list` donne les versions. Relancer `versions deploy` avec l'identifiant de la version précédente.
