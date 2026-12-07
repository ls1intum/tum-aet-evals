# ADR 0003: The documentation site uses Docusaurus

**Status:** Proposed
**Date:** 2026-12-07
**Authors:** Felix T.J. Dietrich

## Context

The cookbook and user documentation will need a website.
Contributors from the research group already maintain the Artemis documentation, which uses Docusaurus.
No site exists yet, so this ADR decides the direction and not the setup.

## Decision drivers

- Contributors can move between group projects without learning a new docs tool.
- The cookbook will have more than one audience, such as people who design studies and people who run the framework.
- The site adds no dependency to the framework itself.

## Considered options

1. **Docusaurus.** Artemis uses it with a docs section per audience, so the group already knows it. It adds a Node.js build for the site.
2. **Astro with a docs theme.** It adds a Node.js build and a docs tool that most group contributors would need to learn.
3. **MkDocs with a theme.** It needs only a Python build. It adds a docs tool that most group contributors would need to learn.
4. **Markdown files on GitHub only.** This needs nothing to build. It has no search, and long cookbook pages get hard to navigate.

## Decision

Option 1, when the cookbook needs a site.

- The site lives in its own folder with its own build, separate from the framework code.
- Use one docs instance with a sidebar per audience unless an audience needs its own versions.
- Until the site exists, documentation stays as Markdown in the repository.
- Decision records stay in `docs/decisions/` and are linked from the site, not published by it.

## Consequences

- Good: Artemis contributors know the tool and its conventions.
- Bad: the site adds a Node.js toolchain to the repository.
- Bad: a future change of docs tool in the group would mean migrating the site.

## Confirmation

Not enforced. Review of the pull request that adds the site checks it against this ADR.

## Revisit trigger

The group standardizes on another docs tool, or the cookbook needs features Docusaurus does not provide.

## Sources

- [Artemis documentation config](https://github.com/ls1intum/Artemis/blob/develop/documentation/docusaurus.config.ts): a group project with one Docusaurus docs section per audience.
- [Docusaurus multi-instance docs](https://docusaurus.io/docs/docs-multi-instance): separate docs instances suit sets with their own versions, and one instance with several sidebars suits sections that share a release.
