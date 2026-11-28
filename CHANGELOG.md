# Changelog

Releases of the `libfprint-goodixtls` package. Older entries are in the spec's `%changelog`.

## 1.94.9-8 - 2026-11-28

### Fixed

- Template study missed presses that qualified for learning: the scan stopped at the first enrolled sample that
  passed (score 7 or more), even if a later one would have reached the learning score of 10. The accept and
  learning thresholds are unchanged.

### Upgrade notes

`sudo dnf upgrade --refresh libfprint-goodixtls`, then `sudo systemctl stop fprintd`. No re-enrolment needed;
learned samples are kept.
