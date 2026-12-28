<!-- markdownlint-disable -->
# Changelog

## [2.1.0](https://github.com/davidizzy/issue-milestoner/compare/v2.0.0...v2.1.0) (2026-12-28)


### Features

* deprecate issue-milestoner ([13cd06e](https://github.com/davidizzy/issue-milestoner/commit/13cd06e263cc6a4fbe42337d4dc80b6b6c6d4b6f))


### Miscellaneous

* **actions:** bump actions/checkout from 6.0.3 to 7.0.0 ([#38](https://github.com/davidizzy/issue-milestoner/issues/38)) ([4ae64b2](https://github.com/davidizzy/issue-milestoner/commit/4ae64b29e48cd74619b7523824365906394261f4))
* **actions:** bump actions/checkout from 7.0.0 to 7.0.1 ([#40](https://github.com/davidizzy/issue-milestoner/issues/40)) ([850d5da](https://github.com/davidizzy/issue-milestoner/commit/850d5da6a363f9a8dfbca0afc44d09ed0818edac))
* **actions:** bump googleapis/release-please-action from 5.0.0 to 5.0.4 ([#43](https://github.com/davidizzy/issue-milestoner/issues/43)) ([a163959](https://github.com/davidizzy/issue-milestoner/commit/a163959fa9386f883b39c3aa1f1b40e8313d22eb))

## [2.0.0](https://github.com/davidizzy/issue-milestoner/compare/v1.1.3...v2.0.0) (2026-06-15)


### ⚠ BREAKING CHANGES

* `issue-label` now matches the exact label (case-insensitive), not a substring. Previously `issue-label: ui` matched a label like `build` and `bug` matched `debugging`, assigning milestones unexpectedly. Set `issue-label` to the exact label name; for partial matching across several labels, use one action step per label.

### Bug Fixes

* correct issue-label matching to exact label, not substrings ([#37](https://github.com/davidizzy/issue-milestoner/issues/37)) ([ec04a05](https://github.com/davidizzy/issue-milestoner/commit/ec04a0506e68b1f596a67daa38bd7dd7b45c5494))


### Miscellaneous

* **actions:** bump actions/checkout from 6.0.2 to 6.0.3 ([#36](https://github.com/davidizzy/issue-milestoner/issues/36)) ([72b8c54](https://github.com/davidizzy/issue-milestoner/commit/72b8c54bc55567d7f7b288c5b8cda5d726acff84))
* **actions:** bump googleapis/release-please-action ([d57cbec](https://github.com/davidizzy/issue-milestoner/commit/d57cbec3bdc3a4f100fd42134643273150baddcd))
* **actions:** bump googleapis/release-please-action ([ef82f80](https://github.com/davidizzy/issue-milestoner/commit/ef82f8080ebefaa268122c498ff88ba4962ae054))

## [1.1.3](https://github.com/davidizzy/issue-milestoner/compare/v1.1.2...v1.1.3) (2026-01-26)


### Documentation

* Add project logo to README ([45dc5b3](https://github.com/davidizzy/issue-milestoner/commit/45dc5b314716f8bf2d46a3fd615548763800d304))


### Miscellaneous

* **actions:** bump actions/checkout from 5.0.0 to 6.0.0 ([#29](https://github.com/davidizzy/issue-milestoner/issues/29)) ([296869a](https://github.com/davidizzy/issue-milestoner/commit/296869a75dd0c74e8d43d2372250a8c87e67c69c))
* **actions:** bump actions/checkout from 6.0.0 to 6.0.1 ([80c47dd](https://github.com/davidizzy/issue-milestoner/commit/80c47ddba91a5029b3bdd7ee033262b69a7a2af3))
* **actions:** bump actions/checkout from 6.0.1 to 6.0.2 ([e3ee2f5](https://github.com/davidizzy/issue-milestoner/commit/e3ee2f5f55d822442eb562d4114a89ac20aa5d64))

## [1.1.2](https://github.com/davidizzy/issue-milestoner/compare/v1.1.1...v1.1.2) (2025-11-21)


### Documentation

* update README version examples ([d20e6c8](https://github.com/davidizzy/issue-milestoner/commit/d20e6c8b8743e0b71347ebcc320dce4863352291))


### Miscellaneous

* reconfigure markdownlint & remove invalid action meta ([6f3e47c](https://github.com/davidizzy/issue-milestoner/commit/6f3e47cd7c8f19345c002acdc02e30a9e7a0576b))
* resolve redundant files ([18ea538](https://github.com/davidizzy/issue-milestoner/commit/18ea53841e6f0481560c56b24159f3fc4b9d232b))


### CI/CD

* disabled automatic integration tests for all PR changes ([#28](https://github.com/davidizzy/issue-milestoner/issues/28)) ([ea83514](https://github.com/davidizzy/issue-milestoner/commit/ea83514a5745c4e5c232ec5f4704de454a83aaa3))

## [1.1.1](https://github.com/davidizzy/issue-milestoner/compare/v1.1.0...v1.1.1) (2025-11-13)


### Bug Fixes

* correctly handle type input ([#24](https://github.com/davidizzy/issue-milestoner/issues/24)) ([4d5888f](https://github.com/davidizzy/issue-milestoner/commit/4d5888f89f5d8890f7959865ad4d15af309b72b2))

## [1.1.0](https://github.com/davidizzy/issue-milestoner/compare/v1.0.0...v1.1.0) (2025-11-12)


### Features

* dispatch input for testing workflow ([#21](https://github.com/davidizzy/issue-milestoner/issues/21)) ([a3463b6](https://github.com/davidizzy/issue-milestoner/commit/a3463b655b4f923ff57ae149bccb3f17bd4922f1))
* enable filters for both issue labels and types ([#11](https://github.com/davidizzy/issue-milestoner/issues/11)) ([c5fca60](https://github.com/davidizzy/issue-milestoner/commit/c5fca60467e92dbb234676ebc011bb17d4078cd7))


### Bug Fixes

* **ci:** add missing checkout to auto-milestone-wishlist ([f70f768](https://github.com/davidizzy/issue-milestoner/commit/f70f7683279a70284787890cd3c3e78ee35f916b))
* ensure retry errors don't invalidate issue data ([cafe7a2](https://github.com/davidizzy/issue-milestoner/commit/cafe7a28ef52b4ba681e74e40796bb52182d7d8e))
* update milestone assignment verification and output handling in workflows ([#18](https://github.com/davidizzy/issue-milestoner/issues/18)) ([3d4ff24](https://github.com/davidizzy/issue-milestoner/commit/3d4ff248515ed1048803c3a54a3c539d2e545488))

## [1.0.0](https://github.com/davidizzy/issue-milestoner/compare/v0.0.1...v1.0.0) (2025-11-11)


### ⚠ BREAKING CHANGES

* trigger initial release pr

### Miscellaneous

* initial commit to generate project ([844f467](https://github.com/davidizzy/issue-milestoner/commit/844f467b430b69f00ce7d80ed7036b63aa794d98))
* trigger initial release pr ([a9e62a8](https://github.com/davidizzy/issue-milestoner/commit/a9e62a83cdb26946469548d32be8d92551950db7))


### CI/CD

* enable pipeline ([#2](https://github.com/davidizzy/issue-milestoner/issues/2)) ([4867fd2](https://github.com/davidizzy/issue-milestoner/commit/4867fd230f598664f6ca44b1882cb5067fb9c887))
