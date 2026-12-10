# Contributing

Thanks for helping. Bug reports, ideas and pull requests are welcome. For a larger change, open an issue
first, so we can agree on the approach before you spend time on it.

## Never post personal data

This repository is public, and every commit stays public. Never include tokens, `verdi_state.json`, HAR
files, screenshots of a browser's network tab, Verdi IDs (GUIDs), your Verdi address or tenant, or anyone's
name, not in issues, pull requests, commits, test fixtures or screenshots. Test data and screenshots use
made-up names and places. Report security problems privately: see [SECURITY.md](SECURITY.md).

## What the integration may call

The integration only reads what your own Verdi account can see, and only changes your own status and
planning, when that is switched on. Every request it makes is listed in
[docs/endpoints.md](docs/endpoints.md), and a test keeps that list equal to the API client's allowlist. A
new request needs an issue first; other writes to Verdi are not accepted.

## Development

Python 3.14. Home Assistant's test package, and the frontend that Home Assistant version needs:

```sh
pip install "pytest-homeassistant==2026.12.1" "ruff==0.17.6"
pip install --no-deps "$(python -c "import json, pathlib, homeassistant.components.frontend as f; print(json.loads((pathlib.Path(f.__file__).parent / 'manifest.json').read_text())['requirements'][0])")"
```

Before you open a pull request:

```sh
python -m pytest -q
ruff check . && ruff format --check .
node --test tests/js/verdi_panel.test.mjs tests/js/verdi_settings.test.mjs
python scripts/check_version.py
python scripts/check_image_metadata.py
```

CI runs lint (ruff), the tests on the current and the oldest supported Home Assistant (2026.4.0, with
`pytest-homeassistant-custom-component==0.13.321`), js-tests (the Node tests above), hassfest, the HACS check, the repo
checks, gitleaks and the app build.

## Versions and changelog

A change to the integration raises its version in `custom_components/verdi/manifest.json` and gets an entry
in [CHANGELOG.md](CHANGELOG.md). The Token Relay app has its own version (`verdi_token_relay/config.yaml`
and `VERSION` in its script) and its own `verdi_token_relay/CHANGELOG.md`; it changes only when the app
itself changes. Documentation-only changes need no new version.

## Dependency updates

Dependabot proposes updates weekly, after a 7-day cooldown (security updates skip it), for the GitHub Actions
(one grouped PR, pinned to commit SHAs), Playwright (`verdi_token_relay/requirements.txt`), ruff
(`requirements_test.txt`) and the app's Python base image (`verdi_token_relay/Dockerfile`).

An action update can be merged as it is. A Playwright or base image update changes the app, so it goes out as
a new app version rather than Dependabot's PR on its own (the image is only published for a new version):

- raise the app's version in `verdi_token_relay/config.yaml` and `VERSION` in its script, and add an entry
  to `verdi_token_relay/CHANGELOG.md`;
- update `playwright==` in the README (twice) and in `docs/standalone-relay.md`, and the image tag in
  `docs/standalone-relay.md`;
- close Dependabot's PR as superseded.

Dependabot doesn't see these; check them by hand, and keep the same cooldown:

| What | Where |
|---|---|
| Home Assistant for the "tests current" job (`pytest-homeassistant`) | `.github/workflows/ci.yml`, this file, and the example in `.github/ISSUE_TEMPLATE/bug_report.yml` |
| ruff in the install line above | this file (same version as `requirements_test.txt`) |
| Node (current LTS) | `node-version` in `.github/workflows/ci.yml` |
| hassfest (tag of `home-assistant/actions`) | `.github/workflows/ci.yml` and `validate.yml` |
| HACS action (latest commit on `main`) | `.github/workflows/ci.yml` and `validate.yml` |
| gitleaks (version and the SHA-256 of its release archive) | `.github/workflows/ci.yml` |

The oldest supported Home Assistant (`hacs.json`, and the "tests minimum" job) only changes on purpose, with
a new integration version.

## License

Contributions are accepted under the project's license, GPL-3.0-or-later with the additional terms in
[ADDITIONAL_TERMS.md](ADDITIONAL_TERMS.md). Please don't change LICENSE, ADDITIONAL_TERMS.md or the
DISCLAIMER files in a pull request.

This project follows a [code of conduct](CODE_OF_CONDUCT.md).
