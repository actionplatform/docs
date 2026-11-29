<p align="center">
  <img src="https://raw.githubusercontent.com/actionplatform/action-platform/master/docs/assets/icon.svg" alt="Action Platform" width="120">
</p>

<h1 align="center">Action Platform docs</h1>

<p align="center">
  <strong>Concepts, guides and CLI, MCP and API reference for Action Platform — one MDX source, previewed locally.</strong>
</p>

<p align="center">
  <a href="https://github.com/actionplatform/docs/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/actionplatform/docs?style=flat-square&color=blue"></a>
  <a href="https://github.com/actionplatform/docs/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/actionplatform/docs/main?style=flat-square&logo=github"></a>
  <a href="https://www.npmjs.com/package/mint"><img alt="Mintlify CLI" src="https://img.shields.io/npm/v/mint?style=flat-square&logo=npm&label=mint%20cli&color=cb3837"></a>
</p>

---

A platform is only as good as what a new teammate can learn in an afternoon. This repository is the source of the **Hub** documentation site (the name in `docs.json`) for [Action Platform](https://github.com/actionplatform/action-platform): a web app, a CLI and an MCP server on one core that scaffolds, releases and deploys services on any stack and cloud, with git-flow enforced. The site is built with [Mintlify](https://mintlify.com); pages are MDX files with YAML frontmatter.

## What you get

| Section | Pages |
|---|---|
| Get started | `introduction`, `quickstart`, `self-hosting` |
| Core concepts | git-flow, templates, `platform.toml` manifest, releases, access control |
| Using Hub | the web app, the CLI, the MCP server, AI agents |
| CLI reference | scaffold, git-flow, release, environment |
| MCP reference | local tools, remote tools, prompts |
| API reference | overview, auth, apps, v1 |
| Configuration | `platform.toml`, environment variables |

The navigation is two tabs, **Documentation** and **Reference**, declared in `docs.json`.

## Preview locally

You need a Node.js LTS release (the Mintlify CLI refuses to run on non-LTS versions). From the repository root, where `docs.json` is:

```bash
npx mint dev            # http://localhost:3000
# or install once:
npm i -g mint
mint dev
```

Checks before you open a pull request:

```bash
mint validate           # content, then a strict build
mint broken-links
```

If the preview does not start, run `mint update`. A page that loads as a 404 means the command ran outside the folder with `docs.json`.

## Layout

```
docs.json           site config: name, theme, colors, navigation
index.mdx           home
introduction.mdx    what it is
quickstart.mdx
self-hosting.mdx
concepts/           git-flow, templates, manifest, releases, access-control
guides/             web-app, cli, mcp, ai-agents
reference/          cli/, mcp/, api/, platform-toml, environment-variables
.mintignore         files Mintlify skips; drafts/ and *.draft.mdx stay unpublished
AGENTS.md           writing rules for people and AI agents
```

A new page is an `.mdx` file plus its entry in the `navigation` of `docs.json`.

## Publishing

Mintlify's GitHub app propagates changes from this repository to its deployment; changes are deployed automatically after pushing to the default branch (`main`). Setup is in the [Mintlify dashboard](https://dashboard.mintlify.com/settings/organization/github-app).

## How it fits in Action Platform

[Action Platform](https://github.com/actionplatform/action-platform) is the product; this repository documents it. The main repository also carries its reference docs in [`docs/`](https://github.com/actionplatform/action-platform/blob/master/docs/README.md), and the MCP skills for AI clients live in [action-platform-mcp](https://github.com/actionplatform/action-platform-mcp).

## Contributing

Git-flow branches (`<kind>/<issue>-slug`), Conventional Commits and one pull request per change, as in the [main repository's guide](https://github.com/actionplatform/action-platform/blob/master/CONTRIBUTING.md). Style, from [`AGENTS.md`](AGENTS.md): active voice and second person ("you"), one idea per sentence, sentence case for headings, bold for UI elements, code formatting for file names, commands, paths and code references. The [Mintlify documentation](https://mintlify.com/docs) covers components and configuration.

## License

MIT — see [LICENSE](LICENSE).
