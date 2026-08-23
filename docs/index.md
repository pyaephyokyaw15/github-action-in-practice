# GitHub Actions in Practice

A hands-on repo for learning GitHub Actions: a small Python calculator with
tests, a CI workflow that lints/tests it across a Python version matrix, and
this documentation site itself — built with [MkDocs](https://www.mkdocs.org/)
and deployed to GitHub Pages by a second workflow.

## Where to look

- [`calc.py`](https://github.com/pyaephyokyaw15/github-action-in-practice/blob/main/calc.py)
  / [`test_calc.py`](https://github.com/pyaephyokyaw15/github-action-in-practice/blob/main/test_calc.py) —
  the demo code under test.
- [`.github/workflows/ci.yml`](https://github.com/pyaephyokyaw15/github-action-in-practice/blob/main/.github/workflows/ci.yml) —
  lint + test on push/PR, matrixed across Python 3.10–3.12.
- [`.github/workflows/pages.yml`](https://github.com/pyaephyokyaw15/github-action-in-practice/blob/main/.github/workflows/pages.yml) —
  builds this MkDocs site and deploys it to GitHub Pages.
- [GitHub Actions Notes](notes.md) — the running set of learning notes
  behind all of the above.
