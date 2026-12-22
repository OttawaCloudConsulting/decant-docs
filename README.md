# Decant documentation

[Start here](docs/index.md) for installation and operations. The [application repository](https://github.com/OttawaCloudConsulting/decant-server) contains the source and engineering constraints.

## Preview a change

Use a Python virtual environment. Run these commands from this repository.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
zensical build --strict
zensical serve
```

Open the local address printed by Zensical. Keep operator guides in `docs/`, add pages to the navigation in `mkdocs.yml` and link the corresponding application change in the pull request. Check commands against the intended Decant version. Tag this repository at supported application releases to retain the matching guides.

## Site design

The site is built with [Zensical](https://zensical.org/) and follows the Decant Desktop design. `docs/stylesheets/decant.css` carries the colours, spacing and shadows from `web/src/style.css` in the application repository. Navigation icons live in `overrides/.icons/decant/`. Each page selects one with `icon` in its front matter. The stylesheet targets Zensical's markup, so check the site in light, dark and narrow layouts before raising the pinned version.

## Publication

The workflow builds and checks links on pull requests and pushes to main. Deployment requires a public repository, GitHub Pages configured for GitHub Actions and a manual run on main with **Publish** selected. Check the generated site and examples before publishing. Keep internal plans, private assessments and incident details out of this repository.
