# cf-hoover

A Spring Boot service that gathers usage reports from many [cf-butler](https://github.com/cf-toolsuite/cf-butler)
instances, one for each foundation, and combines them. `docs/` has the guides, linked from `README.md`.

## Commands

Use Java 25, the version in `pom.xml` (`.sdkmanrc` is older).

```bash
./mvnw --batch-mode clean verify   # full build with tests, the same as CI
```

## Rules

- The code is in `src/main/java/org/cftoolsuite/cfapp/`.
- [cf-hoover-ui](https://github.com/cf-toolsuite/cf-hoover-ui) and
  [cf-archivist](https://github.com/cf-toolsuite/cf-archivist) read this service's endpoints. Don't rename or remove a
  field without checking both.
- When an endpoint or setting changes, update `docs/ENDPOINTS.md` or `docs/CONFIGURATION.md`.
- `scripts/deploy*` and `scripts/destroy*` change a real foundation, and destroy deletes the app and its settings. Ask
  before running them.
- This repo is public. Never commit a real foundation address, password or token. `config/*.json` and
  `application-*.yml` files are ignored by Git; copy the examples in the docs and keep real values there.
- Dependency updates come from Renovate. Leave them to their own pull requests, unless a security fix needs one.
- Keep the versions pinned for security in `pom.xml`. Don't remove one without checking its advisory.

## Changes

Work on a branch and open a pull request against `main`. CI builds every push, and CodeQL scans pull requests. A release
is started by hand on GitHub, so ask first.
