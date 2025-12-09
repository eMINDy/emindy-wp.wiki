# Architecture & Data Model

This page explains how the eMINDy WordPress system is structured and how content is modeled in the database.

---

## High-level architecture

The system is intentionally split into two layers:

1. **Core Plugin – `emindy-core`**
   - Owns the **data model** and business logic:
     - Custom Post Types (CPTs)
     - Taxonomies
     - Meta fields
     - Shortcodes
     - Assessments (e.g. PHQ-9)
     - Schema (JSON-LD)
     - Content injection
     - Newsletter and basic analytics

2. **Child Theme – `emindy`**
   - Owns the **presentation layer**:
     - Templates (block templates and template parts)
     - Patterns
     - Global styles (theme.json)
     - Dark mode and RTL support
     - Front-end UX and layout

This separation allows the core plugin to be reused on other themes if needed, while the child theme focuses on eMINDy’s visual identity.

---

## Custom Post Types (CPTs)

The core plugin registers three main CPTs:

- **`em_exercise`**  
  For guided practices, worksheets, step-by-step exercises.

- **`em_video`**  
  For video-based content (guided breathing, psychoeducation, courses).

- **`em_article`**  
  For written content, explanations, or companion articles.

All CPTs are:

- Public (queryable on the front-end)
- Integrated with Polylang (EN-first, other languages as translations)
- Integrated with Rank Math SEO

---

## Taxonomies

### `em_topic` (custom taxonomy)

- Shared across CPTs (e.g. stress, anxiety, depression, self-esteem).
- Used for:
  - Navigation and filters
  - Related content logic (e.g. `[em_related]`)
  - SEO structure (topic hubs, sitemaps)

---

## Meta fields

Some important meta fields include:

- **`em_chapters_json`** (for `em_video`)
  - Stores video chapters as a JSON array of objects, e.g.:

    ```json
    [
      { "t": 0, "label": "Introduction" },
      { "t": 60, "label": "Breathing Exercise" }
    ]
    ```

  - Consumed by the `[em_video_chapters]` shortcode and by schema.

- Assessment-related meta (e.g. PHQ-9 results, score, timestamp)  
  - Used to generate non-diagnostic, supportive result pages.
  - Must be handled with privacy and YMYL considerations.

- Structural meta for exercises/videos (e.g. difficulty, estimated time, required materials)  
  - Helps the player and schema (HowTo).

> Exact meta keys live in the plugin’s `class-emindy-cpt.php` and related helper classes.

---

## Internationalization (Polylang model)

- The **default language** is **English (EN)**.
- All content is authored in EN first, and other languages are stored as **translations**.
- CPTs and pages are linked via Polylang language relationships.
- A Polylang meta copy hook ensures that structural fields (e.g. chapters JSON, exercise structure) are **copied** into new translations to avoid manual duplication.

This EN-first approach keeps the data model clean while supporting up to 11+ languages.

---

## Schema & SEO model (high level)

- **Exercises (`em_exercise`)**  
  Output **HowTo** schema:
  - Name, description, estimated time
  - Steps derived from exercise structure
  - Optional supplies/equipment

- **Videos (`em_video`)**  
  Output **VideoObject** schema:
  - Name, description, thumbnail URL
  - Duration, upload date
  - Chapters from `em_chapters_json`
  - Association with YouTube video ID

- **Articles (`em_article`)**  
  Use Article/BlogPosting schema via Rank Math, plus custom tweaks if needed.

The plugin integrates with **Rank Math** to avoid conflicting schema and to respect YMYL constraints.

---

## Content injection (auto shortcodes)

The plugin automatically injects shortcodes into content via `the_content` filter:

- For `em_exercise`:
  - Prepend the exercise player: `[em_player]`

- For `em_video`:
  - Append the video chapters block: `[em_video_chapters]`

This keeps the editor experience clean (no need to manually insert these shortcodes) while ensuring consistency across the site.

---

## Next steps

- For implementation details of the plugin:  
  → [eMINDy Core Plugin](eMINDy-Core-Plugin)

- For implementation details of templates and styles:  
  → [eMINDy Child Theme](eMINDy-Child-Theme)
