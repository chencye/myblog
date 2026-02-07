# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Development
pnpm run docs:dev          # Start dev server
pnpm run docs:clean-dev    # Start dev server with clean cache
pnpm run docs:build        # Build for production (output: docs/.vuepress/dist)
pnpm run docs:update-package  # Update VuePress packages
```

## Architecture

This is a VuePress 2 blog using `@vuepress/plugin-blog` with the default theme and Vite bundler.

### Key Files

- `docs/.vuepress/config.js` - Main VuePress configuration (theme, plugins, blog settings)
- `docs/.vuepress/client.js` - Client-side config registering custom layouts

### Content Structure

- `docs/posts/` - Blog articles (markdown files with frontmatter)
- Articles use frontmatter: `title`, `author`, `date`, `category[]`, `tag[]`, `excerpt`, `sticky` (number for pinning), `archive` (boolean to exclude from article list)

### Custom Layouts

Located in `docs/.vuepress/layouts/`:
- `Article.vue` - Article listing page
- `Category.vue` - Category listing/filtering
- `Tag.vue` - Tag listing/filtering
- `Timeline.vue` - Chronological article view

All layouts extend `@vuepress/theme-default/layouts/Layout.vue` and use the shared `ArticleList.vue` component.

### Blog Plugin Configuration

The blog plugin in `config.js` defines:
- Article filter: only files in `posts/` directory
- Category types: `category` and `tag` (from frontmatter arrays)
- Page types: `article` (sorted by sticky then date) and `timeline` (date-filtered, chronological)

## Deployment

GitHub Actions workflow (`.github/workflows/deploy-docs.yml`) deploys to `gh-pages` branch on push to `main`.
