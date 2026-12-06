# trend

Landing page and presentation home for the trend family of climate
records (the ocean, and near-surface air): daily satellite and
reanalysis fields reduced to exact, mergeable statistics on S2 level-5
cells, kept current on Pawsey.

| record | sources | site | repo |
|---|---|---|---|
| sea surface temperature | NOAA OISST v2.1, GHRSST MUR | https://mdsumner.github.io/trend.sst/ | [mdsumner/trend.sst](https://github.com/mdsumner/trend.sst) |
| sea level anomaly | Copernicus Marine DUACS L4 | https://mdsumner.github.io/trend.sla/ | [mdsumner/trend.sla](https://github.com/mdsumner/trend.sla) |
| chlorophyll-a | ESA OC-CCI v6.0 | https://mdsumner.github.io/trend.chl/ | [mdsumner/trend.chl](https://github.com/mdsumner/trend.chl) |
| sea ice | NSIDC sea ice concentration CDR | https://mdsumner.github.io/trend.ice/ | [mdsumner/trend.ice](https://github.com/mdsumner/trend.ice) |
| air temperature | ERA5 2 m temperature (daily mean, max, min) | https://mdsumner.github.io/trend.t2m/ | [mdsumner/trend.t2m](https://github.com/mdsumner/trend.t2m) |

Engine: [hypertidy/grist](https://github.com/hypertidy/grist).

Every record's site links back here (the "trend family" pill in its
nav); a new record gets a card on `docs/index.html` and a row above.

## The site kit

All five sites share one look and one landing page, the S2 cell
explorer, from the kit in `kit/` (header and tabs, CSS, the family
registry `records.js`, and the explorer, status, modes and mechanics
modules). Each site carries a vendored copy and a small `site.js`; the
kit is edited here and copied out with

    tools/kit-sync ../trend.sst ../trend.sla ../trend.chl ../trend.ice ../trend.t2m

then committed in each site. See `kit/README.md` for the site config,
views (Equal Earth by default, transverse Mercator for trend.ice) and
the data contract.

The page is `docs/index.html`, served by GitHub Pages from `main` /
`docs`. It is a single static file with no build step.

## Working repos on Setonix

Each record's clone lives in `$MYSOFTWARE/<repo>` (persistent), its data
and job logs in `$MYSCRATCH/<repo>`: the clone's gitignored paths
(`sums/`, `mapping/`, catalogs) are symlinks to scratch, so scripts keep
their relative paths. `tools/move-to-software.sh <repo>` makes that
layout from an old scratch clone (dry run unless `--go`); then set the
scrontab entry's `--chdir` to the new clone.

## Scheduled jobs (scrontab)

Slurm keeps ONE crontab per user and `scrontab <file>` replaces all of
it, so no repo installs its own. Each repo carries a fragment
(`scrontab.txt`; trend.ice `pawsey/scrontab.txt`), and `tools/scron`
builds the installed crontab from the fragments selected in
`$MYSOFTWARE/scrontab.d/` (symlinks to repo fragments, plain files for
jobs that live in no repo; name order = install order):

    scron list | build | diff
    scron enable 10-trend.sst $MYSOFTWARE/trend.sst/scrontab.txt
    scron install        # shows the diff, backs up the installed crontab, asks
    scron disable 10-trend.sst
    scron restore $MYSOFTWARE/scrontab.d/backups/scrontab-<time>.txt

Every install and restore keeps a backup in `scrontab.d/backups/`.
`scron` refuses a fragment whose `--chdir` does not exist.
