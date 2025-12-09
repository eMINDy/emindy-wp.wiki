# Internationalization & Localization

This page describes how **internationalization (i18n)** and **localization (l10n)** are handled in the eMINDy project.

The goals:

- Maintain an **English-first** content model.
- Support multiple languages via **Polylang**.
- Ensure that theme and plugin strings are translatable.
- Keep the user experience consistent across languages, including RTL.

---

## EN-first content model

The project follows an **EN-first** strategy:

- English is the **default language** of the site.
- All content (exercises, videos, articles, pages) is authored in English first.
- Other languages are added as **translations** of the English originals.

This applies to:

- CPTs: `em_exercise`, `em_video`, `em_article`
- Standard pages (e.g. PHQ-9 page)
- Taxonomies (topics) where appropriate

---

## Polylang

The site uses **Polylang** for multilingual content.

Key behaviors:

- Each piece of content has a language (EN, plus other languages).
- Translations are linked together (Polylang’s language relations).
- Menus and widgets can be language-specific.
- Hreflang tags are generated to help search engines understand language alternatives.

### Content workflow

1. Create the content in English (canonical version).
2. Use the Polylang UI to add translations in target languages.
3. Ensure that key structural fields are copied over (see next section).

---

## Meta copy hook (structural fields)

The eMINDy Core plugin provides a **Polylang meta copy hook** to ensure that certain structural meta fields are **copied** when creating a translation.

Examples:

- `em_chapters_json` (for `em_video`)
- Exercise structure meta (steps, estimated time, etc.)

This avoids:

- Having to manually recreate chapters/structures for each language.
- Risk of broken players or schema due to missing meta.

The content itself (titles, descriptions, body text) is translated, but the **structure** remains consistent across languages.

---

## Theme & plugin string translation

All user-facing strings in:

- The **emindy-core** plugin
- The **emindy** child theme

must be wrapped in WordPress translation functions:

- `__()`
- `_e()`
- `_x()`
- `esc_html__()`
- etc.

This allows generating `.pot` / `.po` / `.mo` files and/or using string translation within Polylang or a compatible translation tool.

Examples:

```php
echo esc_html__( 'Start exercise', 'emindy-core' );
Always:

Use a consistent text domain (emindy-core for plugin, emindy for theme).

Avoid concatenating translated strings where possible.

RTL support
The eMINDy child theme must support Right-to-Left (RTL) languages (e.g. Arabic, Persian).

Key considerations:

theme.json and CSS should respect direction: rtl when the site language is RTL.

Navigation, icons, and layout should mirror appropriately.

Text alignment defaults should feel natural for each language.

Ensure that crucial UI components (e.g. exercise player, assessment forms) render correctly in RTL.

Testing checklist:

View key pages (exercises, videos, PHQ-9) in at least one RTL language.

Confirm that:

Layout looks balanced.

Input fields, labels, and buttons are aligned properly.

Icons and arrows point in the correct direction.

Accessibility & localization
Localization is tightly connected to accessibility:

Avoid overly complex or idiomatic English that is hard to translate.

Ensure translated content remains:

Clear

Supportive

Non-stigmatizing

Provide translated alt text for images where possible.

Keep safety messages (crisis resources, disclaimers) localized and prominent.

Editor & agent guidelines
Always treat English as the source of truth.

When adding new features:

Make sure all new strings are translatable.

Consider impacts on RTL layouts during design.

When creating or updating content:

Update translations if the English content changes significantly.

Keep metadata (chapters, exercise steps) structurally in sync.

Related documentation
Architecture & Data Model

eMINDy Core Plugin

eMINDy Child Theme

SEO & Schema
