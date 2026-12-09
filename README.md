# Open data document corpus

Office documents published by European public bodies under open licences, kept here so the
documents a test uses stay the same when the portals change or remove them. Used by
[fidelity-bench](https://github.com/Euro-Office/fidelity-bench) to rate how Euro-Office renders
real-world documents.

## Layout

- `docx/`, `xlsx/`, `pptx/`, `odt/`, `ods/`: the documents, unchanged, byte for byte as their
  publishers released them
- [`sources.tsv`](sources.tsv): per file its publisher, licence (SPDX), the dataset on
  [data.europa.eu](https://data.europa.eu), where it was downloaded from, when, and its sha256
- [`REUSE.toml`](REUSE.toml) and [`LICENSES/`](LICENSES): licence and copyright holder per file,
  following the [REUSE](https://reuse.software) specification (`reuse lint`)

Files never change once added: a newer version of a document is a new file. Tests pin a commit.

## How the files were chosen

Found through data.europa.eu, which harvests the national open data portals: office files whose
dataset carries an open licence, that are what their extension says, under 5 MB, and that
downloaded twice with the same content.

Then screened one by one, and left out when they contain:

- personal data of private individuals: names, private e-mail addresses or phone numbers,
  payments or aid to named people, sole traders trading under their own name
- photos of identifiable people, or stock photos the dataset licence may not cover
- named staff with their pay

Kept: names of public bodies, companies and associations; functional contact addresses
(`info@`, `press@`); public officials named in their official role; author names in document
metadata and comments, as published.

Found something that shouldn't be here? Open an issue without quoting the personal data; the
file is removed.

## Licences

| Licence | SPDX | Attribution |
|---|---|---|
| Creative Commons Attribution 4.0 / 3.0 Austria | `CC-BY-4.0`, `CC-BY-3.0-AT` | publisher, dataset link, licence link |
| Licence Ouverte / Open Licence 1.0 and 2.0 (France) | `LicenseRef-etalab-1.0`, `etalab-2.0` | publisher and date of last update |
| UK Open Government Licence 3.0 | `OGL-UK-3.0` | "Contains public sector information licensed under the Open Government Licence v3.0." |
| Open Licence of the Republic of Croatia | `LicenseRef-hr-open-licence` | publisher, date of last update, dataset link |
| Datenlizenz Deutschland – Namensnennung 2.0 | `DL-DE-BY-2.0` | publisher, licence, dataset link |
| Datenlizenz Deutschland – Zero 2.0, CC0 1.0 | `DL-DE-ZERO-2.0`, `CC0-1.0` | none |

The licences are as the publishers declared them on their portals; `sources.tsv` links each
dataset. None of them covers personal data, logos or trademarks in a document, and none implies
endorsement by the publisher. When you share anything derived from these files, keep the
attribution in `sources.tsv` with it.

The repository's own files (this README, `sources.tsv`, the workflows) are CC0-1.0.
