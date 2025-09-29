# Changelog

All notable changes to the Cognitive Hugo theme will be documented in this file.

## [1.2.0] - 2025-09-29

### ✨ RSS Feed Enhancement
- **RSS Subscription System**: Added comprehensive RSS feed support with visual subscription options
- **RSS Configuration**: New `params.rss` configuration section with customizable display options
- **RSS Icons**: Added RSS icon SVG asset with proper orange styling (#ff6600)
- **Header RSS**: RSS subscription link in header navigation (configurable)
- **Footer RSS**: RSS subscription button in footer with hover effects
- **Sidebar RSS Widget**: New RSS widget showing main feed and category/tag specific feeds
- **Taxonomy RSS**: RSS subscription buttons on category and tag pages
- **RSS Styling**: Comprehensive CSS styling for all RSS elements with responsive design

### 🔧 RSS Features
- RSS autodiscovery already implemented (maintained existing functionality)
- Category-specific RSS feeds (`/categories/{category}/index.xml`)
- Tag-specific RSS feeds (`/tags/{tag}/index.xml`)
- Main site RSS feed (`/index.xml`)
- Posts-only RSS feed (`/posts/index.xml`)
- Configurable RSS descriptions and display options

### 📁 File Changes
- `static/images/rss.svg`: New RSS icon asset
- `layouts/partials/header.html`: Added RSS link in header
- `layouts/partials/footer.html`: Added RSS subscription section
- `layouts/partials/widgets/rss.html`: New RSS subscription widget
- `layouts/partials/sidebar.html`: Include RSS widget
- `layouts/taxonomy/category.html`: Added RSS subscription button
- `layouts/taxonomy/tag.html`: Added RSS subscription button
- `static/css/style.css`: Added comprehensive RSS styling
- `exampleSite/hugo.toml`: Added RSS configuration examples

## [1.1.0] - 2025-09-29

### 🎨 Design Overhaul
- **BREAKING**: Transformed theme from sidebar-based to single-column layout for a cleaner, more modern aesthetic
- Redesigned layout inspired by minimal blog designs like thebamboobody.es/blog
- Updated color scheme to neutral grays and muted tones for better readability

### ✨ Visual Improvements
- **Header**: Added subtle gray background (`#f1f2f6`) for visual separation
- **Typography**: Increased post title sizes and improved font weights for better hierarchy
- **Post Cards**: Replaced boxed cards with clean border-separated entries
- **Layout**: Reduced container width from 1200px to 800px for optimal reading experience
- **Home Page**: Changed from centered to left-aligned layout with improved spacing

### 🔧 Layout Changes
- **Container**: Simplified from grid-based sidebar layout to single-column design
- **Sidebar**: Hidden by default, can be re-enabled with `showSidebar = true` parameter
- **Responsive**: Maintained responsive design while simplifying layout structure

### 🐛 Bug Fixes
- **Navigation**: Removed duplicate "About" link from header (was appearing twice)
- **Color Variables**: Updated CSS custom properties for consistent theming

### 📁 File Changes
- `static/css/style.css`: Major redesign with new color scheme and layout
- `layouts/_default/baseof.html`: Made sidebar conditional based on site parameters
- `layouts/partials/header.html`: Removed hardcoded secondary navigation
- `CLAUDE.md`: Updated with new development commands and architecture notes

### 🔄 Migration Notes
- Existing sites using the sidebar can re-enable it by adding `showSidebar = true` to site params
- Color scheme changes may require custom CSS adjustments if site-specific styling was applied
- Layout is now optimized for content-focused blogs rather than feature-rich sites

## [1.0.0] - 2024-08-05

### 🎉 Initial Release
- Clean, modern Hugo theme with sidebar layout
- Responsive design with mobile-first approach
- Category and tag support with taxonomy pages
- Hugo modules support for easy installation
- SEO-friendly structure with proper meta tags
- Fast loading with minimal JavaScript