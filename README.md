# Global Social Media Meme Popularity & Virality Metrics Dataset

> Cross-platform viral meme popularity scores, engagement rates, and spread metrics — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-10,000-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`10,000` total rows, `0.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/global-social-meme-popularity-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `synthetic_meme_dataset.parquet` | 10,000 | 0.39 MB | [Download Parquet](https://github.com/everyinfra/global-social-meme-popularity-dataset/rel |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `synthetic_meme_dataset.parquet` | 10,000 | 0.39 MB | Meme ID, Meme Name, Platform, Region, Date |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/global-social-meme-popularity-dataset/releases/download/v2026.12/synthetic_meme_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("synthetic_meme_dataset.parquet")
```

## Schema Preview (`synthetic_meme_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Meme ID` | `VARCHAR` |
| `Meme Name` | `VARCHAR` |
| `Platform` | `VARCHAR` |
| `Region` | `VARCHAR` |
| `Date` | `VARCHAR` |
| `Views` | `VARCHAR` |
| `Likes` | `VARCHAR` |
| `Shares` | `VARCHAR` |
| `Comments` | `VARCHAR` |
| `Sentiment Score` | `VARCHAR` |

## Weekly Rolling Snapshots & Live API Extension

We refresh this repository on a recurring schedule via GitHub Actions. If your pipeline needs real-time or custom-filtered records beyond the static release, run `scripts/fetch_latest.py` with an [EveryInfra API key](https://everyinfra.com/?ref=g3-gh-gmeme-c&utm_source=github&utm_medium=dataset&utm_campaign=global-social-meme-popularity-dataset) (Monitor live viral content across TikTok, Reddit, Instagram, and X via EveryInfra.).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset swathishekarand/global-meme-popularity-dataset and original public platform records) and enriched with reproducible refresh tooling._
