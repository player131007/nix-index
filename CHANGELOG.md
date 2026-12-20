## 0.1.13
### Fixed

* Fix build for NixOS 26.11 and current unstable. ([#338](https://github.com/NixOS/nix-index/pull/338))
* Fixed some security vulnerabilities by upgrading dependencies. ([`b9cda56`](https://github.com/NixOS/nix-index/commit/b9cda5683125d7cc57abd3008755f6b7099e86dc))

## 0.1.12
### Added
### Fixed

* Drop `coqPackages` from extra scopes. ([#333](https://github.com/NixOS/nix-index/pull/333))

### Changed

## 0.1.11
### Added

* Support for zstd-compressed `.ls` listings from Hydra. ([#320](https://github.com/NixOS/nix-index/pull/320))

### Fixed

### Changed

* Chore updates of the Flake lock, Cargo dependencies, and CI hardening (pinned actions, minimized permissions).

## 0.1.10
### Added

* Make extra scopes overridable from CLI. ([#301](https://github.com/NixOS/nix-index/pull/301))

### Fixed

* Fixed `command-not-found.nu` to not use `--top-level`. ([#276](https://github.com/NixOS/nix-index/pull/276))
* Respect system certificates. ([#289](https://github.com/NixOS/nix-index/pull/289))
* Drop `xorg` from extra scopes. ([#296](https://github.com/NixOS/nix-index/pull/296))
* Drop `nodePackages` from extra scopes. ([#300](https://github.com/NixOS/nix-index/pull/300))

## 0.1.9
### Added

* `texlive.pkgs` is added to the `EXTRA_SCOPES`, i.e. Texlive packages can be searched now. ([#254](https://github.com/NixOS/nix-index/pull/254))
* Support for command-not-found for Nushell has been added. ([#271](https://github.com/NixOS/nix-index/pull/271))

### Fixed

* Packages with no files in the index are now excluded, this significantly reduces the index size (~4MB → 1MB) ([#266](https://github.com/NixOS/nix-index/pull/266))
* debuginfo processing now skips symlinks which were contained inside of `$debug/lib/debug`. ([#278](https://github.com/NixOS/nix-index/pull/278))

### Changed

* `--top-level` is now the default. To use the old default, add `--all`. ([#243](https://github.com/NixOS/nix-index/pull/243))
* Chore updates of the Flake lock, dependencies, clippy and a move to `thiserror` rather than `error_chain`. ([#279](https://github.com/NixOS/nix-index/pull/279))

## 0.1.8
### Added

* use HTTPS for cache.nixos.org ([#246](https://github.com/NixOS/nix-index/pull/246))
* client now use reqwest to obtain HTTPS, content decoding, timeouts and more for free ([#247](https://github.com/NixOS/nix-index/pull/247))

### Fixed

* nix-community buildbot CI builds all attributes out of the box ([#240](https://github.com/NixOS/nix-index/pull/240))

### Changed

### Removed

## 0.1.7
### Added
* improve help message for `nix-locate --type` (issue [#204](https://github.com/NixOS/nix-index/issues/204))
* improve error message when `nix-env` is killed by a signal
### Fixed
* disable nixpkgs overlays (issue [#161](https://github.com/NixOS/nix-index/issues/161))
* fix Nix command suggestions for command-not-found.sh (issue [#185](https://github.com/NixOS/nix-index/issues/185))
### Changed
* update dependencies
### Removed

## 0.1.6
### Added
* support setting `NIX_INDEX_DATABASE` environment variable to set database location ([#213](https://github.com/NixOS/nix-index/pull/213)), thanks [@mmarx](https://github.com/mmarx)
* this version and future versions will be published to https://crates.io, simplifying library usage in other projects
### Fixed
### Changed
### Removed

## 0.1.5
### Added
### Fixed
* fix crash when using wildcard pattern with nix-locate (issue [#205](https://github.com/NixOS/nix-index/issues/205))
### Changed
### Removed

## 0.1.4 - 2023-01-13
### Added
### Fixed
* fix [RUSTSEC-2021-0131](https://rustsec.org/advisories/RUSTSEC-2021-0131.html) (integer overflow in brotli) by migrating away from `brotli2` crate
* fix [RUSTSEC-2022-0006](https://rustsec.org/advisories/RUSTSEC-2022-0006.html) (data race in `thread_local`) by updating `thread_local`
* fix panic when using `--type` CLI (issue [#202](https://github.com/NixOS/nix-index/issues/202))
### Changed
* update all dependencies in Cargo.lock

### 0.1.3 - 2023-01-10
### Added
* flake.nix added to repository, allows directly running nix-index from git ([#162](https://github.com/NixOS/nix-index/pull/162)), thanks [@matthewbauer](https://github.com/matthewbauer)
* support for proxies ([#132](https://github.com/NixOS/nix-index/pull/132)), thanks [@whizsid](https://github.com/whizsid)
* command-not-found.sh suggests new `nix profile` command if manifest.json exists ([#135](https://github.com/NixOS/nix-index/pull/135)), thanks [@matthewbauer](https://github.com/matthewbauer)
* support building project via Nix on Darwin ([#175](https://github.com/NixOS/nix-index/pull/175)), thanks [@BrianHicks](https://github.com/BrianHicks)
* indexer supports prefix filtering ([#177](https://github.com/NixOS/nix-index/pull/177)), thanks [@virchau13](https://github.com/virchau13)
* command-line option to specify system for which to build the index ([#183](https://github.com/NixOS/nix-index/pull/183)), thanks [@usertam](https://github.com/usertam)
* nix-channel-index: new command to build a programs.sqlite as currently distributed with nix channels ([#192](https://github.com/NixOS/nix-index/pull/192)), thanks [@K900](https://github.com/K900)
### Fixed
* command-not-found.sh never accesses undefined variables anymore (allows set -u) ([#123](https://github.com/NixOS/nix-index/pull/123)), thanks [@matthewbauer](https://github.com/matthewbauer)
* support xlibs renamed to xorg in recent nixpkgs ([#179](https://github.com/NixOS/nix-index/pull/179)), thanks [@cole-h](https://github.com/cole-h)
### Changed
* rust dependencies updated to latest versions, thanks [@edude03](https://github.com/edude03), [@berbiche](https://github.com/berbiche), [@Sciencentistguy](https://github.com/Sciencentistguy), [@Mic92](https://github.com/Mic92)
* nix-env is now invoked in parallel to query paths (improves performance)
* performance improvement: multithread compression ([#152](https://github.com/NixOS/nix-index/pull/152)), thanks [@enolan](https://github.com/enolan)
* performance improvement: reduce compression level from 22 to 19 ([#152](https://github.com/NixOS/nix-index/pull/152)), thanks [@enolan](https://github.com/enolan)
* performance improvement: get store paths from nix-env in parallel ([#152](https://github.com/NixOS/nix-index/pull/152)), thanks [@enolan](https://github.com/enolan)

## 0.1.2 - 2018-09-18
### Added
### Fixed
* don't stop when a single request fails (thanks [@jameysharp](https://github.com/jameysharp))
### Changed
### Removed

## 0.1.1 - 2018-01-26
### Added
* `--show-trace` command line option
### Fixed
### Changed
### Removed

## 0.1.0 - 2017-07-22
### Added
* Initial release
