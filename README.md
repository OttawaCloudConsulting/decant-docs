# Decant documentation

[Start here](docs/index.md) for installation and operations. The [application repository](https://github.com/OttawaCloudConsulting/decant-server) contains the source and engineering constraints.

## Preview a change

Use a Python virtual environment. Run these commands from this repository.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
mkdocs build --strict
mkdocs serve
```

Open the local address printed by MkDocs. Keep operator guides in `docs/`, add pages to the navigation in `mkdocs.yml` and link the corresponding application change in the pull request. Check commands against the intended Decant version. Tag this repository at supported application releases to retain the matching guides.

## Publication

The workflow builds and checks links on pull requests and pushes to main. Deployment requires a public repository, GitHub Pages configured for GitHub Actions and a manual run on main with **Publish** selected. Check the generated site and examples before publishing. Keep internal plans, private assessments and incident details out of this repository.
