# BZFlag

<!-- markdownlint-disable MD013 MD033 -->
<p>
  <img align="left" hspace="20" src="docs/images/bzflag-icon.png" width="147" alt="BZFlag project icon: a neon tank beside a capture flag" />
  <a href="#requirements"><img alt="Platform: macOS 14+" src="https://img.shields.io/badge/apple-macOS%2014%2B-lightgrey?logo=apple&amp;logoColor=white" /></a>
  <a href="https://github.com/stephenlclarke/bzflag/actions/workflows/ci.yml?query=branch%3Amain"><img alt="CI" src="https://github.com/stephenlclarke/bzflag/actions/workflows/ci.yml/badge.svg?branch=main" /></a>
  <a href="https://github.com/stephenlclarke/bzflag/actions/workflows/codeql.yml?query=branch%3Amain"><img alt="CodeQL" src="https://github.com/stephenlclarke/bzflag/actions/workflows/codeql.yml/badge.svg?branch=main" /></a>
  <a href="https://github.com/stephenlclarke/bzflag/actions/workflows/docs.yml?query=branch%3Amain"><img alt="Documentation" src="https://github.com/stephenlclarke/bzflag/actions/workflows/docs.yml/badge.svg?branch=main" /></a>
  <a href="https://sonarcloud.io/summary/new_code?id=stephenlclarke_bzflag"><img alt="Quality Gate Status" src="https://sonarcloud.io/api/project_badges/measure?project=stephenlclarke_bzflag&amp;metric=alert_status" /></a>
  <a href="https://sonarcloud.io/summary/new_code?id=stephenlclarke_bzflag"><img alt="Coverage" src="https://sonarcloud.io/api/project_badges/measure?project=stephenlclarke_bzflag&amp;metric=coverage" /></a>
  <a href="https://sonarcloud.io/summary/new_code?id=stephenlclarke_bzflag"><img alt="Bugs" src="https://sonarcloud.io/api/project_badges/measure?project=stephenlclarke_bzflag&amp;metric=bugs" /></a>
  <a href="https://sonarcloud.io/summary/new_code?id=stephenlclarke_bzflag"><img alt="Code Smells" src="https://sonarcloud.io/api/project_badges/measure?project=stephenlclarke_bzflag&amp;metric=code_smells" /></a>
  <a href="https://sonarcloud.io/summary/new_code?id=stephenlclarke_bzflag"><img alt="Security Rating" src="https://sonarcloud.io/api/project_badges/measure?project=stephenlclarke_bzflag&amp;metric=security_rating" /></a>
  <a href="https://sonarcloud.io/summary/new_code?id=stephenlclarke_bzflag"><img alt="Maintainability Rating" src="https://sonarcloud.io/api/project_badges/measure?project=stephenlclarke_bzflag&amp;metric=sqale_rating" /></a>
  <a href="https://sonarcloud.io/summary/new_code?id=stephenlclarke_bzflag"><img alt="Duplicated Lines" src="https://sonarcloud.io/api/project_badges/measure?project=stephenlclarke_bzflag&amp;metric=duplicated_lines_density" /></a>
  <a href="https://sonarcloud.io/summary/new_code?id=stephenlclarke_bzflag"><img alt="Lines of Code" src="https://sonarcloud.io/api/project_badges/measure?project=stephenlclarke_bzflag&amp;metric=ncloc" /></a>
  <img alt="Repo Visitors" src="https://visitor-badge.laobi.icu/badge?page_id=stephenlclarke.bzflag" />
</p>
<br clear="left" />
<br>
<!-- markdownlint-enable MD033 -->

BZFlag is a native macOS SwiftUI remake of the classic 3D tank-battle game. It preserves the defining local game rules from the historical source: a tank arena with solid buildings, first-person view and radar, normal 3.5-second shots and reloads, Jumping at the original 19 m/s launch velocity, Quick Turn's 1.5× turn multiplier, Ricochet shots, flags picked up by driving over them, and win/loss scoring.

The app is a self-contained local arena mode with a native simulation and target tank; it does not implement the historical BZFlag server protocol. The original C/C++ client and server remain preserved under [`original/`](original) for reference, rather than being compiled or linked into this app.

## Requirements

- macOS 14 or later
- Swift 6.0 or later

## Build and run

```sh
swift build
swift test
./script/build_and_run.sh
```

The original BZFlag client drove the tank through the mouse movement box, fired with the left mouse button, dropped flags with middle mouse, and used `Tab` for jumping when the game or a Jumping flag allowed it. This native recreation maps deterministic desktop controls to the menu and visible buttons:

- `W` / `S`: drive forward / backward
- `A` / `D`: turn left / right
- `Space`: fire
- `Tab`: jump
- `E`: drop the current flag
- `R`: reset the local arena

## Install

```sh
brew tap stephenlclarke/tap
brew install --HEAD stephenlclarke/tap/bzflag
bzflag
```

## Documentation

The [DocC developer documentation][bzflag-docs] covers arena geometry, tank
motion, flag effects, projectile rules, and local-match scoring APIs.

[bzflag-docs]: https://stephenlclarke.github.io/projects/bzflag/

Build the same static documentation locally with `make docs`.

## Quality workflow

```sh
make coverage-check
make sonar
```

`make coverage` emits `coverage.lcov` and SonarQube generic `coverage.xml`; `make sonar` requires that report and a `SONAR_TOKEN` (or `SONAR_TOKEN_PERSONAL`). The SonarCloud project key is `stephenlclarke_bzflag`.

## Historical source

[`original/`](original) is the official `1.7_archive_1` snapshot from [BZFlag-Dev/bzflag](https://github.com/BZFlag-Dev/bzflag), at upstream commit `723a7f040a67e42df44b422d722830c04439baa0`. Its retained README identifies it as BZFlag 1.7e7. See [`original/PROVENANCE.md`](original/PROVENANCE.md) for the exact import ref and licensing boundary.

## License

The native Swift implementation, build tooling, and documentation are MIT licensed; see [LICENSE](LICENSE). The archived historical source in `original/` remains under its retained GNU GPL version 2 terms.

<!-- markdownlint-enable MD013 -->
