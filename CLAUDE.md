# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is "Cognitive", a Hugo theme designed for blogs focused on knowledge work, security, AI, and technical content. It features a clean, minimal single-column layout inspired by modern blog designs, with optional sidebar functionality and comprehensive category/tag support.

## Development Commands

### Local Development
```bash
# Test the theme with the example site
cd exampleSite
mkdir -p themes && ln -sf ../../ themes/cognitive
hugo server -D --port 1313

# Build the example site
cd exampleSite
hugo --cleanDestinationDir

# Create new content
hugo new posts/new-post.md
```

### Theme Testing
```bash
# Test theme installation as Hugo module
hugo mod get -u

# Initialize a new site for testing
hugo new site test-site
cd test-site
# Then link or install the theme
```

## Architecture

### Layout Structure
- `layouts/_default/baseof.html` - Base template with main layout structure
- `layouts/_default/single.html` - Individual post pages
- `layouts/_default/list.html` - List pages (categories, tags, homepage pagination)
- `layouts/index.html` - Homepage with recent posts
- `layouts/taxonomy/` - Category and tag taxonomy pages

### Layout System
The theme uses a clean, single-column layout by default for a minimal blog aesthetic. An optional sidebar system is available with three main widgets:
- Recent posts widget
- Categories widget
- Tags widget

The sidebar can be enabled by setting `showSidebar = true` in `params` and is controlled via `params.sidebar` configuration in `hugo.toml`.

### Assets Organization
- `assets/css/` - SCSS source files (processed by Hugo)
- `assets/js/` - JavaScript source files
- `static/css/` - Compiled CSS files
- `static/js/` - Static JavaScript files
- `static/images/` - Theme images and icons

### Content Structure
- Posts go in `content/posts/`
- Taxonomies: categories and tags are required in front matter
- Post descriptions are required for homepage previews and SEO

## Configuration Requirements

### Essential Hugo Configuration
```toml
paginate = 5

[taxonomies]
  category = 'categories'
  tag = 'tags'

[params]
  mainSections = ["posts"]

[params.sidebar]
  showRecentPosts = true
  showCategories = true
  showTags = true
```

### Required Front Matter
All posts must include:
```yaml
title: "Post Title"
date: 2024-01-15T10:00:00Z
description: "Brief description for previews and SEO"
categories: ["Category1", "Category2"]
tags: ["tag1", "tag2"]
```

## RSS Feed Configuration

The theme includes comprehensive RSS feed support with multiple subscription options.

### RSS Configuration Options
```toml
[params.rss]
  showInHeader = true           # Show RSS link in header navigation
  showInFooter = true           # Show RSS subscription link in footer
  showOnTaxonomyPages = true    # Show RSS buttons on category/tag pages
  description = "Subscribe to get the latest posts delivered to your RSS reader"

[params.sidebar]
  showRSS = true               # Show RSS widget in sidebar (when sidebar enabled)
```

### Available RSS Feeds
- **Main Feed**: `/index.xml` - All posts
- **Posts Feed**: `/posts/index.xml` - Posts only
- **Category Feeds**: `/categories/{category}/index.xml` - Category-specific
- **Tag Feeds**: `/tags/{tag}/index.xml` - Tag-specific

### RSS Features
- RSS autodiscovery for browsers and feed readers
- Visual RSS icons in header, footer, and sidebar
- Category and tag-specific subscription options
- Responsive design for mobile devices
- Configurable descriptions and display options

## Hugo Module Support

This theme supports Hugo modules. The module path is `github.com/fred/cognitive-theme` and requires Hugo Extended 0.87.0+ and Go 1.18+.