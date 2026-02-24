# AnalogHub Content

Content repository for [AnalogHub](https://analoghub.ie) — a technical blog about analog circuit design.

This repo contains all articles (as Markdown with YAML frontmatter) and images served on the site. The main application repo consumes this as a git submodule.

## Structure

```
articles/
  categories.yaml       ← category definitions
  Circuits/             ← articles per category
  Layout/
  ...
images/                 ← all images referenced by articles
dates.yaml              ← fallback dates for migrated articles
scripts/                ← CI validation scripts
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for details on article format and submission process.
