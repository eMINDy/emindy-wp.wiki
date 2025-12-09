# Shortcodes & Dynamic Content

This page documents the shortcodes and dynamic content features provided by the **eMINDy Core** plugin, and how they are injected into post content.

The goals:

- Make it easy for editors (and AI agents) to use the right shortcodes.
- Document how automatic content injection works.
- Avoid surprising behaviors when content is rendered.

---

## Overview

The eMINDy Core plugin exposes several shortcodes:

- `[em_player]` – Exercise player for `em_exercise` posts.
- `[em_video_chapters]` – Chapter list for `em_video` posts.
- `[em_phq9]` – PHQ-9 self-assessment form.
- `[em_related]` – Related content (planned / optional).
- `[em_newsletter]` – Newsletter signup block (planned / optional).

On top of that, the plugin **auto-injects** some of these shortcodes into the content of specific post types via `the_content` filter.

---

## [em_player] – Exercise Player

### Purpose

Renders the main UI for guided exercises (CPT: `em_exercise`):

- Step-by-step flow (sections, prompts, reflections).
- Optional timers or progress indicators.
- Supportive copy in a calm, non-clinical tone.

### Basic usage

Although it’s usually auto-injected, you can explicitly add it:

```text
[em_player]
Typically, you do not need to insert this manually for em_exercise posts, because the plugin prepends it automatically (see Auto-Injection below).

Attributes (examples)
Exact attributes may evolve, but typical patterns include:

mode – rendering mode (e.g. full, compact).

show_title – show or hide exercise title.

show_steps – toggle step list visibility.

Example:

text
Copy code
[em_player mode="full" show_title="true"]
Check the shortcode handler in class-emindy-shortcodes.php for the authoritative list of attributes.

[em_video_chapters] – Video Chapters
Purpose
Renders a list of chapters for em_video posts, based on the em_chapters_json post meta.

Chapters are stored as JSON:

json
Copy code
[
  { "t": 0, "label": "Introduction" },
  { "t": 60, "label": "Breathing Exercise" },
  { "t": 300, "label": "Cool-down" }
]
Basic usage
text
Copy code
[em_video_chapters]
On em_video posts, this shortcode is automatically appended to the content (see Auto-Injection).

Behavior
Reads the em_chapters_json meta field.

Renders a list (e.g. vertical list of timestamps + labels).

Each item may link to a specific time in the embedded video (depending on front-end implementation).

If em_chapters_json is missing or invalid, the shortcode should fail gracefully (e.g. show nothing or a minimal fallback).

[em_phq9] – PHQ-9 Assessment
Purpose
Displays the PHQ-9 self-assessment in a safe, non-diagnostic format.

9 questions.

Likert-style answer options (0–3).

Score calculation.

Supportive, non-clinical feedback.

Encourages seeking professional help where appropriate.

Basic usage
Typically used on a dedicated page, e.g. /phq-9/:

text
Copy code
[em_phq9]
Behavior
Renders a form with 9 questions.

Handles submission (POST).

Calculates the total score.

Shows feedback text, including:

Self-help suggestions.

Gentle explanations.

Clear statement that this is not a diagnosis.

Encouragement to talk to a healthcare professional if needed.

YMYL and safety rules must always be respected; content should avoid diagnostic claims.

[em_related] – Related Content (optional / planned)
Purpose
Renders a list of related content items (exercises, videos, articles) based on the current post’s topics (em_topic) and/or other signals.

Example usage
text
Copy code
[em_related]
Possible attributes:

post_type – restrict to specific CPTs (e.g. em_exercise, em_video).

limit – number of related items to show.

Example:

text
Copy code
[em_related post_type="em_exercise" limit="4"]
Implementation details (query parameters, layout) live in the related class in the plugin. If not implemented, this shortcode should fail gracefully.

[em_newsletter] – Newsletter Signup (optional / planned)
Purpose
Embeds a simple newsletter signup UI that connects to the site’s email list provider or a custom endpoint defined in the plugin.

Basic usage
text
Copy code
[em_newsletter]
Typical behavior:

Renders a form with name/email fields.

Submits to a plugin-controlled endpoint or external API.

Shows a success or error message with calm, supportive language.

The actual integration (e.g. MailerLite, Mailchimp, custom API) is configurable in the plugin.

Auto-Injection of Shortcodes
The plugin uses a the_content filter (priority chosen to cooperate with other plugins) to inject shortcodes automatically for certain post types.

em_exercise
For em_exercise posts:

[em_player] is prepended to the content.

Pseudocode:

php
Copy code
if ( is_singular( 'em_exercise' ) ) {
    $content = '[em_player]' . "\n\n" . $content;
}
This ensures the exercise player always appears, even if the editor never touches shortcodes.

em_video
For em_video posts:

[em_video_chapters] is appended to the content.

Pseudocode:

php
Copy code
if ( is_singular( 'em_video' ) ) {
    $content = $content . "\n\n" . '[em_video_chapters]';
}
This ensures chapters display consistently beneath the main video description.

Editor & agent guidance
Do not manually add [em_player] to em_exercise or [em_video_chapters] to em_video unless you explicitly need custom behavior.

For PHQ-9, create a dedicated page (e.g. /phq-9/) and insert [em_phq9] in the content.

Keep shortcodes language-agnostic — all user-visible strings inside their output must be wrapped in translation functions in PHP.

Related documentation
eMINDy Core Plugin

Architecture & Data Model

SEO & Schema
