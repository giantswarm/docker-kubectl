# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project's packages adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.37.3] - 2026-11-29

### Changed

- Image: Update kubectl to v1.37.3.

### Fixed

- The Update Kubectl workflow prints the `github` context through an environment variable so the shell cannot evaluate its contents.

## [1.37.2] - 2026-10-28

### Changed

- Image: Update kubectl to v1.37.2.
- Image: Improve Dockerfile, fix `jq`.

## [1.37.1] - 2026-09-29

### Changed

- Updated kubectl to v1.37.1

## [1.37.0] - 2026-09-01

### Changed

- Updated kubectl to v1.37.0

## [1.36.4] - 2026-08-22

### Changed

- Updated kubectl to v1.36.4

## [1.36.3] - 2026-07-29

### Changed

- Updated kubectl to v1.36.3

## [1.36.2] - 2026-06-15

### Changed

- Updated kubectl to v1.36.2

## [1.36.1] - 2026-05-15

### Changed

- Updated kubectl to v1.36.1

### Changed

- Build and publish a multi-arch (linux/amd64 + linux/arm64) container image.

## [1.36.0] - 2026-04-29

### Changed

- Updated kubectl to v1.36.0

## [1.35.4] - 2026-04-22

### Changed

- Updated kubectl to v1.35.4

## [1.34.4] - 2026-02-24

### Changed

- Improved detection logic to check if the branch name already exists.
- Migrated from deprecated `set-output` calls.
- Updated `checkout` action to v4.
- Updated kubectl to v1.34.4

## [1.33.4] - 2025-08-15

### Changed

- Updated kubectl to v1.33.4

## [1.33.3] - 2025-07-22

### Changed

- Updated kubectl to v1.33.3

## [1.33.2] - 2025-06-22

### Changed

- Updated kubectl to v1.33.2

## [1.33.1] - 2025-05-22

### Changed

- Updated kubectl to v1.33.1

## [1.33.0] - 2025-04-29

### Changed

- Updated kubectl to v1.33.0

## [1.32.3] - 2025-03-15

### Changed

- Updated kubectl to v1.32.3

## [1.32.2] - 2025-02-15

### Changed

- Updated kubectl to v1.32.2

## [1.32.1] - 2025-01-22

### Changed

- Updated kubectl to v1.32.1

## [1.32.0] - 2024-12-15

### Changed

- Updated kubectl to v1.32.0

## [1.31.3] - 2024-11-22

### Changed

- Updated kubectl to v1.31.3

## [1.31.2] - 2024-10-24

### Changed

- Updated kubectl to v1.31.2

## [1.31.1] - 2024-09-22

### Changed

- Updated kubectl to v1.31.1

## [1.31.0] - 2024-08-15

### Changed

- Updated kubectl to v1.31.0

## [1.30.3] - 2024-07-22

### Changed

- Updated kubectl to v1.30.3

## [1.30.2] - 2024-06-15

### Changed

- Updated kubectl to v1.30.2

## [1.30.1] - 2024-05-15

### Changed

- Updated kubectl to v1.30.1

## [1.30.0] - 2024-04-22

### Changed

- Updated kubectl to v1.30.0

## [1.29.3] - 2024-03-22

### Changed

- Updated kubectl to v1.29.3

## [1.29.2] - 2024-02-15

### Changed

- Updated kubectl to v1.29.2

## [1.29.1] - 2024-01-22

### Changed

- Updated kubectl to v1.29.1

## [1.29.0] - 2023-12-15

### Changed

- Updated kubectl to v1.29.0

## [1.28.4] - 2023-12-08

### Changed

- Updated kubectl to v1.28.4

## [1.28.2] - 2023-09-15

### Changed

- Updated kubectl to v1.28.2

## [1.28.1] - 2023-08-29

### Changed

- Updated kubectl to v1.28.1

## [1.28.0] - 2023-08-22

### Changed

- Updated kubectl to v1.28.0

## [1.27.4] - 2023-07-22

### Changed

- Updated kubectl to v1.27.4

## [1.27.3] - 2023-06-15

### Changed

- Updated kubectl to v1.27.3

## [1.27.2] - 2023-05-22

### Changed

- Updated kubectl to v1.27.2

## [1.27.1] - 2023-04-15

### Changed

- Updated kubectl to v1.27.1

## [1.26.3] - 2023-03-22

### Changed

- Updated kubectl to v1.26.3

## [1.26.2] - 2023-03-01

### Changed

- Updated kubectl to v1.26.2

## [1.26.1] - 2023-01-22

### Changed

- Updated kubectl to v1.26.1

## [1.26.0] - 2022-12-15

### Changed

- Updated kubectl to v1.26.0

## [1.25.4] - 2022-11-15

### Changed

- Updated kubectl to v1.25.4

## [1.25.3] - 2022-10-15

### Changed

- Updated kubectl to v1.25.3

## [1.25.2] - 2022-09-22

### Changed

- Updated kubectl to v1.25.2

## [1.25.0] - 2022-08-29

### Changed

- Updated kubectl to v1.25.0

## [1.24.4] - 2022-08-22

### Changed

- Updated kubectl to v1.24.4

## [1.24.3] - 2022-07-15

### Changed

- Updated kubectl to v1.24.3

### Changed

- Push to aliyun on every tag.

## [1.24.2] - 2022-06-22

### Changed

- Updated kubectl to v1.24.2

## [1.24.1] - 2022-06-16

This is a re-release of tag 1.24.1 from 2022-05-29 to include jq

### Changed

- Updated kubectl to v1.24.1
- Install jq
- Update base container image to quay.io/giantswarm/alpine:3.16

## [1.24.0] - 2022-05-08

### Changed

- Updated kubectl to v1.24.0

## [1.23.6] - 2022-04-22

### Changed

- Updated kubectl to v1.23.6

## [1.23.5] - 2022-03-22

### Changed

- Updated kubectl to v1.23.5

### Fixed

- Include updated message in changelog on new version

## [1.23.4] - 2022-02-22

### Fixed

- Only attempt to create release if new version available

## [1.23.3] - 2022-01-29

## [1.23.2] - 2022-01-24

### Changed

- Updated GitHub workflows to have new release PR generated automatically when new version available.

## [1.23.1] - 2022-01-16

### Changed

- Update `kubectl` to version `1.20.5`. ([#28](https://github.com/giantswarm/docker-kubectl/pull/28))

## [1.18.8] - 2020-08-18

### Changed

- Update `kubectl` to version `1.18.8`. ([#26](https://github.com/giantswarm/docker-kubectl/pull/26))
- Update base image to Alpine `3.12`. ([#26](https://github.com/giantswarm/docker-kubectl/pull/26))

### Added

- `giantswarm` user as default user. ([#26](https://github.com/giantswarm/docker-kubectl/pull/26))

## [1.18.2] - 2020-06-30

## Added

- Add `kubectl` version `1.18.2` .

[Unreleased]: https://github.com/giantswarm/docker-kubectl/compare/v1.37.3...HEAD
[1.37.3]: https://github.com/giantswarm/docker-kubectl/compare/v1.37.2...v1.37.3
[1.37.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.37.1...v1.37.2
[1.37.1]: https://github.com/giantswarm/docker-kubectl/compare/v1.37.0...v1.37.1
[1.37.0]: https://github.com/giantswarm/docker-kubectl/compare/v1.36.4...v1.37.0
[1.36.4]: https://github.com/giantswarm/docker-kubectl/compare/v1.36.3...v1.36.4
[1.36.3]: https://github.com/giantswarm/docker-kubectl/compare/v1.36.2...v1.36.3
[1.36.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.36.1...v1.36.2
[1.36.1]: https://github.com/giantswarm/docker-kubectl/compare/v1.36.0...v1.36.1
[1.36.0]: https://github.com/giantswarm/docker-kubectl/compare/v1.35.4...v1.36.0
[1.35.4]: https://github.com/giantswarm/docker-kubectl/compare/v1.34.4...v1.35.4
[1.34.4]: https://github.com/giantswarm/docker-kubectl/compare/v1.33.4...v1.34.4
[1.33.4]: https://github.com/giantswarm/docker-kubectl/compare/v1.33.3...v1.33.4
[1.33.3]: https://github.com/giantswarm/docker-kubectl/compare/v1.33.2...v1.33.3
[1.33.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.33.1...v1.33.2
[1.33.1]: https://github.com/giantswarm/docker-kubectl/compare/v1.33.0...v1.33.1
[1.33.0]: https://github.com/giantswarm/docker-kubectl/compare/v1.32.3...v1.33.0
[1.32.3]: https://github.com/giantswarm/docker-kubectl/compare/v1.32.2...v1.32.3
[1.32.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.32.1...v1.32.2
[1.32.1]: https://github.com/giantswarm/docker-kubectl/compare/v1.32.0...v1.32.1
[1.32.0]: https://github.com/giantswarm/docker-kubectl/compare/v1.31.3...v1.32.0
[1.31.3]: https://github.com/giantswarm/docker-kubectl/compare/v1.31.2...v1.31.3
[1.31.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.31.1...v1.31.2
[1.31.1]: https://github.com/giantswarm/docker-kubectl/compare/v1.31.0...v1.31.1
[1.31.0]: https://github.com/giantswarm/docker-kubectl/compare/v1.30.3...v1.31.0
[1.30.3]: https://github.com/giantswarm/docker-kubectl/compare/v1.30.2...v1.30.3
[1.30.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.30.1...v1.30.2
[1.30.1]: https://github.com/giantswarm/docker-kubectl/compare/v1.30.0...v1.30.1
[1.30.0]: https://github.com/giantswarm/docker-kubectl/compare/v1.29.3...v1.30.0
[1.29.3]: https://github.com/giantswarm/docker-kubectl/compare/v1.29.2...v1.29.3
[1.29.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.29.1...v1.29.2
[1.29.1]: https://github.com/giantswarm/docker-kubectl/compare/v1.29.0...v1.29.1
[1.29.0]: https://github.com/giantswarm/docker-kubectl/compare/v1.28.4...v1.29.0
[1.28.4]: https://github.com/giantswarm/docker-kubectl/compare/v1.28.2...v1.28.4
[1.28.2]: https://github.com/giantswarm/giantswarm/compare/v1.28.1...v1.28.2
[1.28.1]: https://github.com/giantswarm/giantswarm/compare/v1.28.0...v1.28.1
[1.28.0]: https://github.com/giantswarm/giantswarm/compare/v1.27.4...v1.28.0
[1.27.4]: https://github.com/giantswarm/giantswarm/compare/v1.27.3...v1.27.4
[1.27.3]: https://github.com/giantswarm/giantswarm/compare/v1.27.2...v1.27.3
[1.27.2]: https://github.com/giantswarm/giantswarm/compare/v1.27.1...v1.27.2
[1.27.1]: https://github.com/giantswarm/giantswarm/compare/v1.26.3...v1.27.1
[1.26.3]: https://github.com/giantswarm/giantswarm/compare/v1.26.2...v1.26.3
[1.26.2]: https://github.com/giantswarm/giantswarm/compare/v1.26.1...v1.26.2
[1.26.1]: https://github.com/giantswarm/giantswarm/compare/v1.26.0...v1.26.1
[1.26.0]: https://github.com/giantswarm/giantswarm/compare/v1.25.4...v1.26.0
[1.25.4]: https://github.com/giantswarm/giantswarm/compare/v1.25.3...v1.25.4
[1.25.3]: https://github.com/giantswarm/giantswarm/compare/v1.25.2...v1.25.3
[1.25.2]: https://github.com/giantswarm/giantswarm/compare/v1.25.0...v1.25.2
[1.25.0]: https://github.com/giantswarm/giantswarm/compare/v1.24.4...v1.25.0
[1.24.4]: https://github.com/giantswarm/giantswarm/compare/v1.24.3...v1.24.4
[1.24.3]: https://github.com/giantswarm/giantswarm/compare/v1.24.2...v1.24.3
[1.24.2]: https://github.com/giantswarm/giantswarm/compare/v1.24.1...v1.24.2
[1.24.1]: https://github.com/giantswarm/giantswarm/compare/v1.24.0...v1.24.1
[1.24.0]: https://github.com/giantswarm/giantswarm/compare/v1.23.6...v1.24.0
[1.23.6]: https://github.com/giantswarm/giantswarm/compare/v1.23.5...v1.23.6
[1.23.5]: https://github.com/giantswarm/giantswarm/compare/v1.23.4...v1.23.5
[1.23.4]: https://github.com/giantswarm/giantswarm/compare/v1.23.3...v1.23.4
[1.23.3]: https://github.com/giantswarm/docker-kubectl/compare/v1.23.2...v1.23.3
[1.23.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.23.1...v1.23.2
[1.23.1]: https://github.com/giantswarm/docker-kubectl/compare/v1.18.8...v1.23.1
[1.18.8]: https://github.com/giantswarm/docker-kubectl/compare/v1.18.2...v1.18.8
[1.18.2]: https://github.com/giantswarm/docker-kubectl/compare/v1.16.4...v1.18.2
