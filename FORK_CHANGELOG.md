# GuardSurface CN Fork Changelog

This file records changes maintained by the GuardSurface CN fork. Upstream OpenEASD changes remain documented in `CHANGELOG.md`.

## 2026-05-31

- Started GuardSurface CN as a Chinese-localized derivative of OpenEASD.
- Added explicit fork attribution and MIT license lineage in `README.md`, `README.zh-CN.md`, and `FORK_NOTICE.md`.
- Rebranded the visible frontend shell, login page, setup page, HTML title, and Python package metadata.
- Added HSTS checks to `web_checker`:
  - `missing_hsts` for HTTPS responses without `Strict-Transport-Security`.
  - `weak_hsts` for HSTS headers with missing or less-than-six-month `max-age`.
  - HTTP URLs are skipped to avoid false positives.
- Added unit coverage for missing, weak, strong, and HTTP-skipped HSTS behavior.

## Near-Term Maintenance Plan

- Publish clearer Chinese deployment instructions.
- Add an operator guide for interpreting common findings and false positives.
- Track small upstream bug fixes that are useful for self-hosted Chinese-language deployments.
- Keep upstream attribution visible and avoid presenting this fork as the original OpenEASD project.
