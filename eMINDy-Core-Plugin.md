# eMINDy Core Plugin

The **eMINDy Core** plugin provides the custom functionality behind the eMINDy mental wellness platform.

It is responsible for:

- Custom post types and taxonomies
- Shortcodes and dynamic content
- Schema (JSON-LD) for exercises and videos
- Assessments (e.g. PHQ-9)
- Content injection
- Simple analytics and newsletter integration

---

## Features

### 1. Custom Post Types & Taxonomy

- `em_exercise` – guided practices and exercises
- `em_video` – video-based content
- `em_article` – supporting articles
- `em_topic` taxonomy – shared topic classification

See [Architecture & Data Model](Architecture-&-Data-Model) for more details.

---

### 2. Shortcodes

Key shortcodes provided by the plugin:

- **`[em_player]`**  
  Renders the exercise player UI for `em_exercise` posts:
  - Stepper/sections
  - Optional timers
  - Supportive messages and safety reminders

- **`[em_video_chapters]`**  
  Renders a chapter list for `em_video` posts based on `em_chapters_json` meta:
  - Clickable chapter links
  - Sync with YouTube player where applicable

- **`[em_phq9]`**  
  Renders the PHQ-9 self-assessment:
  - 9 questions with Likert-style answers
  - Score calculation
  - Non-diagnostic feedback and disclaimers
  - Optional result routing (e.g. suggested content)

- **(Planned / Extended)**  
  - `[em_related]` – related content based on topics
  - `[em_newsletter]` – newsletter signup form

Shortcodes are implemented in `includes/class-emindy-shortcodes.php` (and related helpers).

---

### 3. Content Injection

The plugin automatically injects certain shortcodes into post content:

- For `em_exercise`:
  - `the_content` is **prefixed** with `[em_player]`
- For `em_video`:
  - `the_content` is **appended** with `[em_video_chapters]`

This behavior lives in a content-inject helper class and is applied with a filter at a specific priority to play nicely with other plugins.

---

### 4. Schema (JSON-LD)

The plugin outputs structured data to support SEO and rich results:

- **HowTo schema** for exercises:
  - Uses exercise meta fields for steps and estimated duration.
- **VideoObject schema** for videos:
  - Uses YouTube ID, duration, upload date, and chapters.

Integration is designed to be **compatible with Rank Math**:

- Avoids duplicating schema types already emitted by Rank Math.
- Can be toggled or adjusted via filters if needed.

---

### 5. Assessments (PHQ-9 and beyond)

The plugin implements self-assessment logic:

- PHQ-9 questionnaire (`[em_phq9]`)
- Score calculation and non-diagnostic interpretation
- Supportive copy that:
  - Avoids clinical language
  - Encourages self-care and professional help when needed
  - Respects YMYL and platform safety rules

Additional assessments (e.g. GAD-7) can be added following the same pattern.

---

### 6. Newsletter & Analytics

The plugin provides:

- A simple newsletter subscription endpoint (or integration point) that can be wired to an external email service.
- Lightweight analytics hooks for key actions, such as:
  - Exercise started/completed
  - Assessment submitted
  - Newsletter form submitted

Implementation details may vary based on the chosen email/analytics stack.

---

## File structure (high-level)

Example layout (subject to change as the plugin evolves):

```text
wp-content/plugins/emindy-core/
  emindy-core.php
  includes/
    class-emindy-cpt.php
    class-emindy-taxonomy.php
    class-emindy-shortcodes.php
    class-emindy-schema.php
    class-emindy-assessments.php
    class-emindy-content-inject.php
    class-emindy-newsletter.php
    class-emindy-analytics.php
    ...
  languages/
    emindy-core-en_US.po
    ...

Coding standards

Follow WordPress coding standards (PHP, JS, CSS).

Wrap all user-facing strings in translation functions (__, _e, _x, etc.).

Ensure all features degrade gracefully when dependencies are missing (e.g. Rank Math, Polylang).

Related documentation

Architecture & Data Model

eMINDy Child Theme

Shortcodes & Dynamic Content
 (planned page)

Agentic Development Guide