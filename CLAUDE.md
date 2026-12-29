# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## How we build

Build the smallest version that works, ship it, then improve it from real use. Don't add limits,
locks, warnings or approval steps David didn't ask for. Only something David asked for that
doesn't work, or a likely data loss, leak or injury, holds up a release. Every other concern is
one line in the Shohin backlog. Children's safety in Pebble and Pip stays as David set it.

## Platform

Mintlify docs site. Config is in `docs.json` (schema, nav tree, theme, icons, fonts). The old `mint.json` name is replaced — `docs.json` is the canonical config.

Preview locally: `mintlify dev` (global CLI, no package.json).

## Content structure

Tabs and folders follow the site map `docs/site-map.json` in WednesdayAI-core (which core folder lands where, and each tab's default audience). `next/` uses it now; the root (latest release) moves to it at the first release after 2026-12-12, which also copies the `/next/...` redirects to the root.

| Folder | Tab | Holds |
|--------|-----|-------|
| `get-started/` | Get started | What WednesdayAI is, install, onboarding, connecting a channel |
| `use/` | Use | Chat, tools, voice and media, automation, apps, help |
| `run/` | Run | Install targets, platforms, gateway, channels, providers, security, observability |
| `build/` | Build | Plugins and SDK, extension points, architecture, contributing |
| `reference/` | Reference | Release notes, CLI commands, config, API, hooks |
| `assets/` | | SVGs and brand images |

Until that release the root still uses `admin/`, `users/`, `developers/`.

All content files are `.mdx`. Frontmatter fields in use: `title`, `description`, `audience`.

## Adding a new page — two-step requirement

Every new page needs **both**:
1. The `.mdx` file at the correct path
2. A matching entry in `docs.json` under `navigation.tabs[*].groups[*].pages`

Missing either step means the page is either unreachable (no nav entry) or breaks the nav (entry with no file). Use the `/new-doc-page` skill to handle both steps together.

## Mintlify components

Use Mintlify MDX components for callouts and layout — not raw HTML. Common ones: `<Warning>`, `<Tip>`, `<Note>`, `<Info>`, `<Card>`, `<CardGroup>`, `<Tabs>`, `<Tab>`, `<Steps>`, `<Step>`, `<Accordion>`, `<AccordionGroup>`, `<CodeGroup>`. Icons use the Lucide library (configured in `docs.json`).

## Core repo relationship

The underlying product lives at `github.com/ExpansionX/WednesdayAI-core`. Docs must stay accurate with that codebase — config keys, CLI flags, hook signatures, SDK exports. Use the `/sync-check` skill to surface stale or missing coverage after core changes.

Release notes: `reference/release-notes.mdx` (and `next/reference/release-notes.mdx`) are generated from core's `CHANGELOG.md` by `scripts/docs-release-notes.mjs` in WednesdayAI-core on every docs sync. Do not edit them here. The old docs-only `changelog.mdx` was retired (2026-12); `/changelog` redirects to the release notes.

Contact: there is no Discord or public GitHub repo. Point readers to hello@expansionx.com.au for help and security@expansionx.com.au for vulnerabilities.
