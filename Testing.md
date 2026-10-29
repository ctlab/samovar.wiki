# Testing

SAMOVAR has two pytest suites. Install through `./install.sh`, then use its configured Python:

```bash
python -m pytest -m mandatory
python -m pytest -m optional
```

Ordinary push/PR CI runs mandatory tests. The Full integration workflow runs both suites and public examples with their required programs installed. `pytest --collect-only -q -m mandatory` shows the core selection without executing tools.

## Mandatory behavior

Keep fast local checks of pipeline wiring, sample/read identity, ground truth, annotation and abundance schemas, model training/application compatibility, failed-stage handling, argument forwarding and stage/tool import contracts. This includes small actual CLI, Snakemake, native combiner and ISS runs. Unit tests can be mandatory when a failure would produce wrong scientific results or break integration.

Core tests receive private config/cache directories, the installed core executable paths, and the tiny NCBI-shaped taxonomy fixture in `tests/data/taxdump`. They do not need a complete NCBI taxdump. Unexpected external DNS/HTTP access fails instead of silently downloading data or waiting through retries; HTTP proxy URLs are checked too. Local HTTP test servers are allowed. Transport mocks should return small valid data; the real downloader/taxonomy/program integration belongs in optional.

## Optional behavior

Keep useful native ecosystem integrations, live downloads, full end-to-end examples, torch training, OPAL/R/MAG toolchains, detailed report layout, resource tuning and adapter-specific edge cases as optional. The generic contracts for those extension points still run in mandatory. Checking an adapter against a stub does not establish native-program compatibility, and a dependency skip is not integration coverage.

Do not import or probe optional runtimes during pytest collection. Check dependencies when their test executes. Keep test output under `tmp_path` or a temporary directory, away from existing run trees and the live install config.

Remove redundant source-layout/constant checks, weak presence-only duplicates and runners that repeat already-collected baseline contracts. Do not remove a useful regression solely because it describes an old or unusual input.

The checkout contains a detailed test suite guide in `tests/README.md`. See also the [contribution guide](https://github.com/ctlab/samovar/blob/main/CONTRIBUTING.md).
