---
name: labnow-doc-authoring
description: Write or revise LabNow Docusaurus documentation and blog posts using this repository's structure, localization, and writing conventions.
---

# LabNow documentation authoring

Use this skill when creating or editing user-facing documentation or blog posts for this repository.

## Content locations

- English docs: `web/i18n/en/docusaurus-plugin-content-docs/current/`
- Simplified Chinese docs: `web/i18n/zh-CN/docusaurus-plugin-content-docs/current/`
- English blog: `web/i18n/en/docusaurus-plugin-content-blog/`
- Simplified Chinese blog: `web/i18n/zh-CN/docusaurus-plugin-content-blog/`

Follow the naming, frontmatter, and folder structure of nearby content. Preserve existing document IDs and routes when editing or moving pages. Keep the two locales aligned when a page exists in both; do not invent translations for product names or UI labels.

## Writing conventions

- Use short, task-focused headings.
- Present procedures as numbered steps.
- State prerequisites and feature availability before the steps, including preview status, separate enablement, or locale-specific limitations.
- Use official product spellings consistently, including `TokenGrid`.
- Match the exact menu and button labels for each locale, and bold those labels in instructions.
- Prefer clear, direct language and keep each step focused on one action.

## Validation

After adding, renaming, or moving Wiki-exported pages, use the `wiki-export-maintenance` skill. Before finishing documentation changes, run the relevant checks from `web/`, including:

```bash
npx pnpm run wiki:chk-sidebar
npx pnpm run build
```

Report any check that could not be run rather than claiming it passed.
