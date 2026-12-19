# eb-callback

Page de rebond pour la liaison Enable Banking de mon agrégateur bancaire local.

Enable Banking refuse `localhost` comme URL de redirection. Cette page statique (GitHub Pages, HTTPS) reçoit
`?code=…&state=…` après le consentement et renvoie aussitôt le navigateur vers `http://127.0.0.1:8788/consent/callback`,
où la commande `sync link` attend sur le PC.

- Aucun secret, aucun stockage, aucune requête vers un tiers (CSP `default-src 'none'`).
- Le code seul est inutile : l'échanger contre une session exige un JWT signé avec une clé privée qui reste sur le PC.
- [Politique de confidentialité](https://niaramaro.github.io/eb-callback/privacy.html) et [conditions d'utilisation](https://niaramaro.github.io/eb-callback/terms.html) de l'application, exigées par Enable Banking.
