---
id: developers-symfony-import
slug: symfony-import-guide
audience: developers
module: subspacesuite
title: Symfony Portal Import Contract
summary: How to ingest docs/manifest.json and Markdown YAML frontmatter directly into a Symfony website.
order: 40
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["developers", "symfony", "frontmatter", "manifest", "github-api"]
---

# Symfony Portal Import Contract

Every documentation file in `SubspaceSuite` is structured for **zero-friction import into Symfony** (via GitHub API or local sync command):

## 1. Entry Point: `docs/manifest.json`
Fetch `docs/manifest.json` first to discover:
- All active modules (`subspacelib`, `subspacefoundation`, and future modules) with their exact versions and MC targets,
- The 3 navigation portals (`audiences`: `["players", "modpacks", "developers"]`),
- The ordered list of pages (`pages[]`) with `id`, `slug`, `audience`, `module`, `title`, `summary`, `path`, `order`, and `tags`.

## 2. Standardized YAML Frontmatter
Every `.md` file begins with a YAML block parseable by `symfony/yaml` (or `league/commonmark` + `FrontMatterExtension`):

```yaml
---
id: players-getting-started
slug: getting-started
audience: players         # players | modpacks | developers
module: subspacefoundation
title: Getting Started with SubspaceFoundation
summary: Short SEO / card description.
order: 10
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["players", "beginner"]
---
```

## 3. Suggested Symfony Ingestion Pipeline
1. Download `docs/manifest.json` from GitHub (`raw.githubusercontent.com/.../main/docs/manifest.json`).
2. Iterate `pages`, fetch each `path`, split YAML frontmatter + Markdown body, render Markdown (preserving `mermaid` code blocks for client-side Mermaid.js).
3. Upsert into your `DocPage` Doctrine entity keyed by `(module, audience, slug)`.
