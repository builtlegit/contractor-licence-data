# Method note: Built Legit open contractor licence data

Status: prepared, not published. Version = the date the state files were read.

## Where the rows come from

1. `pipeline/collect.py` downloads each state agency's own bulk file (or the state open-data portal's copy of it) and records the address, date read and SHA-256 of every file in `raw/manifest.json`.
2. `pipeline/normalize.py` and `pipeline/publish.py` map each file to one common layout and write one gzip CSV per state to the site (`/data/open/<st>.csv.gz`). `pipeline/verify.py` checks every record's structure and re-reads a sample from the raw files; `pipeline/spotcheck.py` compares profiles to the raw state files.
3. This release (`build_release.py`) only reads those published CSVs. It changes no value. It writes the same rows again as gzip CSV and as typed Parquet, adds `state_summary.csv`, `sources.csv` and `manifest.json`, and writes the cards for each host from the data itself, so a card cannot disagree with its files.

## What was derived, and how

- `status`: the agency's status text (kept in `status_as_published`) mapped to active, listed, inactive, expired, suspended or other. `listed` means the file gives no status (Texas TDLR).
- `trades`: Built Legit's grouping of licence classes into general, electrical, plumbing, hvac, roofing and similar keys. Convenience only.
- `state_summary.csv`: shares are counted over all rows in that state's file. A share is left empty when no row in the state carries the field, because that file does not publish it.

## Personal data (decision for the mirrors)

- `business_phone` is dropped from every mirror by default. Many licences are held by one-person businesses, and the number the agency publishes is often the owner's own phone. The site shows it beside the record where the agency publishes it; a permanent archive with a DOI (Zenodo) cannot later remove it. Run with `--with-phone` only if the owner decides otherwise.
- Business names stay, because the name on the licence is the record itself. Some are a person's own name (sole proprietors); that is how the agency publishes the licence.
- No street addresses, email addresses or licence holders' personal details are in the published files (the pipeline drops them; for Texas plumbing, the holder's name, street address and phones are dropped and a row whose company is only the holder's own name is left out).

## Source terms (checked 2026-11-27)

| Source | Terms found | How checked |
|---|---|---|
| Washington L&I, general file (data.wa.gov `m8qx-ubtq`) | Open Data Commons Public Domain Dedication and License | dataset metadata via `data.wa.gov/api/views/m8qx-ubtq.json` |
| Washington L&I, insurance file (`ciwg-agsx`) | Public Domain | same, `ciwg-agsx.json` |
| Washington L&I, bond file (`bzff-4fmt`) | no licence field set | same; unconfirmed, treat as a public record |
| Oregon CCB, active licences (data.oregon.gov `g77e-6bhs`) | Public Domain U.S. Government (portal label) | `data.oregon.gov/api/views/g77e-6bhs.json`; ORS 276A.356 bars use restrictions on publishable data |
| Texas TDLR, All Licenses (data.texas.gov `7358-krk7`) | no licence field set | `data.texas.gov/api/views/7358-krk7.json`; unconfirmed, public record |
| Texas TSBPE free licensee list | published free for download ("free licensee list") | source page; no licence text found |
| California CSLB data portal | free download; ca.gov conditions of use: "information presented on this website, unless otherwise indicated, is considered in the public domain. It may be distributed or copied as permitted by law." | https://www.ca.gov/use/ read 2026-11-27; CSLB's own conditions page not retrieved (unconfirmed) |
| Florida DBPR extracts | public records (Florida Statutes chapter 119); no licence text found | source page; unconfirmed |
| States added after 2026-11-27 (see `sources.csv`) | to check per source before publishing | Illinois data.illinois.gov `pzzh-kp68` is labelled ODbL in the site's notes: if Illinois is in the release, its rows are under ODbL's share-alike terms and the card must say so |

Choice: CC BY 4.0 for the compilation, the agencies' records under their own terms. This is consistent with every source above that states a licence (public domain or PDDL) and with the site. Not checked by a lawyer.

## Re-derive and check

```
cd ~/ventures/built-legit
PY=/path/to/python-with-pandas-and-pyarrow
$PY -I distribution/DATA_RELEASE/build_release.py --live-only      # what the live site serves today
$PY -I distribution/DATA_RELEASE/build_release.py --check-live     # after the next deploy: fails if a state is not live
```

The script exits non-zero on any row from another state, a non-numeric amount, a malformed date or a missing source folder. `manifest.json` holds the row count and SHA-256 of every file; compare it before each upload.

## Limits

California's file holds only licences CSLB lists as current or suspended. Florida and Texas TDLR carry no bond or insurance. `actions` counts only what the files read contain. Coverage notes per state are in `state_summary.csv`. The data is a snapshot; never quote mirror download counts as reach (most early downloads are machines and our own checks).
