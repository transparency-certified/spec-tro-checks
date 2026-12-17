# spec-tro-checks

This repository checks the TRACE specification's own [Complete
Example](https://transparency-certified.github.io/trace-specification/docs/tro-declaration-format#complete-example)
with [`tro-checks`](https://github.com/transparency-certified/tro-checks).
The results are in [`reports/`](reports).

This repository does not define its own checks. It performs those defined by
the `tro-checks` module on the candidates in this repository.

## Key files

| File | What it is |
| --- | --- |
| [`candidates/`](candidates) | The candidates checked, one `.jsonld` file each. |
| [`candidates/manifest.json`](candidates/manifest.json) | Describes each candidate and lists its targets. Each target names a tier and a version. |
| [`reports/`](reports) | The reports of what the checks found. The report for each target is listed in [`reports/README.md`](reports/README.md). |
| [`Dockerfile`](Dockerfile) | Requires `tro-checks`. |

## Running it

In the top-level directory of a clone of this repository, build the Docker image:

```
make build-image
```

Regenerate the reports:

```
make build-reports
```
