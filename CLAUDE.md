# CLAUDE.md

This file provides context for Claude Code when working in this repository.

## Project Overview

This repo contains Markdown source files for SparkPost support articles published at https://www.sparkpost.com/docs. Articles are synced to a WordPress backend via Travis CI on merges to `master`.

## Repository Structure

```
articles/          # All support article content
  <category>/
    index.md       # Category metadata (title, description)
    <slug>.md      # Individual article files
    media/
      <slug>/      # Images for that article
bin/               # Build and deployment scripts
  bootstrap.sh     # Install dependencies (Mac only)
  deploy-categories.sh
  deploy-articles.sh
  clear-data.sh
  markdown.js      # Markdown to HTML conversion
  handle-images.js # Image processing
export/            # Desk.com to Markdown migration tool
redirects/         # URL redirect configuration
.github/           # CONTRIBUTING.md
```

### Article Categories

- `api/` - API documentation
- `billing/` - Billing info
- `deliverability/` - Deliverability guides
- `faq/` - Frequently asked questions
- `getting-started/` - Onboarding guides
- `integrations/` - Third-party integrations
- `my-account-and-profile/` - Account management
- `reporting/` - Reporting features
- `tech-resources/` - Technical resources
- `user-guide/` - User guides

## Article Format

Every article is a Markdown file with YAML front matter at the top:

```yaml
title: "Article Title"
description: "A brief description of the article."
```

The rest of the file is standard Markdown content.

### URL Structure

URLs are derived from folder and filename:
- `articles/integrations/using-heroku.md` → `https://www.sparkpost.com/docs/integrations/using-heroku`

### Adding Media

Place images in `articles/<category>/media/<slug>/` and reference them in the article:

```markdown
![alt text](media/<slug>/image.png)
```

## Build & Deployment

- CI/CD is handled by **Travis CI** (`.travis.yml`)
- On push to `master`: categories and articles are synced to WordPress
- Build tools use **Node.js** (installed via nvm) and **WP-CLI**
- `bin/package.json` manages Node.js dependencies for the build scripts

### Local Development

Install dependencies (Mac only):
```bash
./bin/bootstrap.sh
```

Deploy locally to a WordPress instance:
```bash
export WP_DEVELOPMENT="/path/to/wordpress"
export WP_USER="your@email.com"
./bin/deploy-categories.sh && ./bin/deploy-articles.sh
```

Clear all imported data:
```bash
./bin/clear-data.sh
```

## Key Conventions

- Article filenames become URL slugs — use lowercase, hyphen-separated names
- Each category folder must have an `index.md` with category metadata
- Media for an article lives in `media/<article-slug>/` within its category folder
- No automated test suite; validation happens via Travis CI build
- Contributing guidelines: see `.github/CONTRIBUTING.md`
