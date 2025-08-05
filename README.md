# Cognitive Hugo Theme

A clean and modern Hugo theme with sidebar layout, responsive design, and support for categories and tags. Perfect for blogs focused on knowledge work, security, AI, and technical content.

## Features

- **Clean, modern design** with focus on readability
- **Sidebar layout** with configurable widgets
- **Responsive design** that works on all devices
- **Category and tag support** for content organization
- **Pagination** with customizable posts per page
- **SEO-friendly** structure with proper meta tags
- **Fast loading** with minimal JavaScript
- **Hugo modules support** for easy installation and updates

## Quick Start

### Prerequisites

- Hugo Extended version 0.87.0 or higher
- Go 1.18 or higher (for Hugo modules)

### Installation

#### Option 1: Hugo Modules (Recommended)

1. Initialize your site as a Hugo module:
   ```bash
   hugo mod init github.com/yourusername/yoursite
   ```

2. Add the theme to your `hugo.toml`:
   ```toml
   [module]
   [[module.imports]]
   path = "github.com/fred/cognitive-theme"
   ```

3. Update your modules:
   ```bash
   hugo mod get -u
   ```

#### Option 2: Git Submodule

1. Add the theme as a git submodule:
   ```bash
   git submodule add https://github.com/fred/cognitive-theme.git themes/cognitive
   ```

2. Add the theme to your `hugo.toml`:
   ```toml
   theme = "cognitive"
   ```

## Configuration

### Basic Configuration

Add these settings to your `hugo.toml`:

```toml
baseURL = 'https://yoursite.com'
languageCode = 'en-us'
title = 'Your Site Title'
paginate = 5

[taxonomies]
  category = 'categories'
  tag = 'tags'

[params]
  description = "Your site description"
  author = "Your Name"
  homeTitle = "Your Site"
  homeDescription = "Your tagline"
  showRelated = true
  showPoweredBy = true
  footerText = "All rights reserved."
  mainSections = ["posts"]
  
  [params.sidebar]
    showRecentPosts = true
    showCategories = true
    showTags = true

[menu]
  [[menu.main]]
    name = "Home"
    url = "/"
    weight = 1
  [[menu.main]]
    name = "Categories"
    url = "/categories/"
    weight = 2
  [[menu.main]]
    name = "Tags"
    url = "/tags/"
    weight = 3
```

### Content Structure

Create your content in the `content/posts/` directory:

```markdown
---
title: "Your Post Title"
date: 2024-01-15T10:00:00Z
draft: false
categories: ["Technology", "Security"]
tags: ["hugo", "theme", "blog"]
description: "A brief description of your post that appears in previews."
---

Your post content here...
```

## Customization

### Sidebar Widgets

The theme includes several sidebar widgets that can be enabled/disabled:

- **Recent Posts**: Shows the latest posts
- **Categories**: Lists all categories with post counts
- **Tags**: Displays tags as clickable buttons

### Styling

The theme uses a clean, minimal design with:
- System font stack for optimal readability
- Responsive layout that adapts to all screen sizes
- Clean typography and spacing
- Subtle colors and minimal visual clutter

## Content Organization

### Categories
Use categories for broad topic groupings:
```yaml
categories: ["Technology", "Security", "AI"]
```

### Tags
Use tags for specific topics and keywords:
```yaml
tags: ["hugo", "golang", "web-development", "responsive-design"]
```

### Post Descriptions
Always include a description in your post front matter. This is used for:
- Home page post previews
- SEO meta descriptions
- Social media sharing

## Development

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/fred/cognitive-theme.git
   ```

2. Create a test site:
   ```bash
   hugo new site test-site
   cd test-site
   ```

3. Add the theme:
   ```bash
   ln -s /path/to/cognitive-theme themes/cognitive
   ```

4. Copy example configuration and content, then run:
   ```bash
   hugo server -D
   ```

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This theme is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.

## Support

- [GitHub Issues](https://github.com/fred/cognitive-theme/issues)
- [Hugo Documentation](https://gohugo.io/documentation/)

## Changelog

### v1.0.0
- Initial release
- Clean sidebar layout
- Category and tag support
- Responsive design
- Hugo modules support
- Post description previews