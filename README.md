# Built Legit: US contractor licence records from 5 state licensing agencies

**Source of truth:** [builtlegit.com](https://builtlegit.com/). This is a mirror of the open data at [https://builtlegit.com/data/open/](https://builtlegit.com/data/open/); the method is at [https://builtlegit.com/data/open/method/](https://builtlegit.com/data/open/method/). Look up one contractor at [https://builtlegit.com/lookup/](https://builtlegit.com/lookup/) (Spanish: [https://builtlegit.com/es/buscar/](https://builtlegit.com/es/buscar/)). State rules: [https://builtlegit.com/states/](https://builtlegit.com/states/).

569,755 contractor licence records from the official bulk files of state licensing agencies in 5 US jurisdictions (California, Florida, Oregon, Texas, Washington), in one common layout, read 2026-11-27. Each row names the official file it came from and the date read. A business that is not found here is not thereby unlicensed. Not for employment, tenant or credit screening. Source of truth and lookup: https://builtlegit.com

## Files

| State | Agency | Rows | Data file |
|---|---|---:|---|
| California | Contractors State License Board (CSLB) | 233,836 | `data/ca.csv.gz` |
| Florida | Florida Department of Business and Professional Regulation (DBPR), Construction Industry Licensing Board | 95,925 | `data/fl.csv.gz` |
| Oregon | Oregon Construction Contractors Board (CCB) | 45,889 | `data/or.csv.gz` |
| Texas | Texas Department of Licensing and Regulation (TDLR) | 41,523 | `data/tx.csv.gz` |
| Washington | Washington State Department of Labor & Industries (L&I) | 152,582 | `data/wa.csv.gz` |
| **Total** | | **569,755** | |

Also: `<st>.parquet` and `all_states.parquet` (same rows, typed; attached to each tagged GitHub release, and in the Hugging Face and Kaggle copies), `state_summary.csv`
(rows by status, and the share of current rows (status active or listed) carrying a bond, liability insurance or a workers'
compensation exemption entry, per state; an empty cell means that state's file does not carry the field, not zero), `sources.csv` (every official file read, with its address,
date read and checksum), `manifest.json` (row counts and checksums of every file here), `METHOD.md`.

## Columns

| Column | Meaning |
|---|---|
| `state` | Two-letter code of the state whose agency published the record |
| `licence_number` | Licence or registration number as the agency writes it |
| `business_name` | Business name on the record, as published |
| `city` | City on the record |
| `region` | State or region of the business address (can differ from state) |
| `county` | County, where the state file gives one |
| `classes` | Licence classes or types as published, separated by a vertical bar |
| `trades` | Built Legit trade keys derived from the classes (convenience grouping, not an official field) |
| `status` | Normalised status: active, listed, inactive, expired, suspended or other |
| `status_as_published` | The agency's own status text |
| `issued` | Issue date (YYYY-MM-DD), where published |
| `expires` | Expiry date (YYYY-MM-DD), where published |
| `bond_company` | Surety named on the record, where published |
| `bond_amount` | Bond amount in US dollars, where published |
| `workers_comp` | Workers' compensation filing as published (for example Exempt), where published |
| `insurance_company` | Liability insurer named on the record, where published |
| `insurance_amount` | Liability insurance amount in US dollars, where published |
| `actions` | Number of disciplinary actions attached from the state files read; 0 does not mean none exist |
| `source_file` | Name of the official file the row came from (see sources.csv) |
| `date_read` | Date the official file was read (YYYY-MM-DD) |

The column(s) `business_phone` published on the site are left out of this mirror; see METHOD.md.

Empty means the state file does not carry that field for that record. It never means zero or "none".

## Read this before using the data

- A snapshot as of the date read. Licence status changes daily: check the agency's own lookup before relying on one record (`state_summary.csv`, column `official_lookup`).
- Coverage differs by state. Some files hold only current licences; some leave out whole trades (for example Texas does not license general contractors or roofers at state level). Each state's coverage note is in `state_summary.csv`.
- Describe a missing business as "not found in the state record", never as unlicensed.
- `actions` counts only actions in the files read. 0 does not mean the contractor has no complaints or discipline.
- Built Legit is not a consumer reporting agency. Do not use this data for employment, tenant or credit screening.

## Also published at (verified 2026-11-29)

- **Canonical Web Hub (27 US jurisdictions, 1,344,440 official records / 889,348 current):** https://builtlegit.com/data/open/
- **CERN Zenodo Archival DOI:** [10.5281/zenodo.24617755](https://doi.org/10.5281/zenodo.24617755) ([Record](https://zenodo.org/records/24617755) · [Community](https://zenodo.org/communities/builtlegit))
- **Hugging Face Dataset:** https://huggingface.co/datasets/BuiltLegit1/us-state-contractor-licensing-registry-2026
- **GitHub Data Mirror:** https://github.com/builtlegit/contractor-licence-data
- **Machine-Readable Discovery:** [ai-data.json](https://builtlegit.com/.well-known/ai-data.json) · [RFC 10008 search](https://builtlegit.com/.well-known/search) · [llms.txt](https://builtlegit.com/llms.txt)

Full live coverage on builtlegit.com spans 27 US jurisdictions (1,344,440 records; 889,348 current active; 3,887 bulk disciplinary records across CA 1,832, FL 768, CO 662, IL 625; California CSLB 234,547 current licences with 114,277 = 48.72% workers'-comp exempt; 276,653 live records across AZ, NV, OR, and WA). An additional 317 compliance-verified ZIP and trade open-data shards (418,576 records) are staged for edge open-data distribution (`bl-open-data`).

## Licence and credit

The compilation (selection, common layout, normalised `status`, derived `trades`, documentation) is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The underlying records are public records of the agencies named above;
Built Legit claims no ownership of them and each agency's own terms continue to apply (see METHOD.md, "Source terms").

Cite as: Built Legit (2026). Built Legit: US contractor licence records from 5 state licensing agencies. Version 2026-11-29. DOI: 10.5281/zenodo.24617755. https://builtlegit.com/data/open/. CC BY 4.0.
For a single record, name the agency and the date read, for example "Source: Oregon Construction Contractors Board, read 2026-11-27, via Built Legit".

Corrections: https://builtlegit.com/corrections/ · Contact: hello@builtlegit.com
