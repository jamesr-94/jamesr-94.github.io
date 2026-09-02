# jamesr-94.github.io

Source for my projects site, built with [Hugo](https://gohugo.io) and deployed to
GitHub Pages by GitHub Actions on every push to `main`.

## Local development

Requires **Hugo extended 0.162.1** (matching `.github/workflows/pages.yml`).

```
hugo server      # http://localhost:1313
hugo --gc --minify   # one-off build into public/
```

## Layout

| Path | What's in it |
|---|---|
| `hugo.toml` | Site name, tagline, bio, `baseURL`. Everything renameable lives here. |
| `content/projects/` | One Markdown file per project. |
| `layouts/` | Custom templates — no theme, no submodules. |
| `assets/css/main.css` | The whole stylesheet. `--accent` drives the colour. |

## Adding a project

Drop a file in `content/projects/`:

```yaml
---
title: "Name"
summary: "One line for the card."
status: "in progress"   # or: shipped, archived
weight: 50              # controls order, low first
date: 2026-01-01
tech: ["Godot", "GDScript"]
links:
  repo: ""              # empty values render nothing
  demo: ""
---
```

## Moving to a custom domain

1. Change `baseURL` in `hugo.toml`.
2. Add `static/CNAME` containing the domain.
3. Point DNS at GitHub Pages.

All internal links are relative, so nothing else needs touching.
