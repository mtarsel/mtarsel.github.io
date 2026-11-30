# mtarsel.github.io

Source for https://mtarsel.github.io, a one-page personal site.

The site is plain HTML and CSS in `site/`, with no generator and no
JavaScript. Every push to `master` that touches `site/` runs
`.github/workflows/pages.yml`, which uploads `site/` and deploys it with
GitHub's Pages actions.

To preview locally:

    python3 -m http.server -d site 8000
