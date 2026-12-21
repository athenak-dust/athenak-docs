# AthenaK documentation

User-facing documentation for [AthenaK](https://github.com/IAS-Astrophysics/athenak),
built with the help of AI using [Sphinx](https://www.sphinx-doc.org/) and the
[Furo](https://pradyunsg.me/furo/) theme. This site is intended to replace the
project's GitHub wiki.

This fork adds the pages of the dust module (the `dust` branch of
[athenak-dust/athenak](https://github.com/athenak-dust/athenak)). Its site is hosted on
GitHub Pages: <https://athenak-dust.github.io/athenak-docs/>; the upstream site is
<https://ias-astrophysics.github.io/athenak-docs/>.

## Building locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

sphinx-build -b html source build/html
```

Then open `build/html/index.html` in a browser. Alternatively, use `make html`.

## Continuous integration

The [`Docs` workflow](.github/workflows/docs.yml) runs on every push and pull request:

- **Build (strict)**: builds the site with `sphinx-build -W --keep-going`, so any
  Sphinx warning fails the check and broken docs cannot be merged.
- **Deploy**: on `main`, the built site is published to GitHub Pages.
