# Envisioning Research (Open Dataset)

https://www.envisioning.com/research/

A public, open-access research dataset about emerging technologies.

This repository publishes structured technology research in Markdown and JSON, including metadata such as:

- Technology Readiness Level (`trl`)
- Impact score (`impact`)
- Investment score (`investment`)
- Hub/category context (`hub`, `collection`)
- Canonical permalink and image URL

The goal is simple: make high-quality technology research easy to browse, reuse, analyze, and remix.

## License

The data (`content/`, `indexes/`, `docs/`) is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may republish, remix and build on it, also commercially, if you credit it as "Envisioning, envisioning.com" and link to https://www.envisioning.com/research. How the entries are kept current: https://www.envisioning.com/research/method.

The scripts in `scripts/` are MIT licensed (`LICENSE-CODE`).

## What This Repository Contains

- `content/all/*.md`
  Canonical technology entries.

- `content/by-hub/<hub>/*.md`
  Same technology entries grouped by research hub for easier thematic browsing.

- `content/hubs.md`
  Human-readable overview of all hubs and their topic descriptions.

- `indexes/technologies.json`
  Machine-readable index of all technologies.

- `indexes/hubs.json`
  Machine-readable index of all hubs.

- `indexes/tags.json`
  Tag distribution metadata by hub.

- `indexes/run-manifest.json`
  Snapshot-level metadata (`hub_count`, `technology_count`, timestamp).

- `indexes/links/*.jsonl`
  Every row that links a published technology to something else, one JSON
  object per line, sorted by `id`: `technology_evidence` (sources),
  `technology_organizations`, `technology_tags`, `technology_geographies`,
  `technology_signal_links`, `technology_links`, and the `organizations` they
  name. Rows keep their CMS ids, so Git history can restore a row.

## Entry Format

Each technology Markdown file uses YAML frontmatter + Markdown body.

### Frontmatter schema

```yaml
slug: federated-learning-consortiums
hub: synapse
title: Federated Learning Consortiums
summary: Privacy-preserving multi-organization model training networks.
permalink: https://www.envisioning.com/synapse/federated-learning-consortiums
collection: software
trl: 4
impact: 5
investment: 4
image_url: https://res.cloudinary.com/.../image.png
updated_at: '2026-05-25T12:53:52.153719+00:00'   # last edit of any kind
last_reviewed: null   # last check against current sources; null = never reviewed
```

### Body schema

```md
# <Title>

## Summary
<short summary>

## Description
<full research description>

## Sources            (only when the entry has any)
- [<title>](<url>) (<year>)
```

## Naming and Organization Conventions

### Canonical file names (`content/all`)

Files are named with this convention:

`<technology-slug>--<hub-slug>.md`

Example:

`federated-learning-consortiums--synapse.md`

This guarantees uniqueness while keeping filenames human-readable.

### Hub files (`content/by-hub`)

Inside each hub folder, files are named:

`<technology-slug>.md`

Example:

`content/by-hub/synapse/federated-learning-consortiums.md`

## How You Can Use This Dataset

### 1. Build websites or search interfaces

Use `content/all` for source content and `indexes/technologies.json` for listing/filtering.

### 2. Run quantitative analysis

Use `trl`, `impact`, `investment`, and `collection` fields to build score distributions, trend maps, and comparisons.

### 3. Build RAG / AI pipelines

Use Markdown bodies as source documents and frontmatter as retrieval metadata.

### 4. Track changes over time

Use Git history and `indexes/run-manifest.json` snapshots to compare evolving technology records.

## Quick Start

### Browse as content

- Start with `content/hubs.md`
- Navigate to `content/by-hub/<hub>`
- Use `content/all` for canonical records

### Use as data

Load JSON indexes directly:

- `indexes/technologies.json`
- `indexes/hubs.json`
- `indexes/tags.json`

## Replicating This Setup

If you want to run the same publishing pipeline for your own CMS/database:

### Prerequisites

- Python 3.9+
- Supabase project (or equivalent PostgREST endpoint)
- Read credentials for source tables

### Steps

1. Clone this repo.
2. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

3. Set environment variables:

- `SUPABASE_URL`
- `SUPABASE_KEY`

(Compatible alternatives: `NEXT_PUBLIC_SUPABASE_URL_CMS`, `NEXT_PUBLIC_SUPABASE_ANON_KEY_CMS`.)

4. Generate dataset:

```bash
python scripts/sync.py --full
```

5. Optional scoped update:

```bash
python scripts/sync.py --hub synapse
```

6. Validate without writing:

```bash
python scripts/sync.py --full --dry-run
```

The sync refuses to run when it would delete more than 2% of the existing files. It lists the files and writes nothing. To allow a larger deletion on purpose, pass `--max-delete-ratio` (for example `--max-delete-ratio 0.1`).


## Maintenance

Run `python scripts/audit.py` to check the published files for consistency and data-quality problems (no credentials needed). The improvement plan and runbooks are in [`docs/improvements/`](docs/improvements/README.md).

## Contributing

Issues and pull requests are welcome for:

- data formatting improvements
- docs improvements
- tooling/consumption examples
- schema clarifications

If proposing schema changes, include migration notes so downstream users can adapt safely.
