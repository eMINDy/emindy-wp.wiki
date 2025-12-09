# SEO & Schema

This page explains how SEO and structured data (schema) are handled in the eMINDy WordPress stack, and how they interact with Rank Math and the eMINDy Core plugin.

---

## Goals

- Make eMINDy discoverable in a **safe**, **responsible** way.
- Use structured data (JSON-LD) to help search engines understand:
  - Exercises (HowTo)
  - Videos (VideoObject)
  - Articles (Article / BlogPosting via Rank Math)
- Respect **YMYL** constraints for mental-health content.

---

## SEO plugin: Rank Math

The site uses **Rank Math** as the primary SEO plugin.

Rank Math is responsible for:

- Basic meta tags (title, description, canonical).
- Sitemaps, including:
  - CPTs (e.g. `em_exercise`, `em_video`, `em_article`) where configured.
- Core schema for posts/pages.

### Important settings

- The **sitemap module** is enabled.
- CPTs are selectively included in sitemaps, e.g.:
  - `em_exercise`
  - `em_video`
  - `em_article`
- Default schemas for standard posts/pages remain managed by Rank Math.

When adjusting Rank Math settings, always verify:

- That CPTs that should be indexed are included.
- That sitemaps are enabled and accessible.
- That no duplicate or conflicting schema types are emitted.

---

## Plugin-level schema

The eMINDy Core plugin outputs **custom JSON-LD** for:

1. **Exercises** (`em_exercise`) – HowTo
2. **Videos** (`em_video`) – VideoObject (+ optional HowTo when they include guided steps)

The plugin is designed to **complement**, not replace, Rank Math’s schema where needed.

---

## HowTo schema (Exercises)

For `em_exercise` posts, the plugin:

- Outputs **HowTo** schema, ideally as a single JSON-LD block.
- Uses exercise meta fields and content structure to populate:
  - `@type`: `"HowTo"`
  - `name` – exercise title
  - `description` – short, calm description
  - `estimatedCost` (optional)
  - `totalTime` or `estimatedTime` (optional, based on metadata)
  - `step` – derived from exercise steps (titles + descriptions)

### Considerations

- Content must be **clear, supportive, non-clinical**.
- Avoid medical claims or diagnostic language.
- Make sure **only one** HowTo schema block is emitted per exercise URL (no duplicates from other plugins).

---

## VideoObject schema (Videos)

For `em_video` posts, the plugin outputs **VideoObject** schema.

Typical fields:

- `@type`: `"VideoObject"`
- `name` – video title
- `description` – calm, plain-language summary
- `thumbnailUrl` – URL to the video thumbnail
- `uploadDate` – ISO 8601 string
- `duration` – ISO 8601 duration (e.g. `PT10M30S`)
- `contentUrl` or `embedUrl` – YouTube or on-site embed URL
- `publisher` – organization/person data
- `potentialAction` – e.g. `WatchAction`

### Chapters

Video chapters are taken from `em_chapters_json`:

- Each chapter may be represented in:
  - `hasPart` / `Clip`
  - Or as `videoSegment`-style data (depending on implementation)

Example concept (not exact code):

```json
"hasPart": [
  {
    "@type": "Clip",
    "name": "Introduction",
    "startOffset": 0
  },
  {
    "@type": "Clip",
    "name": "Breathing Exercise",
    "startOffset": 60
  }
]
Ensure only trusted, correctly formatted JSON is used.

YMYL & safety
Because eMINDy addresses mental health (a Your Money or Your Life topic), SEO and schema must:

Avoid overstating efficacy or making clinical promises.

Avoid implying that content replaces professional care.

Prefer safe, educational language:

“may help you understand…”

“can support you in…”

“encourages you to talk to a professional”

For assessments like PHQ-9, be careful:

Pages that host [em_phq9] should contain:

Clear disclaimers that this is not a diagnosis.

Encouragement to seek help in case of distressing symptoms.

Schema should not present PHQ-9 results as clinical diagnoses.

Sitemaps
Rank Math handles sitemaps, but you should:

Confirm that important CPTs are included.

Check in Search Console that:

Sitemaps are submitted.

No major indexing errors exist.

For example:

em_exercise → Exercises sitemap

em_video → Video content sitemap

Testing & validation
After changes that affect SEO or schema:

View page source and confirm JSON-LD is present and valid.

Use Google’s tools:

Rich Results Test

URL Inspection in Search Console

Run Lighthouse audits:

SEO score

Performance (to ensure no heavy additions)

Accessibility (indirectly affects overall quality)

Editor & agent guidelines
Keep meta descriptions simple, human, and kind.

Avoid keyword stuffing – prioritize clarity and user benefit.

Schema changes must always:

Produce valid JSON-LD.

Avoid conflicts with Rank Math.

Respect YMYL constraints.

Related documentation
Architecture & Data Model

eMINDy Core Plugin

Shortcodes & Dynamic Content

Internationalization & Localization
