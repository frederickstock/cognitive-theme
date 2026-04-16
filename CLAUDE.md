# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is "Cognitive", a Ghost theme designed for blogs focused on knowledge work, security, AI, and technical content. It features a clean, minimal single-column layout with optional sidebar functionality and tag support. Requires Ghost 5.0.0+.

## Theme Structure

```
cognitive-theme/
├── package.json          # Ghost theme manifest and custom settings
├── default.hbs           # Base layout (head, body wrapper, header, footer)
├── index.hbs             # Homepage — post list with optional hero header
├── post.hbs              # Single post with optional related posts
├── page.hbs              # Static pages (About, etc.)
├── tag.hbs               # Tag archive page
├── author.hbs            # Author archive page
├── error.hbs             # Error page (404, 500, etc.)
├── partials/
│   ├── header.hbs        # Site header with navigation and RSS link
│   ├── footer.hbs        # Site footer with RSS and copyright
│   ├── navigation.hbs    # Nav item partial (called once per item by Ghost)
│   ├── post-card.hbs     # Post summary card used in list views
│   ├── sidebar.hbs       # Sidebar with recent posts, tags, RSS widgets
│   └── pagination.hbs    # Pagination controls (prev/next/page info)
└── assets/
    ├── css/
    │   └── style.css     # Main stylesheet (plain CSS with custom properties)
    └── images/
        └── rss.svg       # RSS feed icon
```

## Development Commands

### Install the theme in Ghost

1. Zip the theme directory and upload via Ghost Admin → Design → Upload theme
2. Or symlink the directory into `content/themes/` in your Ghost installation

### Ghost CLI (local development)

```bash
# Start Ghost locally (run from your Ghost installation directory)
ghost start

# Restart after theme changes
ghost restart

# View logs
ghost log
```

### Theme validation

```bash
# Install Ghost Theme Validator
npm install -g gscan

# Validate the theme
gscan /path/to/cognitive-theme
```

## Key Ghost Concepts

### Template hierarchy

Ghost resolves templates in this order (most specific wins):

- `custom-{slug}.hbs` — matches a specific post/page slug
- `{type}-{tag-slug}.hbs` — e.g. `post-news.hbs` for posts tagged "news"
- `{type}.hbs` — `post.hbs`, `page.hbs`, `tag.hbs`, `author.hbs`
- `index.hbs` — homepage and fallback list template
- `default.hbs` — base layout (never rendered directly)

### Essential Handlebars helpers

| Helper | Description |
|--------|-------------|
| `{{ghost_head}}` | Required in `<head>` — injects SEO meta, RSS autodiscovery, card styles |
| `{{ghost_foot}}` | Required before `</body>` — injects Ghost member scripts |
| `{{navigation}}` | Renders nav items using `partials/navigation.hbs` |
| `{{pagination}}` | Renders pagination using `partials/pagination.hbs` |
| `{{#foreach posts}}` | Loop over posts with `@first`, `@last`, `@index` context |
| `{{#get "posts"}}` | Fetch additional posts (used for sidebar, related posts) |
| `{{#get "tags"}}` | Fetch tags (used for sidebar tag widget) |
| `{{asset "css/style.css"}}` | Fingerprinted asset URL |
| `{{body_class}}` | Ghost-generated body class for page type |
| `{{meta_title}}` / `{{meta_description}}` | SEO-aware title and description |
| `{{date format="MMMM D, YYYY"}}` | Moment.js formatted date |
| `{{plural N empty=".." singular=".." plural=".."}}` | Pluralization |
| `{{reading_time}}` | Auto-calculated reading time |
| `{{content}}` | Post HTML content |
| `{{excerpt words="30"}}` | Post excerpt truncated to N words |

### Post context helpers

Inside `{{#post}}` or `{{#foreach posts}}`:
- `{{title}}`, `{{url}}`, `{{content}}`, `{{excerpt}}`
- `{{date format="..."}}` — publication date
- `{{feature_image}}` — featured image URL
- `{{custom_excerpt}}` — manually set excerpt
- `{{reading_time}}` — e.g. "3 min read"
- `{{#primary_tag}}` — the first tag (used for "category" display)
- `{{#foreach tags}}` — all tags
- `{{#author}}` — post author block

### Tag context helpers

Inside `{{#tag}}`:
- `{{name}}`, `{{slug}}`, `{{description}}`, `{{url}}`
- `{{count.posts}}` — number of posts with this tag

### Site helpers

- `{{@site.title}}`, `{{@site.description}}`, `{{@site.url}}`
- `{{@site.locale}}` — site language code

### Custom theme settings (package.json → config.custom)

Accessed via `{{@custom.setting_name}}` in templates:

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `show_sidebar` | boolean | false | Enables sidebar column |
| `home_title` | text | "" | Custom homepage heading |
| `home_description` | text | "" | Custom homepage subheading |
| `show_related_posts` | boolean | true | Related posts section on post pages |

Configure these in Ghost Admin → Design → Customize.

## Configuration

### posts_per_page

Set in `package.json` under `config.posts_per_page` (currently 5).

### Navigation

Managed via Ghost Admin → Settings → Navigation. Items render through `partials/navigation.hbs` which receives `{{label}}`, `{{url}}`, and `{{current}}` per item.

### RSS

Ghost provides RSS automatically at `/rss/`. Tag feeds at `/tag/{slug}/rss/`. The theme links to these in the header, footer, and sidebar — no configuration needed.

## CSS Architecture

`assets/css/style.css` — single file, plain CSS with custom properties.

Key CSS variables (defined in `:root`):
- `--color-primary`, `--color-text`, `--color-background`, etc.
- `--font-family-base`, `--font-family-mono`
- `--spacing-xs` through `--spacing-3xl`
- `--border-radius`, `--shadow-sm`, `--shadow-md`

Notable classes:
- `.container.with-sidebar` — activates two-column grid layout (1fr 300px)
- `.post-content` / `.gh-content` — both scoped for post body styles
- `.post-summary` — post card in list views
- `.taxonomy-page` — tag/author archive header
- `.pagination` — prev/next navigation

Responsive breakpoints: 992px (padding), 768px (mobile layout).
