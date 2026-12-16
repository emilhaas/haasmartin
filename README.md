# haasmartin.com

Private website project (not NEST, not MOA).
Target: https://haasmartin.com (custom domain, registered 16.12.2026 for 3 years), hosted on GitHub Pages from a NEW repo under the emilhaas account.

Do NOT push to the repo emilhaas/emilhaas.github.io: that serves the existing site Ruinas de Valdés.

## Status
- [ ] Decide what the site is for
- [x] Register haasmartin.com (bought 16.12.2026, 3 years)
- [ ] Create new GitHub repo (e.g. emilhaas/haasmartin.com) and enable Pages
- [ ] Point DNS to GitHub Pages + add CNAME file

## Notes

## Subdomain plan (16.12.2026)
| Subdomain | Serves | DNS |
|---|---|---|
| emil.haasmartin.com | existing site Ruinas de Valdés (repo emilhaas/emilhaas.github.io, branch master, Jekyll) | CNAME emil -> emilhaas.github.io |
| leo.haasmartin.com | new project, local folder /opt/data/projects/leo.haasmartin.com | CNAME leo -> emilhaas.github.io (repo emilhaas/leohaas) |

Notes:
- GitHub user "LeoHaas" already exists (created 2021, Portuguese repos) — probably not ours, so leohaas.github.io is likely unavailable.
- Valdés switch needs: CNAME file "emil.haasmartin.com" in repo root + url in _config.yml -> https://emil.haasmartin.com. Old emilhaas.github.io links then redirect.

## Status 16.12.2026
- GoDaddy DNS. TXT verification records exist for haasmartin.com, leo, emil.
- leo: repo emilhaas/leohaas pushed; still needs Pages enabled + CNAME leo -> emilhaas.github.io.
- emil / Valdés: ON HOLD — Lukas decides later whether Valdés is integrated into emil.haasmartin.com. Don't touch the Valdés repo until then.
