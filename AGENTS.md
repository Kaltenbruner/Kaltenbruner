# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** — a GitHub profile README. It contains a single `README.md` file (in Russian) with social media links, language/tool badges, and a to-do list. There are no applications, services, build systems, or dependencies.

### Lint

```bash
markdownlint README.md
```

Note: `markdownlint` will report many warnings about inline HTML (`MD033`) and line length (`MD013`). These are expected because the README uses inline HTML for social media icons and badge images, which is standard for GitHub profile READMEs.

### Preview

```bash
grip README.md 0.0.0.0:8080
```

This renders the README with GitHub-style CSS at `http://localhost:8080/`. Requires network access to download GitHub stylesheets on first run (cached afterward in `~/.grip/cache-*`).
