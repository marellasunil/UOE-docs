# Universal Observability Engine — Website & Documentation

Public project homepage and documentation, designed for GitHub Pages.

The homepage is dependency-free static HTML. The docs/ directory provides a starting point for the documentation site; documentation can later migrate to a static documentation generator without changing the domain.

## Local preview
Run `python3 -m http.server 8000` from this repository and open http://localhost:8000.

## Publishing
In Settings → Pages, select **Deploy from a branch**, `main`, and `/(root)`.
The intended custom subdomain is `uoe.marellasunil.com`. Verify and configure it in GitHub Pages settings and add a DNS CNAME for `uoe` to `marellasunil.github.io`. Do not modify the apex or existing subdomains. Enable HTTPS after certificate provisioning.

Core project: https://github.com/marellasunil/Universal-Observability-Engine
