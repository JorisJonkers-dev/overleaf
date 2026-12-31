# Changelog

## [1.2.5](https://github.com/JorisJonkers-dev/overleaf/compare/v1.2.4...v1.2.5) (2026-12-31)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#45](https://github.com/JorisJonkers-dev/overleaf/issues/45)) ([cbcbc4d](https://github.com/JorisJonkers-dev/overleaf/commit/cbcbc4d05b7ab70c70a342ca67c922285c4c993f))
* **deps:** update redis:7.4-alpine docker digest to 7f7d30b ([#47](https://github.com/JorisJonkers-dev/overleaf/issues/47)) ([54fd7a4](https://github.com/JorisJonkers-dev/overleaf/commit/54fd7a4bf975dfad38a5e24483f867d7507a3b29))
* **deps:** update sharelatex/sharelatex docker tag to v6.3.3 ([#49](https://github.com/JorisJonkers-dev/overleaf/issues/49)) ([7b39838](https://github.com/JorisJonkers-dev/overleaf/commit/7b398382514168c8e81dc51d249eb7a7ed57977d))
* **deps:** update sharelatex/sharelatex docker tag to v6.3.4 ([#50](https://github.com/JorisJonkers-dev/overleaf/issues/50)) ([8006a10](https://github.com/JorisJonkers-dev/overleaf/commit/8006a10df25d8b64f40576082e80e4717acd10d6))
* **deps:** update sharelatex/sharelatex docker tag to v6.4.1 ([#61](https://github.com/JorisJonkers-dev/overleaf/issues/61)) ([89cbde9](https://github.com/JorisJonkers-dev/overleaf/commit/89cbde9d393b31a1457d98abb477063357be0e4f))

## [1.2.4](https://github.com/JorisJonkers-dev/overleaf/compare/v1.2.3...v1.2.4) (2026-11-12)


### Bug Fixes

* **hygiene:** never cancel a run of the required hygiene checks ([#42](https://github.com/JorisJonkers-dev/overleaf/issues/42)) ([4b7f89d](https://github.com/JorisJonkers-dev/overleaf/commit/4b7f89de96eb05b9c2d6a438748215b2432f8f0b))

## [1.2.3](https://github.com/JorisJonkers-dev/overleaf/compare/v1.2.2...v1.2.3) (2026-11-02)


### Bug Fixes

* **deploy:** reserve what redis uses ([#32](https://github.com/JorisJonkers-dev/overleaf/issues/32)) ([6441be1](https://github.com/JorisJonkers-dev/overleaf/commit/6441be1d2b9f3b2fa375cc4ac0de79bcb2033a90))

## [1.2.2](https://github.com/JorisJonkers-dev/overleaf/compare/v1.2.1...v1.2.2) (2026-11-02)


### Bug Fixes

* **deps:** update sharelatex/sharelatex docker tag to v6.3.2 ([#29](https://github.com/JorisJonkers-dev/overleaf/issues/29)) ([78fb395](https://github.com/JorisJonkers-dev/overleaf/commit/78fb395e70bd370f165560ed4b4544479115accb))

## [1.2.1](https://github.com/JorisJonkers-dev/overleaf/compare/v1.2.0...v1.2.1) (2026-11-01)


### Bug Fixes

* keep biber's unpacked self and TeX's caches off /tmp, so a biblatex compile does not evict the pod ([#27](https://github.com/JorisJonkers-dev/overleaf/issues/27)) ([4b6370b](https://github.com/JorisJonkers-dev/overleaf/commit/4b6370b349dd3e27b764644af9f9ef35f5e57fec))

## [1.2.0](https://github.com/JorisJonkers-dev/overleaf/compare/v1.1.2...v1.2.0) (2026-11-01)


### Features

* install TeX Live's full scheme ([#24](https://github.com/JorisJonkers-dev/overleaf/issues/24)) ([25f7a34](https://github.com/JorisJonkers-dev/overleaf/commit/25f7a348f3159d5c108169ec5978b2ba915a921a))

## [1.1.2](https://github.com/JorisJonkers-dev/overleaf/compare/v1.1.1...v1.1.2) (2026-10-29)


### Bug Fixes

* **deps:** update sharelatex/sharelatex docker tag to v6.3.1 ([#17](https://github.com/JorisJonkers-dev/overleaf/issues/17)) ([c24ded4](https://github.com/JorisJonkers-dev/overleaf/commit/c24ded4c83bd64150de353619d3992df2a980b67))

## [1.1.1](https://github.com/JorisJonkers-dev/overleaf/compare/v1.1.0...v1.1.1) (2026-10-21)


### Miscellaneous Chores

* Renovate alone updates dependencies, so Dependabot's fallback goes ([#14](https://github.com/JorisJonkers-dev/overleaf/issues/14)) ([64deec4](https://github.com/JorisJonkers-dev/overleaf/commit/64deec4f2d4f1c5d4ac33216066a06491d1b947e))

## [1.1.0](https://github.com/JorisJonkers-dev/overleaf/compare/v1.0.1...v1.1.0) (2026-10-21)


### Features

* the images lock records each image's upstream version, and an upstream bump releases ([#9](https://github.com/JorisJonkers-dev/overleaf/issues/9)) ([10f5a13](https://github.com/JorisJonkers-dev/overleaf/commit/10f5a137d1148de8f4bdb70b0aae97d216cb19ac))

## [1.0.1](https://github.com/JorisJonkers-dev/overleaf/compare/v1.0.0...v1.0.1) (2026-10-16)


### Bug Fixes

* validate the fragment without reading another repository's package ([#4](https://github.com/JorisJonkers-dev/overleaf/issues/4)) ([cc7aff5](https://github.com/JorisJonkers-dev/overleaf/commit/cc7aff52463d747a19520e2ae00fa54d1d406bf9))

## 1.0.0 (2026-10-16)


### Features

* run Overleaf Community Edition as www-data and publish it as the Project overleaf ([2b08a8e](https://github.com/JorisJonkers-dev/overleaf/commit/2b08a8e57d26976d29ff1289843d643078b51d8e))
