# Editing this documentation

This site is plain **Markdown** rendered in the browser by [Docsify](https://docsify.js.org/). There is **no build step** and no generated HTML, and nothing needs to be installed beyond what most machines already have.

## Run it locally

Pick **one** of these commands and run it in the documentation folder.

With Node.js (live reload):

```bash
npm start
```

This runs `npx docsify-cli serve . --port 3000`. Open <http://localhost:3000>.

With Python only (no Node needed):

```bash
python3 -m http.server 3000
```

Then open <http://localhost:3000> and refresh the page after each edit.

?> Opening `index.html` directly as a `file://` URL does **not** work, because Docsify needs a web server to fetch the `.md` files.

## How it is organised

```text
vvj-doc/
├── index.html          # Docsify config + plugins (rarely touched)
├── _sidebar.md         # Left navigation: add new pages here
├── README.md           # Home page
├── getting-started/    # Installation, running
├── concepts/           # Context, architecture, structure, visitors
├── guides/             # First feature, testing, debugging, contributing
├── reference/          # CLI options, troubleshooting, glossary, this page
├── package.json        # Only the "start" script
└── .nojekyll           # Needed when hosting on GitHub Pages
```

## Adding a page

1. Create `section/my-page.md`, starting with a single `# Title`.
2. Add a line to `_sidebar.md`: `  - [My page](section/my-page.md)`.
3. Link to it from other pages with **paths from the doc root**, for example `[text](guides/testing.md)`.

## Markdown extras

| You write | You get |
|---|---|
| `?> text` | A tip callout |
| `!> text` | A warning callout |
| ` ```mermaid ` code block | A [Mermaid](https://mermaid.js.org/) diagram (flowchart, sequence, class…) |
| ` ```java ` / `bash` / `kotlin` / `json` | Syntax highlighting and a copy button |

## Publishing (optional)

Because the site is static, any static host works. For **GitHub Pages**, push this folder to a repository (or a `docs/` folder) and enable Pages on that branch and folder. No workflow is needed.

## Keeping it up to date

When you change behaviour in VerveineJ, update the matching page in the same PR:

- new or changed option → [CLI options](reference/cli-options.md)
- new visitor or pipeline change → [Architecture](concepts/architecture.md) and [Visitors](concepts/visitors.md)
- build or tooling change → [Installation](getting-started/installation.md) and [Troubleshooting](reference/troubleshooting.md)
