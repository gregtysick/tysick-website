# Deployment Notes

## Production

- Domain: `tysick.com`
- Host: Namecheap shared hosting / cPanel
- Document root: `/home/beaufgfv/tysick.com`
- Role: root-domain gateway for Greg's personal site surfaces

## Deploy Flow

Use cPanel Git Version Control to deploy `main`. The `.cpanel.yml` file copies everything in `site/` to the production document root.

