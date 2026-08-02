> **Historical snapshot (archived).** This repository preserves the public
> source snapshot associated with TrialDiff event-class v0.1.1
> ([Zenodo DOI 10.5281/zenodo.20816639](https://doi.org/10.5281/zenodo.20816639)),
> which carries [Erratum E1](https://github.com/AMBRA7592/trialdiff/blob/main/ERRATA.md).
> Do not use v0.1.1 for corrected event-class counts. Active development and
> the canonical source are at [AMBRA7592/trialdiff](https://github.com/AMBRA7592/trialdiff);
> the corrected v0.1.2 dataset is [10.5281/zenodo.21755258](https://doi.org/10.5281/zenodo.21755258).

# TrialDiff

TrialDiff turns public ClinicalTrials.gov protocol-amendment history into
claim-bounded Evidence Records: deterministic JSON records with stable IDs,
provenance hashes, explicit supported claims, explicit non-claims, and
uncalibrated triage metadata.

The current citable artifact is the Zenodo dataset:

- **TrialDiff Event-Class Evidence Records v0.1.1**
- DOI: <https://doi.org/10.5281/zenodo.20816639>
- Corpus: breast-cancer phase 2-3 interventional trials, 100-study working set
- Records: 100 Evidence Records across 52 trials
- Manifest: `event_class_records_v0.1.1/MANIFEST.sha256`

The Zenodo deposit is the authoritative package for the v0.1.1 record set. This
repository is a sanitized public source tree for the pipeline, frontend, and the
byte-matching deposited package.

## What This Repository Contains

- `trialdiff/` - Python pipeline modules for ClinicalTrials.gov history fetch,
  patch handling, deterministic event classes, provenance, and Evidence Record
  generation.
- `scripts/export_event_class_package.py` - exports the event-class package from
  a generated database.
- `scripts/validate_event_class_package.py` - validates a package against its
  database and manifest expectations.
- `scripts/sqlite_to_postgres.py` - exports the SQLite working database to a
  PostgreSQL/Neon load script.
- `frontend/` - Astro frontend used by <https://trialdiff.vercel.app>.
- `event_class_records_v0.1.1/` - the self-contained, manifest-verified record
  package matching the Zenodo v0.1.1 deposit.

Local SQLite databases, private calibration crosswalks, deployment secrets, and
generated dependency/build folders are intentionally not included.

## Event-Class Package

The v0.1.1 package contains:

- `records/` - 100 canonical Evidence Record payloads.
- `docs/` - the Evidence Record primitive spec and severity calibration /
  decoupling notes cited by the methods note.
- `VALIDATION.md` - package counts, rule-set hashes, determinism evidence, and
  boundary-analysis counts.
- `MANIFEST.sha256` - SHA-256 hashes for every included record, doc, and
  validation file.

Verify the package:

```bash
cd event_class_records_v0.1.1
shasum -a 256 -c MANIFEST.sha256
```

Expected structural counts:

- records: 100
- trials represented: 52
- event-class memberships: 113
- event-class counts: 1 / 80 / 10 / 9 / 13
- overlap counts: 88 / 11 / 1

The multi-class worked record is:

```text
evt_NCT04278144_v33_v34_bdd9f29ed71e
canonical_hash=e160c1c85806e768f64a8b6cbf27c42fb00f847acd2c4b1b68e59583a3e3cb6a
```

## Claim Boundary

Evidence Records assert structural facts about public registry changes. They do
not assert misconduct, regulatory non-compliance, manuscript non-disclosure,
harmlessness, clinical significance, or sponsor intent.

`triage_label` is deterministic, reproducible, uncalibrated metadata. It is not
a validated review-priority score and not a finding. The certifiable layer in
v0.1.1 is definitional event-class membership.

## Running Checks

Python tests:

```bash
python3 -m pytest
```

Frontend checks:

```bash
cd frontend
npm install
npm run check
npm run build
```

The frontend expects a `DATABASE_URL` for live data access. Do not commit local
database URLs or `.env` files.

## License

Unless otherwise noted, this repository is released under CC-BY-4.0, matching
the Zenodo dataset license. Reuse should cite the Zenodo v0.1.1 DOI above.
