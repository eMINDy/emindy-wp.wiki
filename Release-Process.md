# Release Process

This page describes how to prepare and publish a new release of the eMINDy theme and core plugin.

The goals:

- Use **semantic versioning** consistently
- Package the **child theme** and **core plugin** as ZIP artifacts
- Update the **live site** safely and predictably

---

## Versioning

We use **semantic versioning** for both theme and plugin:

- **MAJOR** – breaking changes
- **MINOR**  – new features (backward-compatible)
- **PATCH**  – bug fixes and small improvements

Example:

- `0.5.0` → `0.5.1` (patch)
- `0.5.0` → `0.6.0` (minor)
- `0.5.0` → `1.0.0` (major)

Before each release:

1. Decide the new version based on the changes.
2. Update:
   - Plugin version (main plugin file header)
   - Theme version (`style.css` header)
3. Update the **changelog**.

---

## Changelog

Keep a human-readable changelog in the repository (e.g. `CHANGELOG.md` or `docs/RELEASE_NOTES.md`) with sections like:

- Added
- Changed
- Fixed
- Removed

For each release, briefly describe:

- New features
- Bug fixes
- Important schema or SEO changes
- Any breaking changes or manual steps

---

## Packaging (GitHub Actions)

A manual GitHub Actions workflow is used to package:

- `emindy-core` plugin → `emindy-core-x.y.z.zip`
- `emindy` child theme → `emindy-theme-x.y.z.zip`

Typical steps in the workflow:

1. Check out the repository
2. Validate PHP syntax (e.g. `php -l`)
3. Build the ZIP archives for:
   - `wp-content/plugins/emindy-core/`
   - `wp-content/themes/emindy/`
4. Upload them as workflow artifacts

The workflow can be triggered manually from the **Actions** tab when you are ready to create a new release.

---

## Deploying to production

1. Download the generated ZIPs from the GitHub Actions run.
2. Log in to the production WordPress admin.
3. Update the plugin:
   - Go to **Plugins → Add New → Upload Plugin**
   - Upload the new `emindy-core-x.y.z.zip`
   - Activate (or re-activate) the plugin
4. Update the theme:
   - Go to **Appearance → Themes → Add New → Upload Theme**
   - Upload the new `emindy-theme-x.y.z.zip`
   - Activate the updated child theme (if needed)

5. After deployment:
   - Flush permalinks (Settings → Permalinks → Save)
   - Run any required DB migrations or background tasks
   - Spot-check key pages (exercises, videos, PHQ-9, topic archives)
   - Verify schema in Search Console / Rich Results Test
   - Check Lighthouse scores (performance, accessibility, SEO)

---

## Agentic release notes

For AI development agents:

- Always update the version numbers and changelog when your changes are meant to be released.
- Keep a concise **Summary** and detailed **Testing** section in pull requests.
- Do **not** publish to production; your responsibility ends at:
  - Clean code
  - Passing checks
  - Clear documentation for the human maintainer.

For more on agent behavior, see:  
→ [Agentic Development Guide](Agentic-Development-Guide)
