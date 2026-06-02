# Halal E-Number Reference

A free, open, searchable reference of **672 European food additive codes (E-numbers)** with a halal-status **analysis** for each — halal, doubtful (mushbooh), or haram — and the reason for each.

**Live tool:** https://halallens-no.github.io/halal-e-number-reference/

> **Analysis, not a ruling.** This flags which additives to scrutinise and why; it does not declare any finished product halal or haram. "Mushbooh" means the status depends on the source — verify the specific product. For rulings, consult a qualified scholar.

## What's here
- `index.html` — a self-contained, searchable/filterable E-number lookup (vanilla JS, no build step).
- `data.json` — the full dataset (672 rows).

## Columns
`e_code`, `common_name`, `function`, `halal_status` (HALAL / MUSHBOOH / HARAM), `source_dependent`, `concern_tag`, `summary`, `source_url`, `last_reviewed`.

## Check a whole label
This reference covers additives in isolation. To analyse an entire ingredient list — additives, derivatives, and labels in 14 languages — use the free [HalalLens halal scanner](https://app.halallens.no), a no-install [halal app](https://app.halallens.no) that runs in your browser and highlights the haram and mushbooh ingredients for you.

## Data & license
Dataset mirror: [halallens-no/e-number-halal-status on HuggingFace](https://huggingface.co/datasets/halallens-no/e-number-halal-status).
Data licensed **CC BY 4.0** — attribute **HalalLens** with a link to https://halallens.no. Page code: MIT.

## Source
Maintained by [HalalLens](https://halallens.no). Each row's `source_url` links to the continuously-updated, source-cited entry.
