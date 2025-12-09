# Welcome to the eMINDy WordPress Wiki

This wiki documents the WordPress codebase behind the **eMINDy** mental wellness platform.  
The repository contains:

- The **eMINDy child theme** (`wp-content/themes/emindy`)
- The **eMINDy core plugin** (`wp-content/plugins/emindy-core`)

Together, they power a calm, multilingual, accessibility-focused mental wellness site with exercises, videos, assessments, and supporting pages.

---

## What this wiki is for

- Give contributors (and AI agents) a clear map of the system
- Document the **architecture**, **content model**, and **coding standards**
- Describe the **local development environment**
- Explain the **release process** for the theme and plugin
- Capture the **roadmap**, **quality gates**, and **agentic rules**

If you’re new here, start with:

1. [Environment & Local Setup](Environment-&-Local-Setup)
2. [Architecture & Data Model](Architecture-&-Data-Model)
3. [eMINDy Core Plugin](eMINDy-Core-Plugin)
4. [eMINDy Child Theme](eMINDy-Child-Theme)
5. [Release Process](Release-Process)
6. [Agentic Development Guide](Agentic-Development-Guide)

---

## Repository scope (high level)

- **emindy core plugin**  
  Handles custom post types, taxonomies, shortcodes, schema output, assessments (e.g. PHQ-9), content injection, simple analytics, and newsletter endpoints.

- **emindy child theme**  
  Handles all presentation: templates, patterns, styles, dark mode, RTL support, and front-end integration with plugin features.

The live site **does not deploy directly** from this repository. Instead, the theme and plugin are packaged into ZIP files and uploaded to the production WordPress site.

---

## Design & product principles

- Calm, supportive mental-health tone (non-clinical, plain language)
- Multilingual (EN-first with Polylang translations)
- Strong focus on:
  - Accessibility (WCAG 2.2 friendly)
  - Performance (caching, optimized assets)
  - SEO & Schema (Rank Math, JSON-LD)
  - Safety & YMYL requirements

---

## Where to go next

- For how to run the project locally:  
  → [Environment & Local Setup](Environment-&-Local-Setup)

- For how data is structured (CPTs, taxonomies, meta):  
  → [Architecture & Data Model](Architecture-&-Data-Model)

- For implementation details of the plugin:  
  → [eMINDy Core Plugin](eMINDy-Core-Plugin)

- For implementation details of the theme:  
  → [eMINDy Child Theme](eMINDy-Child-Theme)

- For versioning, packaging, and production updates:  
  → [Release Process](Release-Process)

- For how AI agents should work on this repo:  
  → [Agentic Development Guide](Agentic-Development-Guide)
