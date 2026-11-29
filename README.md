# portafolio-respaldo

A copy of [florintodor.dev](https://florintodor.dev) served by GitHub Pages while
LaLiga's court-ordered blocks take down Cloudflare IPs in Spain during football
matches.

- The `gh-pages` branch is the built site. Every deploy of the portfolio
  ([FlorinTodor.github.io](https://github.com/FlorinTodor/FlorinTodor.github.io))
  replaces it with a single commit, so don't edit it by hand.
- A cron in the portfolio's Cloudflare Worker (`worker/respaldo.js`) points the
  domain's DNS here on Saturdays and Sundays from 11:00 to 02:00 (Madrid time),
  and at any other time when [hayahora.futbol](https://hayahora.futbol/) reports
  the domain's IPs as blocked.
- `certificado.yml` checks the HTTPS certificate every day: GitHub can only
  renew it while the domain points here.

---

# portafolio-respaldo (español)

Copia de [florintodor.dev](https://florintodor.dev) que sirve GitHub Pages
mientras los bloqueos de LaLiga tumban IPs de Cloudflare en España durante los
partidos.

- La rama `gh-pages` es la web ya construida. Cada despliegue del portafolio
  ([FlorinTodor.github.io](https://github.com/FlorinTodor/FlorinTodor.github.io))
  la sustituye por un único commit: no se edita a mano.
- Un cron del Worker de Cloudflare del portafolio (`worker/respaldo.js`) apunta
  aquí el DNS del dominio los sábados y domingos de 11:00 a 02:00 (hora de
  Madrid), y a cualquier otra hora si [hayahora.futbol](https://hayahora.futbol/)
  ve bloqueadas las IPs del dominio.
- `certificado.yml` revisa cada día el certificado HTTPS: GitHub sólo puede
  renovarlo mientras el dominio apunta aquí.
