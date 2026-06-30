# Repository Agent Instructions

This repository contains the root-domain gateway site for `tysick.com`.

## Rules

- Treat `site/` as the only public deployable surface.
- Keep repository docs, migration notes, and agent instructions outside `site/`.
- Keep the root domain simple unless Greg chooses a stronger long-term purpose for `tysick.com`.

## Deployment

- Production target: Namecheap cPanel document root `/home/beaufgfv/tysick.com`.
- Use `.cpanel.yml` to copy `site/` into the production document root when deploying through cPanel Git Version Control.

