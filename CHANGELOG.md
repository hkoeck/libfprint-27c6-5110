# Changelog

Releases of the `libfprint-goodixtls` package. Older entries are in the spec's `%changelog`.

## 1.94.9-12 - 2026-12-23

### Fixed

- When the sensor cannot read a press and asks for another one, the next press now counts. Before, its result was thrown
  away even if the finger matched, and a third press was needed. The journal showed
  `fpi_device_verify_report: assertion 'data->result_reported == FALSE' failed` each time.

### Upgrade notes

`sudo dnf upgrade --refresh libfprint-goodixtls`, then `sudo systemctl stop fprintd`. No re-enrolment needed; learned
samples are kept.

## 1.94.9-11 - 2026-12-23

### Security

- Matching is stricter: a press now needs 10 matching points instead of 7 (9 when turned). At 7, a middle finger was
  accepted once in a test of ten presses, against an enrolled index finger; that test ran another build of the driver
  with the same limit. With this release 40 presses of four other fingers were all rejected, the best at 6 points, and
  10 of 10 presses of the enrolled finger matched. On recorded presses about 3 in 100 genuine ones are lost.

### Changed

- Template study learns only from presses that reach 13 points, before 10: it stays three above the limit.

### Fixed

- Verifying or enrolling no longer hangs forever when the sensor fails or goes silent while the encrypted connection is
  set up, and cancelling at that moment no longer breaks the setup off half way, which could lock up the sensor. The fix
  is [iHat3Microsoft/libfprint#3](https://github.com/iHat3Microsoft/libfprint/pull/3) by hanscastorp78.

### Upgrade notes

`sudo dnf upgrade --refresh libfprint-goodixtls`, then `sudo systemctl stop fprintd`. No re-enrolment needed; learned
samples are kept. If your finger is now rejected more often, enrol it again with the presses spread over position and
angle.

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
