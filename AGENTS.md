# EU Cloud Prices

As of 2026-12-29, verified against the code

This repository maintains cloud prices for compute instances, Kubernetes control planes, and related services.
It combines manually maintained and automatically fetched provider files into one JSON dataset.
The workflows publish the dataset to Git. It feeds the public site eucloudcost.com, so a wrong price becomes a
wrong public comparison. When the site picks up changes is not established by this repository.

## Where to work

| Topic | Path |
| --- | --- |
| Rules for prices, sources, and pull requests | `CONTRIBUTING.md` |
| Provider prices and their schema | `prices/`, `prices/schema.json` |
| Provider metadata | `providers.json` |
| Fetch command and provider registry | `scripts/fetch_prices.py`, `scripts/fetchers/__init__.py` |
| Provider parsers, shared writer, and reference tables | `scripts/fetchers/` |
| Price validation and change review | `scripts/validate-prices.py`, `scripts/plausibility_check.py` |
| Dataset generation | `scripts/normalize.js` |
| Tests and recorded upstream responses | `tests/`, `tests/fixtures/` |
| GitHub Actions | `.github/workflows/` |

## Updating prices

`CONTRIBUTING.md` is binding: EUR prices from a public source (other currencies converted at the ECB rate),
no guessed values, 730 hours per month, one provider per pull request, no `normalized.json` in it.

1. For a manual update, change the provider file under `prices/`. Its `provider` value must match the
   filename stem. Read the instance's `currency` before comparing amounts.
2. For an automated update, change the applicable fetcher and its fixture-based test. When adding a fetcher,
   register it in `scripts/fetchers/__init__.py`, add its host to `ALLOWED_HOSTS` in
   `scripts/fetchers/common.py`, and add it to the provider list in `tests/test_schema.py`.
3. Use `python scripts/fetch_prices.py --provider all --dry-run` for a networked preview without price-file
   writes. Without `--dry-run`, each successful fetch writes its provider file. The plausibility check
   compares those working changes with `HEAD`.

## Delivery

- **Validate Price Files** runs for pull requests targeting `main` and pushes to `main` that change
  `prices/`, `scripts/`, `tests/`, `requirements-dev.txt`, or `pytest.ini`. It can also be started manually.
- **Update Normalized Data** runs on pushes to `main` that change `prices/`, including merges with price
  changes. It can also be started manually. It runs `node scripts/normalize.js normalized.json` and commits
  the result with `[skip ci]` directly to the branch it runs on, without a pull request.
- **Fetch Prices** runs Fridays at 13:00 UTC or on manual dispatch for one provider or all registered
  providers. It validates successful fetches, checks the price diffs, and opens or updates a pull request
  per changed provider. Hard findings or missing verdicts produce a draft labelled `blocked`. Failed fetches
  are reported in issues. Manual dry runs skip pull request and issue updates. Pull requests opened by this
  workflow do not trigger **Validate Price Files**. Start it manually on the branch before merging.

## Pitfalls

- Change the source JSON or fetcher to update `normalized.json`. The normalizer rebuilds it from `prices/`
  and skips `schema.json`.
- Check the fetcher's return keys before editing an automated price file. The writer replaces entire
  top-level values returned by the fetcher, including any price blocks it supplies.
- Run the plausibility check before committing the price change. It compares against `HEAD` and restores
  timestamp-only changes from `HEAD` in both the working tree and index.
- Review the findings before marking a `blocked` pull request ready.
- Each fetch run with changes recreates `bot/prices-<provider>` from the commit it was started on and
  force-pushes it. Commits added to that branch are lost, so fix the fetcher or its table in
  `scripts/fetchers/data/`. From a feature branch, start the workflow only with `dry_run`.

## CI checks

**Validate Price Files** uses Python 3.11 and runs `pip install -r requirements-dev.txt`,
`python -m pytest tests/ -v`, and `python scripts/validate-prices.py`. Its JSON syntax check runs
`python -m json.tool "$file"` for each `file` in `prices/*.json`.

**Fetch Prices** runs `python scripts/validate-prices.py "${fetched_files[@]}"` and
`SCHEMA_TEST_PROVIDERS="${fetched[*]}" python -m pytest tests/test_schema.py -q` for successful fetches.
If no provider succeeds, the fetch step exits 1 and the checks and pull requests are skipped. Outside dry
runs, one issue then reports the failed workflow.
