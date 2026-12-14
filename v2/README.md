# quranbot-data-dev — v2 knowledge datasets

This folder publishes the QuranBot knowledge datasets under a reorganized
v2 layout. The v1 flat files at the repository root (adhkar.json,
data_quran.json, azkar.json, prayerTimesData.json, quran/, audio/,
azkar-images/) are frozen for backward compatibility and MUST NOT change.

## Layout

- `knowledge/manifest.json` — the integrity manifest: one entry per dataset
  with its relative file path, SHA-256 of the canonical JSON, and entry count.
- `knowledge/<category>/<dataset>.json` — the datasets, grouped by theme:
  - `quran-studies/` — tajweed, surah statistics, topic index, rare words,
    parables, prostration places, numbers
  - `creed/` — nations, angels, hereafter, prophets, names of Allah
  - `worship/` — prayer, fasting, pilgrimage, supplications, ruqya
  - `creation/` — cosmic signs, animals, plants
  - `people/` — women, places

## Consumers

QuranBot loads these files at runtime through its CDN configuration
(`CDN_BASE_URL` + `CDN_KNOWLEDGE_MANIFEST` in its environment files).
The manifest checksums let the bot verify transport integrity after each
fetch.

## Publishing rules

- Dataset content changes MUST be accompanied by an updated manifest
  (sha256 + entries) in the same commit.
- Never rename or move an existing v2 file; add new paths instead.
- The v1 root files stay frozen exactly as they are.
