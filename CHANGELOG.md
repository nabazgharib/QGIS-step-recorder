# Changelog

## 1.1.5
- Added German (Deutsch) as an instruction language.

## 1.1.4
- First stable release: promoted from experimental (`experimental=False`). No functional changes since 1.1.3.

## 1.1.3
- Qt6 compatibility (plugin repository checker): every Qt enum is now scoped (`Qt.Orientation.Vertical`, `QDialogButtonBox.StandardButton.Ok`, ...) via `compat.py`; `exec_` replaced by a Qt5/Qt6-safe helper; `log.py` no longer uses `Qgis.Warning`.
- Added a test that rejects unscoped enums.

## 1.1.2
- Security scan (Bandit) fixes: every `except` block now logs instead of silently passing
  (new `log.py`; unexpected errors appear in *Log Messages > StepRecorder*).
- Renamed the i18n key `text_secret` to `text_masked` (false-positive "hardcoded password").
- Added `tests/test_security_patterns.py` so these patterns cannot come back.

## 1.1.1
- Fix: menu capture on QGIS 4 (Qt6) - `QAction.associatedWidgets` was removed.

## 1.1.0
- Added Kurdish Sorani (کوردی سۆرانی).
- Menu clicks are also captured through menu signals.
- Opening of menus, submenus and toolbar drop-down lists is recorded with a screenshot.

## 1.0.0
- First release.
