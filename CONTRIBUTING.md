# Contributing

Additions, corrections, and dead-link reports are welcome.

1. Confirm that the resource concerns the Swiss AI Apertus model family.
2. Link to the original repository, model card, documentation, paper, or application. Prefer stable resource URLs over search results and tracking links.
3. Add one concise description explaining what the resource provides. Group related sizes or quantizations in one entry.
4. Identify the model generation when relevant: 1.0 / `2509`, 1.1 Mini, or 1.5. Label experimental support and text-only conversions.
5. Keep official Swiss AI resources separate from third-party contributions. Organization membership alone does not make a research prototype a supported release.
6. Provide evidence of an Apertus integration. Generic API compatibility, copied model cards, and unsupported marketing claims are insufficient by themselves.
7. Check that links resolve and that their contents support the description. Disclose any relationship to the project you submit.

For corrections, include the current link, replacement or evidence, and the date checked. Avoid popularity counts, copied benchmark rankings, and prices that will quickly become stale.

Add Hack Apertus projects to [HACK_APERTUS.md](HACK_APERTUS.md). The main README keeps award recipients and a small selection of other notable projects; keep their descriptions consistent with the full list.

## Community value and commercial content

We prioritise resources that provide clear, original and freely accessible value to the Apertus community.

We generally exclude:

- Marketing pages, lead-generation websites and promotional landing pages.
- Resources that require personal information to access otherwise publicly available services or information.
- Low-effort AI-generated content, repackaged documentation and substantially duplicate resources.
- Submissions primarily intended to generate traffic, backlinks or commercial leads.

Commercial products and services may be included when they provide a distinct, verifiable Apertus-specific capability. Contributors must disclose any affiliation with the submitted resource.

## Updating with an AI agent

Ask the agent to read and follow [the maintenance skill](https://github.com/rnckp/awesome-ai-switzerland/blob/main/.agent/skills/update-awesome-ai-switzerland/SKILL.md). For example: “Use `.agent/skills/update-awesome-ai-switzerland/SKILL.md` to refresh the Apertus resources, verify changed links, and update the research notes.” The file is portable agent guidance; it does not need an authenticated connector.

## Publishing the website

In the repository's **Settings → Pages → Build and deployment**, select **GitHub Actions** as the source. The Pages workflow builds on pushes to `main` and can also be run manually from Actions.

`_config.yml` configures `README.md` as the homepage and relative Markdown links for conversion to HTML destinations. Edit the Markdown sources, not generated files. The Pages workflow (`.github/workflows/pages.yml`) checks the generated homepage, stylesheet file and URL against the Pages base path, Hack Apertus project page and homepage link, contribution guidelines, licence, selected heading anchors and tooling exclusions before deployment; it also checks that research notes are excluded. It does not audit all links. If the repository or Pages path changes, review the config and workflow checks together. Agent instructions, Python helpers, tests and default maintenance reports are excluded from the site.

For helper setup, report commands and offline checks, use the [maintenance helper documentation](https://github.com/rnckp/awesome-ai-switzerland/blob/main/src/README.md).

The shared website layout is in `_layouts/default.html`; its responsive styles are in `assets/css/style.css`. The section index is generated from the Markdown's level-two headings. Keep those headings and their anchors stable when editing. The design uses system fonts and works without JavaScript or external design assets. GitHub's README view keeps its existing formatting and badges.
