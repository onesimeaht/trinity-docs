# Trinity — Documentation DevOps

Site de documentation du projet Trinity (partie DevOps), construit avec [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

Les pages sont dans [`docs/`](docs/). Le site est publié automatiquement sur GitHub Pages à chaque push sur `main`
(workflow [`.github/workflows/docs.yml`](.github/workflows/docs.yml)).

## Lancer en local

```bash
pip install -r requirements.txt
mkdocs serve        # http://127.0.0.1:8000
```
