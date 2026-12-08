# Changelog

## [5.2.1](https://github.com/LuanRT/googlevideo/compare/googlevideo-v5.2.0...googlevideo-v5.2.1) (2026-12-08)


### Bug Fixes

* **ClientAbrState:** Correct name for field 23 ([5d110c2](https://github.com/LuanRT/googlevideo/commit/5d110c2690356e9a0102091133a15430d9a4f33a))

## [5.2.0](https://github.com/LuanRT/googlevideo/compare/googlevideo-v5.1.0...googlevideo-v5.2.0) (2026-12-07)


### Features

* **BufferedRange:** Update field names ([d3b36db](https://github.com/LuanRT/googlevideo/commit/d3b36db5cc4bb0b3c339d285018ee933f514794c))
* **protos:** Add `PartialSegment` and update `VideoPlaybackAbrRequest` ([#76](https://github.com/LuanRT/googlevideo/issues/76)) ([30f3734](https://github.com/LuanRT/googlevideo/commit/30f373435b9e95e94a33b0ab14926dd690212046))


### Bug Fixes

* **VideoPlaybackAbrRequest:** Make `partialSegments` a repeated field ([ef60146](https://github.com/LuanRT/googlevideo/commit/ef6014647b27cc3074ee2f2adc6c575591a8b032))

## [5.1.0](https://github.com/LuanRT/googlevideo/compare/googlevideo-v5.0.1...googlevideo-v5.1.0) (2026-11-30)


### Features

* **protos:** Add `EnabledTrackTypesBitfield` ([8c8dd49](https://github.com/LuanRT/googlevideo/commit/8c8dd49f4520c70f5e3a2c2d637f2ce21802bf9c))
* **protos:** Add `sendInitialSabrRequest` field to `NextRequestPolicy` ([0fb5b84](https://github.com/LuanRT/googlevideo/commit/0fb5b840636ff7dbc645624747998ef8eec601a1))


### Bug Fixes

* **SabrUmpProcessor:** Preserve first terminal UMP result ([#69](https://github.com/LuanRT/googlevideo/issues/69)) ([9139625](https://github.com/LuanRT/googlevideo/commit/9139625ce0417004ab4319121c085d3041897640))

## [5.0.1](https://github.com/LuanRT/googlevideo/compare/googlevideo-v5.0.0...googlevideo-v5.0.1) (2026-10-23)


### Bug Fixes

* **formatUtils#buildSabrFormat:** Add proper support for raw format objects ([9164200](https://github.com/LuanRT/googlevideo/commit/9164200339426995bfa8b1aac901e57d3a1a261b))
* **Protos:** Don't decode playback cookie ([8203be5](https://github.com/LuanRT/googlevideo/commit/8203be53beaea3f504fdc820fd61253ed6e28176))

## [5.0.0](https://github.com/LuanRT/googlevideo/compare/googlevideo-v4.1.1...googlevideo-v5.0.0) (2026-10-20)


### ⚠ BREAKING CHANGES

* **SabrStream:** Please see https://github.com/LuanRT/googlevideo/pull/54 for more info on what's changed.

### Features

* **SabrPlaybackOptions#videoPreferences:** Add `hdr` flag ([2971027](https://github.com/LuanRT/googlevideo/commit/2971027cc9a4dc945a1ade4b0f58a70200822602))
* **utils:** Add a proper `BandwidthEstimator` ([c6f1abb](https://github.com/LuanRT/googlevideo/commit/c6f1abb8f0cc6299299e7c88313b3ab8cf0d9753))


### Bug Fixes

* **EmsgSegmentMetadata:** Correct live latency calculation ([b6f4877](https://github.com/LuanRT/googlevideo/commit/b6f48772b2255d16f2205bd8da02cb79c6f8d4b8))
* **SabrStream:** Ignore unused streams ([#56](https://github.com/LuanRT/googlevideo/issues/56)) ([44e360a](https://github.com/LuanRT/googlevideo/commit/44e360aa1be47298d51535454f899501cf29ce0c))
* **SabrStream:** Implement fallback URL logic ([#59](https://github.com/LuanRT/googlevideo/issues/59)) ([01d5b09](https://github.com/LuanRT/googlevideo/commit/01d5b091a6ce88ebf6d25a7b1b88914d9e16c294))


### Code Refactoring

* **SabrStream:** Rewrite & add livestream support ([de3efde](https://github.com/LuanRT/googlevideo/commit/de3efde38264f40baf0013f7cbc0498d8ad55aa9))

## [4.1.1](https://github.com/LuanRT/googlevideo/compare/googlevideo-v4.1.0...googlevideo-v4.1.1) (2026-07-13)


### Miscellaneous Chores

* release v4.1.1 ([28a2f11](https://github.com/LuanRT/googlevideo/commit/28a2f1180f9f2803f2ea0e04716061dd31c65241))

## [4.1.0](https://github.com/LuanRT/googlevideo/compare/googlevideo-v4.0.4...googlevideo-v4.1.0) (2026-07-12)


### Features

* **protos:** Export SabrSeek protobuf ([#49](https://github.com/LuanRT/googlevideo/issues/49)) ([2de7d84](https://github.com/LuanRT/googlevideo/commit/2de7d84cfbc602c337727291aba78930e4e6c4b1))

## [4.0.4](https://github.com/LuanRT/googlevideo/compare/googlevideo-v4.0.3...googlevideo-v4.0.4) (2025-09-14)


### Bug Fixes

* **generate-proto:** Use `forceLong=string` option ([c240c97](https://github.com/LuanRT/googlevideo/commit/c240c97c233def9073cad3cc0740ffd54089bde1))

## [4.0.3](https://github.com/LuanRT/googlevideo/compare/googlevideo-v4.0.2...googlevideo-v4.0.3) (2025-08-16)


### Bug Fixes

* **SabrStreamingAdapter:** Add `lastPlayerTimeSecs` to prevent stale data usage ([4112e35](https://github.com/LuanRT/googlevideo/commit/4112e3542298d3dbc617addf5227e8d9bd340d94))
* **SabrUmpProcessor:** Init segment not being fetched when cache is disabled ([5238e73](https://github.com/LuanRT/googlevideo/commit/5238e7322a1cd5541808d83eb07d82e90d43623a))

## [4.0.2](https://github.com/LuanRT/googlevideo/compare/googlevideo-v4.0.1...googlevideo-v4.0.2) (2025-07-24)


### Bug Fixes

* **SabrStream:** Catch part decoding errors and improve stall detection logic ([b4a0728](https://github.com/LuanRT/googlevideo/commit/b4a0728f6ac29c5948c540f97b920b91b193c26b))

## [4.0.1](https://github.com/LuanRT/googlevideo/compare/googlevideo-v4.0.0...googlevideo-v4.0.1) (2025-07-22)


### Miscellaneous Chores

* **docs:** Add more tsdoc to make jsr happy ([5b84100](https://github.com/LuanRT/googlevideo/commit/5b84100979befab767d819a9606dde964d469341))

## [4.0.0](https://github.com/LuanRT/googlevideo/compare/googlevideo-v3.0.0...googlevideo-v4.0.0) (2025-07-22)


### ⚠ BREAKING CHANGES

* rework library ([#27](https://github.com/LuanRT/googlevideo/issues/27))

### Features

* rework library ([#27](https://github.com/LuanRT/googlevideo/issues/27)) ([a744d6a](https://github.com/LuanRT/googlevideo/commit/a744d6af0a09d9771780c2fcf490441c5cadea2a))

## [3.0.0](https://github.com/LuanRT/googlevideo/compare/googlevideo-v2.0.0...googlevideo-v3.0.0) (2025-03-23)


### ⚠ BREAKING CHANGES

* **protos:** Remove the fromJSON, toJSON, create and fromPartial functions ([#19](https://github.com/LuanRT/googlevideo/issues/19))

### Features

* Add support for unencrypted onesie requests & responses ([418898f](https://github.com/LuanRT/googlevideo/commit/418898faa91967ff8d60ab009d32ee49b6649ea5))
* **protos:** Add `LiveMetadata` protobuf ([#18](https://github.com/LuanRT/googlevideo/issues/18)) ([d389d24](https://github.com/LuanRT/googlevideo/commit/d389d242ab21450b750dd694889334f6a37ef4ca))
* **UMP:** Add support for partial parts ([d12432c](https://github.com/LuanRT/googlevideo/commit/d12432c0e5737f440abb75c42c7c430819751cdc))


### Code Refactoring

* **protos:** Remove the fromJSON, toJSON, create and fromPartial functions ([#19](https://github.com/LuanRT/googlevideo/issues/19)) ([c5c81a8](https://github.com/LuanRT/googlevideo/commit/c5c81a81edcd6640368ee9f09dfa4043a42ee0e7))

## [2.0.0](https://github.com/LuanRT/googlevideo/compare/googlevideo-v1.1.0...googlevideo-v2.0.0) (2024-11-02)


### ⚠ BREAKING CHANGES

* drop `cjs` support

### Code Refactoring

* drop `cjs` support ([ec64dd5](https://github.com/LuanRT/googlevideo/commit/ec64dd5183cd4ca755d9ea5efae3ffeade875f75))

## 1.1.0 (2024-10-24)


### Features

* init repo ([a508925](https://github.com/LuanRT/googlevideo/commit/a508925216a7fa0b71ae1e122d0e0f77ded1c819))
* **protos:** Add remaining onesie protos ([c352067](https://github.com/LuanRT/googlevideo/commit/c35206761a36d6188d3bf40d952db5f9255ab3bc))


### Bug Fixes

* **examples:** stop progress bars on completion ([5549a97](https://github.com/LuanRT/googlevideo/commit/5549a971736b7669fda71d6c3a4b3be6825c1e7f))
* **onesie-request:** clone session context to prevent original modification ([fbef7bd](https://github.com/LuanRT/googlevideo/commit/fbef7bd4171737366a31ecf94b9302970c58ca1f))
* **sabr:** Video-only playback is no longer supported ([3ab569c](https://github.com/LuanRT/googlevideo/commit/3ab569c63724b4efe264b1fe47ff8344e5d85fbe))
* **ServerAbrStream:** Ignore duplicate sequences ([d9fb943](https://github.com/LuanRT/googlevideo/commit/d9fb9431ed1b10858b3aef8a23b67e61880a8d99))
* **ServerAbrStream:** use optional chaining for `sequenceNumber` access ([48ef9be](https://github.com/LuanRT/googlevideo/commit/48ef9be26b3e9f1cf49fa7e02cccf79bbe4a551f))
* **ServerAbrStream:** validate server response ([e2e885b](https://github.com/LuanRT/googlevideo/commit/e2e885bf09ca498d1fd9137b0e8daf9270eacc27))


### Miscellaneous Chores

* release 1.1.0 ([4cd1877](https://github.com/LuanRT/googlevideo/commit/4cd18770bad86f95c65cf8f4073fd9456fb91eb8))
