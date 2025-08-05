---
title: "Customizing Your Site"
date: 2024-01-25T09:15:00Z
draft: false
categories: ["Tutorial", "Configuration"]
tags: ["customization", "configuration", "hugo", "setup"]
description: "Learn how to customize the Cognitive theme to match your site's needs and branding."
---

The Cognitive theme provides several customization options to make your site unique while maintaining its clean, professional appearance.

## Configuration Options

### Site Parameters

Customize your site's appearance through `hugo.toml`:

```toml
[params]
  description = "Your site description"
  author = "Your Name"
  homeTitle = "Custom Home Title"
  homeDescription = "Your unique tagline"
  showRelated = true
  showPoweredBy = false
  footerText = "© 2024 Your Name"
```

### Sidebar Configuration

Control which widgets appear in your sidebar:

```toml
[params.sidebar]
  showRecentPosts = true
  showCategories = true
  showTags = true
```

## Menu Customization

Create custom navigation menus:

```toml
[menu]
  [[menu.main]]
    name = "Portfolio"
    url = "/portfolio/"
    weight = 4
  [[menu.main]]
    name = "Contact"
    url = "/contact/"
    weight = 5
```

## Content Organization

### Categories vs Tags

Use categories for broad topics and tags for specific keywords:

- **Categories**: Technology, Writing, Personal
- **Tags**: hugo, golang, javascript, tutorial, review

### Post Descriptions

Always include meaningful descriptions:

```yaml
description: "A clear, concise summary that appears in previews and search results."
```

This approach ensures consistent, engaging post previews throughout your site.