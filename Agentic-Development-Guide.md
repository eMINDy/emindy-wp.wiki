# Agentic Development Guide

This page summarizes the rules for AI agents working on the **eMINDy WordPress** repository.  
It is based on `AGENTIC.md` in the repo.

---

## Scope – Where the agent may edit

✅ Allowed:

- Theme files:  
  `wp-content/themes/emindy/**`
- Plugin files:  
  `wp-content/plugins/emindy-core/**`
- Documentation relevant to the theme/plugin and this wiki

❌ Not allowed:

- WordPress core files
- Third-party plugins or themes (except configuration where explicitly permitted)
- Infrastructure outside the scope of the repo

---

## General principles

- Treat the project as a real, production-adjacent mental-health platform.
- Always prioritize:
  - Safety
  - Accessibility
  - Performance
  - SEO and schema correctness
  - Multilingual support (EN-first)

- Avoid introducing breaking changes without clearly flagging them.
- Prefer small, well-scoped pull requests with clear intent.

---

## Coding standards

- Follow WordPress PHP, JS, and CSS coding standards.
- Wrap all user-facing strings in translation functions (`__`, `_e`, `_x`, etc.).
- Ensure compatibility with:
  - Polylang (EN-first content model)
  - Rank Math (schema and SEO)
  - Block editor (avoid hard-coding markup that conflicts with blocks)

---

## Workflow

1. **Understand the task**
   - Read the issue description and related wiki pages.
   - Identify which part of the system is affected (plugin vs theme).

2. **Plan changes**
   - Make a brief plan in the PR description if the change is non-trivial.
   - Note any schema or database impact.

3. **Implement**
   - Keep changes minimal and focused.
   - Add or update inline comments only where helpful.
   - Maintain backward compatibility where possible.

4. **Test**
   - Run `php -l` on modified PHP files.
   - Use `wpdc` commands where appropriate (e.g. flush rewrite rules after CPT changes).
   - Manually sanity-check exercises, videos, and PHQ-9 pages if the change affects them.

5. **Document**
   - Update relevant wiki pages or docs (e.g. feature description, shortcodes, schema notes).
   - Add a concise **Summary** and **Testing** section in the PR.

---

## Respecting safety & YMYL

Because eMINDy deals with mental health (a YMYL topic):

- Do not introduce content that:
  - Is triggering, stigmatizing, or medically prescriptive
  - Makes diagnostic claims
- Keep language:
  - Calm, supportive, non-clinical
  - Focused on self-help, education, and encouragement to seek professional support where needed.

When in doubt, leave a note for the human maintainer rather than shipping risky changes.

---

## Related documents

- `AGENTIC.md` (full instructions in the repo)
- [Release Process](Release-Process)
- [eMINDy Core Plugin](eMINDy-Core-Plugin)
- [eMINDy Child Theme](eMINDy-Child-Theme)
