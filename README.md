# Pytincture website

Static Pytincture release website, served by Apache on Fly.io. The framework
and Lambda commands are documented in the linked, versioned framework guides.

## Preview locally

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory htdocs
```

Open http://127.0.0.1:8080. No Python web framework is needed for this site.
`htdocs/index.html`, `htdocs/css/pytincture-framework.css` and
`htdocs/js/pytincture-site.js` contain the page, styles and interactions.

## Release and deployment

Preview the release content locally. Match the site's installation command
to the published PyPI version and check that the documentation links resolve
at the corresponding GitHub tag. Use the existing `fly.toml` and `Dockerfile`
with `fly deploy`.
The container serves the static `htdocs` directory using `apache.conf`; it does
not run FastAPI. Keep the previous deployment available for rollback.

Verify the desktop/mobile navigation, installation copy button, code tabs,
release links and Lambda documentation link after deployment.
