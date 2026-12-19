# BeenRead catalog data

Public, data-only distribution of optional on-device catalog language packs
for the BeenRead app. This repository contains no application code and no
personal data.

## Packs

| Pack | Works | Download (gzip) | On device |
| --- | ---: | ---: | ---: |
| Russian (`ru-catalog.sqlite.gz`) | 5,928 | 3,773,111 bytes | 9,256,960 bytes |
| Hebrew (`he-catalog.sqlite.gz`) | 1,997 | 1,073,391 bytes | 2,777,088 bytes |

`manifest.json` lists each pack with its schema version, data version,
record counts, exact sizes and SHA-256 hashes of both the gzip file and the
unpacked SQLite database. Clients must verify both hashes before use.
Published pack files are immutable: a new data version is published as a new
release, existing assets are never replaced.

These are experimental, incomplete catalogs built from a bounded sample.
They do not claim complete coverage of books in Russian or Hebrew, complete
series, or verified language for every title. In the Russian pack, 5,428
works have language evidence (a Russian-tagged edition or title) and 500 are
Cyrillic-script candidates whose language is not verified.

## Sources and licenses

Only data with permitted redistribution is included:

- **Open Library** (Internet Archive) — bibliographic records from the
  official monthly data dumps (2026-11-30) and a small pinned probe snapshot
  from the Open Library API. Open Library data is available under the
  [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
  public domain dedication. Source: https://openlibrary.org/developers/dumps
- **Wikidata** — a small number of title/author labels, series links and
  external identifiers. Wikidata structured data is available under
  [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
  Source: https://www.wikidata.org

Derived fields (normalized search forms, transliteration candidate keys,
full-text indexes) are generated from the above sources by the BeenRead
catalog build scripts.

Not included: book descriptions or annotations from any source, cover
images (only numeric Open Library cover IDs, which clients resolve against
Open Library's cover service), and any data from sources without a clear
redistribution license.

## Format

Each pack is a read-only SQLite database (schema v2, contentless FTS5 with
`unicode61` and `trigram` tokenizers), gzip-compressed. Tables: works,
titles, authors, author_names, work_authors, editions, edition_languages,
edition_isbns, external_refs, series, series_titles, series_members, meta,
plus FTS indexes. Every record carries its source provenance.
