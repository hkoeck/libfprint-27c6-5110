# Changelog

Releases of the `libfprint-goodixtls` package. Older entries are in the spec's `%changelog`.

## 1.94.9-10 - 2026-12-22

### Changed

- Tilted fingers are recognised more reliably: a press that fails as captured is now turned by 10 and 20 degrees either
  way instead of only 15. On recorded presses rotated by 20 degrees the match rate rises from 36 to 40 of 40, at
  25 degrees from 27 to 36 of 40. The stricter score of 9 for turned comparisons is unchanged, and all 20 presses of two
  other fingers were still rejected.
- Matching is about 15 times faster with identical scores. A rejected press takes about 0.05 s to compare instead of
  half a second.

### Upgrade notes

`sudo dnf upgrade --refresh libfprint-goodixtls`, then `sudo systemctl stop fprintd`. No re-enrolment needed;
learned samples are kept.

## 1.94.9-9 - 2026-12-22

### Changed

- A finger placed at an angle is now recognised. A press that fails as captured is compared again turned by -15 and
  +15 degrees. On recorded presses rotated by 12 degrees the match rate rises from 23 to 40 of 40, at 20 degrees from
  0 to 36 of 40. Turned comparisons need a score of 9 instead of 7; 20 presses of two other fingers were all rejected.
- A rejected press takes longer to report, about half a second of comparing instead of a third of that.

### Added

- With `FP_SAVE_RAW` set, every raw frame is stored with its own empty frame (`cal_NNNN.bin`). Off by default.

### Upgrade notes

`sudo dnf upgrade --refresh libfprint-goodixtls`, then `sudo systemctl stop fprintd`. No re-enrolment needed;
learned samples are kept.

## 1.94.9-8 - 2026-11-28

### Fixed

- Template study missed presses that qualified for learning: the scan stopped at the first enrolled sample that
  passed (score 7 or more), even if a later one would have reached the learning score of 10. The accept and
  learning thresholds are unchanged.

### Upgrade notes

`sudo dnf upgrade --refresh libfprint-goodixtls`, then `sudo systemctl stop fprintd`. No re-enrolment needed;
learned samples are kept.
