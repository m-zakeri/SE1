# Software Engineering Course

This repository contains the source of the **Software Engineering** course website, built with [MkDocs](https://www.mkdocs.org/) and the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme.

The structure intentionally follows the style of the companion **Compiler Design** course site: a concise home page, announcements, lecture notes, assignments, projects, a calendar, and GitHub-based collaboration.

## Local development

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
mkdocs serve
```

Open `http://127.0.0.1:8000/`.

## Build

```bash
mkdocs build --strict
```

The generated static site is written to `site/`.

## Deployment

Push to `main` or `master`. The included GitHub Actions workflow builds the site and deploys it to the `gh-pages` branch. In the repository settings, configure GitHub Pages to publish from the `gh-pages` branch if it is not detected automatically.

## Before publishing

Update the following values if your repository name or semester differs:

- `site_url`, `repo_url`, `repo_name`, and `edit_uri` in `mkdocs.yml`.
- Course logistics and assessment percentages in `docs/course/syllabus.md`.
- Semester dates in `docs/calendar/index.md`.
- Announcement entries in `docs/announcements.md`.

## License

Add your preferred license file if you want to grant explicit reuse rights. Course materials remain under the copyright notice in `mkdocs.yml` unless you replace it.
