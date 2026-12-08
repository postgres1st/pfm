# postgres1st/pfm — read-only mirror of Percona Monitoring and Management

This repository is an unmodified copy of [percona/pmm](https://github.com/percona/pmm).
Its `main` branch is updated by fast-forward only, from `percona/pmm` `main`, and nothing
else is committed to it. It exists so that Postgres1st's PostgreSQL-only distribution can
pull upstream changes from a place we control.

**Please do not open issues or pull requests here.** They are not read.

- Product: **Postgres1st WatchTower**, a PostgreSQL-only distribution derived from PMM,
  is developed in `postgres1st/PGFWatchtower`. Report product issues there.
- Upstream issues belong to [percona/pmm](https://github.com/percona/pmm/issues).
- History: the earlier state of this repository, which carried Postgres1st's own
  changes on top of PMM, is kept on the `pre-mirror` branch, with its release tags.
- The default branch of this repository is `mirror-ops`, which holds only this README.
  `main` is the mirror.

## Licence and attribution

The mirrored code is licensed as upstream states (GNU AGPL-3.0 at the root, Apache-2.0
in some directories); see the licence files inside `main`. Copyright in it remains with
Percona LLC and the other original authors. "Percona" and "Percona Monitoring and
Management" are trademarks of Percona LLC; this repository is not affiliated with or
endorsed by Percona.
