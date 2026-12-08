---
name: shopletzy-theme
description: Build, customize, preview, and publish Shopletzy storefront themes with the Shopletzy CLI. Use for theme projects with a theme.json manifest, storefront HTML templates, and CSS, or to scaffold a new theme from a brief.
---

# Shopletzy theme development

Use the local theme package as the source of truth. For a new theme, run `shopletzy theme init my-theme --format html` from the project root, substituting the requested directory name. For existing themes, inspect `theme.json` and the declared templates first. Keep the package in a directory of its own so the CLI can validate its contents.

1. Establish the brand, catalogue, and browsing priorities. Use merchant-provided assets and supported runtime data. Keep reusable themes independent of specific store and outlet IDs.
2. Build the home, collection, search, and product experiences. Preserve working forms, URLs, and runtime hooks from the scaffold. Read [the authoring checklist](references/authoring.md) before changing bindings, commerce controls, or navigation.
3. From the theme directory, run `shopletzy theme validate --strict` and `shopletzy theme build`. Resolve diagnostics in the source. If you have an authorized Testing store, review a hosted preview on desktop and mobile. Report the checks actually completed.
4. If the user asks to release the theme, follow [the CLI release workflow](references/release.md). Use the reviewed package, environment, theme ID, and release version.

For a merchant who asks to edit an installed theme through connected Store MCP tools, resolve the store and read `get_theme_contract` with topic `guide` and name `html-authoring-workflow`. Follow that workflow for drafts and signed previews. Use the [merchant agent connection guide](https://www.shopletzy.com/docs/ai-agents/connect/) for setup.
