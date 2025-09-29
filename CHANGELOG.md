# Changelog

All notable changes to the Cognitive Hugo theme will be documented in this file.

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