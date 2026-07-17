You are welcome to contribute to the Kedro documentation if you find something incorrect or missing, or have other improvement suggestions.

You can tell us what we should change or make a PR to change it yourself.

Before you contribute any documentation changes, please read the [Kedro documentation style guidelines](https://github.com/kedro-org/kedro/wiki/Kedro-documentation-style-guide) on this wiki.

## How do I rebuild the documentation after I make changes to it?

Our documentation is written in Markdown and built with [MkDocs](https://www.mkdocs.org/).

If you make changes to the Kedro documentation, you can rebuild and preview it locally on macOS or Linux.

If you are a Windows user, you can still contribute to the documentation, but you cannot rebuild it. This is fine! As long as you have made an effort to verify that your Markdown is rendering correctly, and you have followed our basic guidelines, we will be happy to take your final draft as a pull request and rebuild it for you.

The following instructions are specifically for people working with documentation who may not already have a development setup. If you are comfortable with virtual environments, cloning and branching from a git repo and using `make` you don't need them and can probably jump to the section called [Build the documentation](#build-the-documentation).

### Prerequisites
- Git, Make, and uv
- Python 3.10 or higher

Follow the setup instructions in the [developer contributor guide](Guidelines-for-contributing-developers#before-you-start-development-set-up)
to fork the Kedro repo, create and activate a Python virtual environment and install the dependencies necessary to build the documentation.

### Build the documentation

Fork the repository, clone your fork locally, and install the documentation dependencies:

```bash
make install-docs-requirements
```

To preview the documentation locally with live reload as you edit:

```bash
make serve-docs
```

This starts a local server at `http://localhost:8000`. Changes you make to the Markdown files are reflected automatically.

To do a one-off build (output goes to `site/`):

```bash
make build-docs
```

You can then open `site/index.html` in your browser, or run `make show-docs` to open it automatically.

## Extend Kedro documentation

### Add new pages

The documentation structure is defined in [`mkdocs.yml`](https://github.com/kedro-org/kedro/blob/main/mkdocs.yml) at the root of the repository. If you add a new page, include it in the `nav` section of `mkdocs.yml` so it appears in the table of contents.

### Move or remove pages

To move or remove a page, update or remove its entry in the `nav` section of `mkdocs.yml` and move or delete the corresponding Markdown file.

### Create a pull request

Before opening a pull request:

1. Check for broken links:
```bash
make linkcheck
```
2. Run prose linting and fix any issues:
```bash
make language-lint
```
Vale checks your writing against the Kedro style rules in .github/styles/. Fix all reported issues before opening the PR.

3. Update `RELEASE.md` with a one-line summary of your change under "Documentation changes".

You need to submit any changes to the documentation via a branch.

[Find out more about the process of submitting a PR to the Kedro project](Guidelines-for-contributing-developers).

### Help!

There is no shame in breaking the documentation build. A range of issues can crop up and block you, whether you're technically experienced or less familiar with working with git and MkDocs.

Ask for help over on [GitHub discussions](https://github.com/kedro-org/kedro/discussions).

## Kedro documentation style guide

We follow a lightweight [documentation style guide](https://github.com/kedro-org/kedro/wiki/Kedro-documentation-style-guide) but we understand that writing English is not an exact science. If you have questions, just ask us on [Slack](https://slack.kedro.org) or raise an issue here on GitHub.
