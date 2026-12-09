---
name: wiki-export-maintenance
description: Maintain the GitHub Wiki export, Wiki links, and generated sidebar for LabNow's Docusaurus site.
---

# LabNow Wiki export maintenance

Use this skill when adding, renaming, or moving Wiki-exported documentation, changing Wiki links, or updating the Wiki sidebar.

## How the export is organized

- The Docusaurus source content lives under `web/i18n/`, separated by locale (`en` and `zh-CN`) and by docs/blog section.
- The Wiki is the `doc/` Git submodule. Its generated sidebar is `doc/_Sidebar.md`.
- Wiki slugs and link rewriting are handled by `web/wiki-slugs.mjs` and `web/remark-wiki-links.mjs`.
- Sidebar generation and validation are implemented by `web/scripts/generate-wiki-sidebar.mjs`.

Treat localized Docusaurus content as the source of truth. Do not hand-edit generated sidebar content or create duplicate exported page copies in place of source pages.

## Update workflow

1. Make content changes in the correct locale and section under `web/i18n/`.
2. After adding, renaming, or moving a Wiki page, migrate its source files and Wiki links:

   ```bash
   (cd web && npx pnpm run wiki:migrate)
   ```

   This preserves Docusaurus document IDs and routes while updating Wiki links. Review the resulting changes.
3. Regenerate the Wiki sidebar:

   ```bash
   (cd web && npx pnpm run wiki:gen-sidebar)
   ```

4. Validate that generated output is current and the site builds:

   ```bash
   (cd web && npx pnpm run wiki:chk-sidebar)
   (cd web && npx pnpm run build)
   ```

5. Include the relevant Docusaurus source changes and the updated `doc/` submodule content in the final changes.

Use the generator's Wiki slug when linking to another Wiki-exported page. If validation reports stale pages or `_Sidebar.md`, regenerate the output instead of editing generated content manually.
