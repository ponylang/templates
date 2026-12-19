# Change Log

All notable changes to this project will be documented in this file. This project adheres to [Semantic Versioning](http://semver.org/) and [Keep a CHANGELOG](http://keepachangelog.com/).

## [unreleased] - unreleased

### Fixed


### Added


### Changed


## [0.6.1] - 2026-12-19

### Fixed

- Fix variable names that start with a keyword ([PR #117](https://github.com/ponylang/templates/pull/117))
- Require a complete raw tag to open a raw block ([PR #124](https://github.com/ponylang/templates/pull/124))
- Close raw blocks at the first end tag after unmatched braces ([PR #126](https://github.com/ponylang/templates/pull/126))
- Reject statement keywords with missing arguments ([PR #127](https://github.com/ponylang/templates/pull/127))

## [0.6.0] - 2026-09-30

### Changed

- Update to work with pony 0.74.0 ([PR #112](https://github.com/ponylang/templates/pull/112))

## [0.5.0] - 2026-09-07

### Changed

- Update to work with ponyc 0.71.0 ([PR #110](https://github.com/ponylang/templates/pull/110))

## [0.4.0] - 2026-09-04

### Changed

- Update to work with ponyc 0.70.0 ([PR #108](https://github.com/ponylang/templates/pull/108))
- Rename `HtmlTemplate` to `HTMLTemplate` ([PR #106](https://github.com/ponylang/templates/pull/106))

## [0.3.2] - 2026-03-14

### Added

- Add sink/visitor interface for split rendering ([PR #83](https://github.com/ponylang/templates/pull/83))

## [0.3.1] - 2026-03-13

### Added

- Add public `scope()` method to TemplateValues ([PR #77](https://github.com/ponylang/templates/pull/77))

## [0.3.0] - 2026-03-06

### Added

- Add else and elseif branches to if blocks ([PR #46](https://github.com/ponylang/templates/pull/46))
- Add `ifnot` negated conditional blocks ([PR #47](https://github.com/ponylang/templates/pull/47))
- Add `include` partials ([PR #49](https://github.com/ponylang/templates/pull/49))
- Add template inheritance ([PR #50](https://github.com/ponylang/templates/pull/50))
- Add default values for missing variables ([PR #52](https://github.com/ponylang/templates/pull/52))
- Add default values for missing variables ([PR #52](https://github.com/ponylang/templates/pull/52))
- Add trim syntax for whitespace control ([PR #53](https://github.com/ponylang/templates/pull/53))
- Add template comments ([PR #59](https://github.com/ponylang/templates/pull/59))
- Add raw / literal blocks ([PR #62](https://github.com/ponylang/templates/pull/62))
- Add HTML-aware template engine with contextual auto-escaping ([PR #68](https://github.com/ponylang/templates/pull/68))

### Changed

- Update ponylang/peg dependency ([PR #34](https://github.com/ponylang/templates/pull/34))
- Unify `if` and `ifnotempty` conditionals ([PR #48](https://github.com/ponylang/templates/pull/48))
- Replace function calls with filter pipes ([PR #55](https://github.com/ponylang/templates/pull/55))

## [0.2.4] - 2023-10-07

### Fixed

- Update peg dependency ([PR #30](https://github.com/ponylang/templates/pull/30))

## [0.2.3] - 2022-02-26

### Fixed

- Update to work with Pony 0.49.0  ([PR #14](https://github.com/ponylang/templates/pull/14))

## [0.2.2] - 2022-01-16

### Fixed

- Update to work with Pony 0.46.0 ([PR #12](https://github.com/ponylang/templates/pull/12))

## [0.2.1] - 2021-09-03

### Fixed

- Update to work with ponyc 0.44.0 ([PR #10](https://github.com/ponylang/templates/pull/10))

## [0.2.0] - 2021-08-04

### Changed

- Remove dependency on regex package ([PR #9](https://github.com/ponylang/templates/pull/9))

## [0.1.0] - 2021-08-04

### Added

- Initial release

