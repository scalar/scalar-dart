# Changelog

## [0.4.0](https://github.com/scalar/scalar-dart/compare/v0.3.0...v0.4.0) (2026-12-30)


### ⚠ BREAKING CHANGES

* **api:** 4 breaking changes to the SDK surface.
    - model-shape `ScalarDocListProjectsResponse.nextCursor` — required field only in after (review: new member; breaking if required and a request also uses this type)
    - model-shape `SdkBuildResponse.buildUid` — required field only in after (review: new member; breaking if required and a request also uses this type)
    - model-shape `SdkListResponse.nextCursor` — required field only in after (review: new member; breaking if required and a request also uses this type)
    - …and 1 more breaking change (see the commit body)

### Features

* **api:** add fields `GithubProject.signInExpirySeconds` ([c780459](https://github.com/scalar/scalar-dart/commit/c780459d5a67f0a397a9fab456f5e380f9209efa))
* **api:** add types `DocsProjectPromotion` (+4 more changes) ([78dc25d](https://github.com/scalar/scalar-dart/commit/78dc25d122d0eefad61d5bbf0b8a7b3a3c24ec70))
* **api:** update SDK surface (19 changes) ([f352812](https://github.com/scalar/scalar-dart/commit/f352812853f959420d3c427fa1aab3f364580e97))
* **api:** update SDK surface (2 changes) ([90cf4df](https://github.com/scalar/scalar-dart/commit/90cf4dfcf61fc1a51c76cf79738576b2119c9b4a))
* **api:** update SDK surface (5 changes) ([b196f08](https://github.com/scalar/scalar-dart/commit/b196f082edd10fc1008897f4d261f15f529bb59c))


### Chores

* **api:** update generated SDK content ([b26155f](https://github.com/scalar/scalar-dart/commit/b26155fae28aae622a9a7a2219ddf01fc0222e47))
* **api:** update generated SDK content ([9d72d86](https://github.com/scalar/scalar-dart/commit/9d72d86407c8b81a55a2a6d8b31b3b2dba6e4998))

## [0.3.0](https://github.com/scalar/scalar-dart/compare/v0.2.0...v0.3.0) (2026-12-02)


### Features

* **api:** initial SDK generation ([f4e9827](https://github.com/scalar/scalar-dart/commit/f4e98274e8885a0189b98aa8c8cd3b2026075b1e))


### Chores

* **api:** update generated SDK content ([c7f7e73](https://github.com/scalar/scalar-dart/commit/c7f7e731292dc19e4b062699d13bca7674ed6a70))
* **api:** update generated SDK content ([dc63a96](https://github.com/scalar/scalar-dart/commit/dc63a965104986f3f7345dfb4b6edaa8667eb7d8))
* **api:** update generated SDK content ([fb14192](https://github.com/scalar/scalar-dart/commit/fb14192e283a6b8cb964546ee3dbc45ac4079942))

## [0.2.0](https://github.com/scalar/scalar-dart/compare/v0.1.0...v0.2.0) (2026-12-02)


### Features

* **api:** initial SDK generation ([f4e9827](https://github.com/scalar/scalar-dart/commit/f4e98274e8885a0189b98aa8c8cd3b2026075b1e))


### Chores

* **api:** update generated SDK content ([c7f7e73](https://github.com/scalar/scalar-dart/commit/c7f7e731292dc19e4b062699d13bca7674ed6a70))
* **api:** update generated SDK content ([dc63a96](https://github.com/scalar/scalar-dart/commit/dc63a965104986f3f7345dfb4b6edaa8667eb7d8))
* **api:** update generated SDK content ([fb14192](https://github.com/scalar/scalar-dart/commit/fb14192e283a6b8cb964546ee3dbc45ac4079942))

## 0.1.0

- Initial release.
