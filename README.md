# Shopletzy agent skills

Use `shopletzy-theme` with Claude Code or Codex to build, preview, and publish a Shopletzy storefront theme.

From a project directory, install the skill and select the agents you use:

```sh
npx skills add shopletzy/agent-skills --skill shopletzy-theme
```

Install the CLI and scaffold a new theme in the same project:

```sh
npm install -g @shopletzy/cli
shopletzy theme init my-theme --format html
```

Open your agent from the project directory and ask it to use `shopletzy-theme`. For example:

> Use shopletzy-theme to build a mobile-first grocery storefront in my-theme. Validate the theme and help me preview it on my Testing store.

Keep the skill and its lockfile at the project root, alongside the theme directory. Run theme validation, preview, and release commands from inside the theme directory.

[Theme development quickstart](https://www.shopletzy.com/docs/documentation/html-themes/getting-started/) · [Validation and publishing](https://www.shopletzy.com/docs/documentation/html-themes/release/)
