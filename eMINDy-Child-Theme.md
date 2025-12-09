# eMINDy Child Theme

The **eMINDy** child theme provides the presentation layer for the eMINDy mental wellness platform.

It is built as a child of WordPress’s **Twenty Twenty-Five** block theme, inheriting its core layout features and extending them with custom templates, patterns, and styles tailored to a calm, accessible design.

---

## Requirements

- Parent theme: **Twenty Twenty-Five** (`twentytwentyfive`) must be installed and active.
- WordPress block editor enabled.
- The **eMINDy Core** plugin activated to provide dynamic content.

---

## Responsibilities

The child theme is responsible for:

- Layout and templates (block templates, template parts)
- Global styles (`theme.json`)
- Custom patterns and reusable blocks
- Dark mode and RTL support
- Front-end integration with:
  - Exercise player (`[em_player]`)
  - Video chapters (`[em_video_chapters]`)
  - Assessment forms (`[em_phq9]`)
  - Related content and newsletter blocks

---

## Design system

The theme implements eMINDy’s calm, supportive visual identity:

- Soft, teal-gold color palette
- Generous spacing
- Large, legible typography
- Minimalist card-based layouts
- Support for:
  - Light / Dark modes
  - Left-to-Right and Right-to-Left languages

Core settings live in `theme.json`, which controls:

- Color palette and gradients
- Typography scales
- Border radii
- Spacing scale
- Block defaults (buttons, headings, etc.)

---

## Templates & template parts

Key templates include:

- `single-em_exercise.html` – layout for exercises
  - Shows exercise title, summary, and injected player UI.

- `single-em_video.html` – layout for videos
  - Shows video hero, description, and injected chapters.

- `single-em_article.html` – layout for articles.

- Archive templates for CPTs and topics:
  - `archive-em_exercise.html`
  - `archive-em_video.html`
  - `archive-em_topic.html` (optional, based on taxonomy settings)

Shared template parts:

- Header (with language switcher and main navigation)
- Footer (with safety links, newsletter, social links)
- Sidebar/utility areas for topic filters and related content

---

## Patterns

The child theme defines block patterns for common sections, such as:

- Hero sections for videos and courses
- “Key takeaways” lists
- Safe-language disclaimers and crisis support notes
- Newsletter signup sections
- Topic hubs

These patterns help maintain a consistent layout and tone across pages.

---

## Accessibility

Accessibility considerations include:

- WCAG 2.2-friendly color contrast
- Keyboard-navigable menus and buttons
- ARIA labels where needed
- Clear focus states
- Support for RTL scripts (e.g. Persian, Arabic)
- Responsive layout for mobile and tablet

The theme may integrate an accessibility helper script (e.g. `a11y.js`) to improve interactive elements.

---

## Related documentation

- [eMINDy Core Plugin](eMINDy-Core-Plugin)
- [Environment & Local Setup](Environment-&-Local-Setup)
- [Accessibility & UX Guidelines](Accessibility-&-UX-Guidelines) *(planned page)*
