# Changelog

## [1.5.3](https://github.com/pagopa/emd-notifier-sender/compare/v1.5.2...v1.5.3) (2026-12-22)


### Bug Fixes

* **deps:** bump the non-major-updates group across 1 directory with 8 updates ([#128](https://github.com/pagopa/emd-notifier-sender/issues/128)) ([b50fb5f](https://github.com/pagopa/emd-notifier-sender/commit/b50fb5fd33d94dd7c010fcb0d046e448d9ccc85b))

## [1.5.2](https://github.com/pagopa/emd-notifier-sender/compare/v1.5.1...v1.5.2) (2026-11-24)


### Bug Fixes

* [MMC-1430] message in error retry loop ([#126](https://github.com/pagopa/emd-notifier-sender/issues/126)) ([7ff2c32](https://github.com/pagopa/emd-notifier-sender/commit/7ff2c32d61790c6b8ad69bc49f602138e756e7d0))

## [1.5.1](https://github.com/pagopa/emd-notifier-sender/compare/v1.5.0...v1.5.1) (2026-11-09)


### Bug Fixes

* [MMC-1316] Tpp refactor ([#120](https://github.com/pagopa/emd-notifier-sender/issues/120)) ([026cf1e](https://github.com/pagopa/emd-notifier-sender/commit/026cf1e2d2cdc342cfcb42f7d4b7c086096f7f43))

# [1.5.0](https://github.com/pagopa/emd-notifier-sender/compare/v1.4.0...v1.5.0) (2026-11-05)


### Features

* [MMC-1361] message send retry endpoint ([#124](https://github.com/pagopa/emd-notifier-sender/issues/124)) ([9253e60](https://github.com/pagopa/emd-notifier-sender/commit/9253e60179a55f8ab1c50fdcf9aff59655afac0d))

# [1.4.0](https://github.com/pagopa/emd-notifier-sender/compare/v1.3.4...v1.4.0) (2026-11-03)


### Features

* [MMC-776] kafka scaling improvements ([#104](https://github.com/pagopa/emd-notifier-sender/issues/104)) ([cd1be3d](https://github.com/pagopa/emd-notifier-sender/commit/cd1be3d3c25a4fdf76afd9a4f40811df67c331ea))

## [1.3.4](https://github.com/pagopa/emd-notifier-sender/compare/v1.3.3...v1.3.4) (2026-09-30)


### Bug Fixes

* MMC-1121 Add github action for ci-cd ([#115](https://github.com/pagopa/emd-notifier-sender/issues/115)) ([caac02a](https://github.com/pagopa/emd-notifier-sender/commit/caac02a7fbe6ae66aae34aa0543ac5aedfb03213))

## [1.3.3](https://github.com/pagopa/emd-notifier-sender/compare/v1.3.2...v1.3.3) (2026-07-06)


### Bug Fixes

* **deps-dev:** bump org.mock-server:mockserver-client-java from 5.15.0 to 7.1.0 ([#98](https://github.com/pagopa/emd-notifier-sender/issues/98)) ([2351810](https://github.com/pagopa/emd-notifier-sender/commit/23518106a6996c5981b2c16382898a388eb354cf))
* **deps:** bump org.springframework.cloud:spring-cloud-dependencies from 2023.0.2 to 2025.1.2 ([#97](https://github.com/pagopa/emd-notifier-sender/issues/97)) ([5ca9edf](https://github.com/pagopa/emd-notifier-sender/commit/5ca9edf1d4b18b368632a745902b4e3162d1f7b6))
* **deps:** bump the non-major-updates group with 9 updates ([#96](https://github.com/pagopa/emd-notifier-sender/issues/96)) ([bc5276d](https://github.com/pagopa/emd-notifier-sender/commit/bc5276d2e4010e2aa600d28a3cd568625e724476))

## [1.3.2](https://github.com/pagopa/emd-notifier-sender/compare/v1.3.1...v1.3.2) (2026-06-19)


### Bug Fixes

* [MMC-737] add log on send message error attempt ([#90](https://github.com/pagopa/emd-notifier-sender/issues/90)) ([34b9ace](https://github.com/pagopa/emd-notifier-sender/commit/34b9ace79e33bcf7b4384395a487c426292f4069))

## [1.3.1](https://github.com/pagopa/emd-notifier-sender/compare/v1.3.0...v1.3.1) (2026-05-05)


### Bug Fixes

* [MMC-525] configure Netty WebClient connection pool ([8085b90](https://github.com/pagopa/emd-notifier-sender/commit/8085b90b089b83bc7f6bb9dae81e27f72c76a809))


### Documentation

* add third-party message receiver OpenAPI spec ([0f08f49](https://github.com/pagopa/emd-notifier-sender/commit/0f08f49710e0f285ed4b0a8522da13a363233d4a))

## [1.3.0](https://github.com/pagopa/emd-notifier-sender/compare/v1.2.0...v1.3.0) (2026-03-04)


### Features

* [MMC-358] Update getTppsEnabled ([#81](https://github.com/pagopa/emd-notifier-sender/issues/81)) ([2247032](https://github.com/pagopa/emd-notifier-sender/commit/2247032341b54df481c38ae3bd6a6b2c5b41bda6))

## [1.2.0](https://github.com/pagopa/emd-notifier-sender/compare/v1.1.0...v1.2.0) (2025-11-27)


### Features

* [MMC-276] make message editable for each TPP ([#78](https://github.com/pagopa/emd-notifier-sender/issues/78)) ([27756ac](https://github.com/pagopa/emd-notifier-sender/commit/27756acea114faaf9ebb754c8f8a2bb47163602b))

## [1.1.0](https://github.com/pagopa/emd-notifier-sender/compare/v1.0.6...v1.1.0) (2025-11-20)


### Features

* [MMC-273] Add and rename fields of message to send to tpp ([#72](https://github.com/pagopa/emd-notifier-sender/issues/72)) ([dee1427](https://github.com/pagopa/emd-notifier-sender/commit/dee14273a14745356b29a72ef75e208f579ec0a2))
* [MMC-274] add new field triggerDateTimeUTC to send to PSP ([#74](https://github.com/pagopa/emd-notifier-sender/issues/74)) ([06c77d8](https://github.com/pagopa/emd-notifier-sender/commit/06c77d89d5d01c79f01c616f06cef18f84a9214a))


### Documentation

* fixing javadoc link of method extractBaseFields ([#76](https://github.com/pagopa/emd-notifier-sender/issues/76)) ([eab6b1f](https://github.com/pagopa/emd-notifier-sender/commit/eab6b1f329a29acadbe029a06bb127a437d7be23))

## [1.0.6](https://github.com/pagopa/emd-notifier-sender/compare/v1.0.5...v1.0.6) (2025-11-12)


### Bug Fixes

* [MMC-270] added pr template ([#68](https://github.com/pagopa/emd-notifier-sender/issues/68)) ([2c56c3c](https://github.com/pagopa/emd-notifier-sender/commit/2c56c3cbd8cd6f77735ba1d24b5dc95f05572548))
