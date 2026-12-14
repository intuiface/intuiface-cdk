# Changelog

## [3.0.0](https://github.com/intuiface/intuiface-cdk/compare/v2.3.0...v3.0.0) (2026-12-14)


### ⚠ BREAKING CHANGES

* **cli:** the CLI requires Node.js 22 or later.

### Features

* **cli:** customise the webpack config of every item or of one item with `webpack.config.cjs` ([3527f07](https://github.com/intuiface/intuiface-cdk/commit/3527f07642c302c9745167926e5ac11ca7a30d7b))
* **cli:** Enhance CLI with multi-item workspace support ([#119](https://github.com/intuiface/intuiface-cdk/issues/119)) ([3527f07](https://github.com/intuiface/intuiface-cdk/commit/3527f07642c302c9745167926e5ac11ca7a30d7b))
* **cli:** migrate 2.x and 1.x projects to a workspace with `intuiface-cli migrate` ([3527f07](https://github.com/intuiface/intuiface-cdk/commit/3527f07642c302c9745167926e5ac11ca7a30d7b))
* **core:** set the category of a binding converter with `@Converter({ category })` ([3527f07](https://github.com/intuiface/intuiface-cdk/commit/3527f07642c302c9745167926e5ac11ca7a30d7b))


### Bug Fixes

* **cli:** build projects whose folder path contains spaces ([3527f07](https://github.com/intuiface/intuiface-cdk/commit/3527f07642c302c9745167926e5ac11ca7a30d7b))
* **cli:** build projects whose tsconfig.json sets another `rootDir` than `./src` ([3527f07](https://github.com/intuiface/intuiface-cdk/commit/3527f07642c302c9745167926e5ac11ca7a30d7b))
* **cli:** describe inherited members and classes used as type or itemType in the .ifd ([#127](https://github.com/intuiface/intuiface-cdk/issues/127)) ([7ec4bb7](https://github.com/intuiface/intuiface-cdk/commit/7ec4bb744e50ab31689ab98dc061eb8a9f6cb90c))

## [2.3.0](https://github.com/intuiface/intuiface-cdk/compare/v2.2.0...v2.3.0) (2026-11-23)


### Features

* **core:** Expose reset API to handle reset/restart ([#126](https://github.com/intuiface/intuiface-cdk/issues/126)) ([fb1bc6b](https://github.com/intuiface/intuiface-cdk/commit/fb1bc6b3b1a27559053e9e024d7c0255866b8bae))
* **core:** Update Printer Service API ([aa49ae0](https://github.com/intuiface/intuiface-cdk/commit/aa49ae0ea5332d220c8ab5c359650c29c64de849))


### Bug Fixes

* **core:** Printer Doc ([0ceb688](https://github.com/intuiface/intuiface-cdk/commit/0ceb68802c7cfa12bed583485c95fa1045f8a0ae))

## [2.2.0](https://github.com/intuiface/intuiface-cdk/compare/v2.1.0...v2.2.0) (2026-07-22)


### Features

* Allow generation of custom binding converter ([#106](https://github.com/intuiface/intuiface-cdk/issues/106)) ([a916c49](https://github.com/intuiface/intuiface-cdk/commit/a916c492fdb8f5d666b14ab950b503b1ce1c743c))
* **binding-converter:** allow `async` method as converter ([#117](https://github.com/intuiface/intuiface-cdk/issues/117)) ([0771c3b](https://github.com/intuiface/intuiface-cdk/commit/0771c3bfc646dd69ed6aa365a3cb5a11247d1039))
* **core:** Add HCMS service for content access ([#120](https://github.com/intuiface/intuiface-cdk/issues/120)) ([d55fbf9](https://github.com/intuiface/intuiface-cdk/commit/d55fbf9ccc524ef5ae25efb3cd35ee82061db248))


### Bug Fixes

* **binding-converter:** update converter function name to match its class name ([0771c3b](https://github.com/intuiface/intuiface-cdk/commit/0771c3bfc646dd69ed6aa365a3cb5a11247d1039))
* **binding-converter:** update typescript configuration ([15206b3](https://github.com/intuiface/intuiface-cdk/commit/15206b32562676f8a6cbfa8c96436a794c5f5d39))
* **core:** Correct action parameter order ([#121](https://github.com/intuiface/intuiface-cdk/issues/121)) ([a3f81c5](https://github.com/intuiface/intuiface-cdk/commit/a3f81c5eb8dc48345f3ceff7674dbaf6210a2b41))
* **core:** Reverse the parameters in IFD constructor ([0771c3b](https://github.com/intuiface/intuiface-cdk/commit/0771c3bfc646dd69ed6aa365a3cb5a11247d1039))
* **intuiface-cdk:** update TypeScript configuration  ([#115](https://github.com/intuiface/intuiface-cdk/issues/115)) ([6f4a724](https://github.com/intuiface/intuiface-cdk/commit/6f4a724a9c7392d2da97fe7eaec00bcb0e63953f))


### Dependencies

* update dependencies ([#112](https://github.com/intuiface/intuiface-cdk/issues/112)) ([57cabf1](https://github.com/intuiface/intuiface-cdk/commit/57cabf1ad7d5f39871f9afda0b35a602bd69b61d))

## [2.1.0](https://github.com/intuiface/intuiface-cdk/compare/v2.0.2...v2.1.0) (2026-03-12)


### Features

* **core:** add category option to Action and Trigger decorators ([b05e3d1](https://github.com/intuiface/intuiface-cdk/commit/b05e3d10b42060d51a506b84666f9080e2596b19))
* **core:** add category option to Action and Trigger decorators ([ea1b595](https://github.com/intuiface/intuiface-cdk/commit/ea1b595d46aa87b87420b22b7ee117ca1f037ef1))


### Bug Fixes

* **interface-asset:** do not fail at project initialization if files are already existing ([#100](https://github.com/intuiface/intuiface-cdk/issues/100)) ([f83c07c](https://github.com/intuiface/intuiface-cdk/commit/f83c07c0724b749cbc502cc91b29c93594650df2))


### Dependencies

* update angular to version 20 ([#105](https://github.com/intuiface/intuiface-cdk/issues/105)) ([6bfbf8b](https://github.com/intuiface/intuiface-cdk/commit/6bfbf8b796554ff14981525930da50005a423ca7))

## [2.0.2](https://github.com/intuiface/intuiface-cdk/compare/v2.0.1...v2.0.2) (2025-04-14)


### Bug Fixes

* **cli:** display webpack output when building ([4cd0482](https://github.com/intuiface/intuiface-cdk/commit/4cd0482689221ff4e6949ca958ff12edd89df189))
* **cli:** Fix build when using multiple typescript files ([#92](https://github.com/intuiface/intuiface-cdk/issues/92)) ([f9bf76b](https://github.com/intuiface/intuiface-cdk/commit/f9bf76b1496c4e58fdf8d1bc2288230f6c565366))
* **cli:** handle extracting IA name from older project ([#94](https://github.com/intuiface/intuiface-cdk/issues/94)) ([805da65](https://github.com/intuiface/intuiface-cdk/commit/805da655eb84ee690ff2a0c57f44389e7829680b))
* removed unnecessary package.json and only write it at build time ([#95](https://github.com/intuiface/intuiface-cdk/issues/95)) ([e6209e8](https://github.com/intuiface/intuiface-cdk/commit/e6209e85cf5fcf0174e7d608f37222a763095f4b))

## [2.0.1](https://github.com/intuiface/intuiface-cdk/compare/v2.0.0...v2.0.1) (2025-04-03)


### Bug Fixes

* **cli:** fix missing jsdom in output package.json for intuiface-cli ([#88](https://github.com/intuiface/intuiface-cdk/issues/88)) ([0526c89](https://github.com/intuiface/intuiface-cdk/commit/0526c8980306fad0f7242dc51aa0584bd2762d64))

## [2.0.0](https://github.com/intuiface/intuiface-cdk/compare/v1.4.0...v2.0.0) (2025-04-01)


### ⚠ BREAKING CHANGES

* **core:** remove deprecated callbacks in usb serial service and work with promises

### Features

* **cli:** add new intuiface-cli to build interface asset project ([#86](https://github.com/intuiface/intuiface-cdk/issues/86)) ([974365f](https://github.com/intuiface/intuiface-cdk/commit/974365fedb45d16906adb111786dd214b6ec1287))
* **core:** Manage auto generated setter action ([#83](https://github.com/intuiface/intuiface-cdk/issues/83)) ([c0a5ef6](https://github.com/intuiface/intuiface-cdk/commit/c0a5ef6597513e1cc9a151eb70b13b9464659e17))
* update angular to version 17 ([#82](https://github.com/intuiface/intuiface-cdk/issues/82)) ([d7c73ff](https://github.com/intuiface/intuiface-cdk/commit/d7c73ff933f11421a30e3ef2b4cd9927905e1994))


### Bug Fixes

* **core:** add default values to parameters in ifd file ([#87](https://github.com/intuiface/intuiface-cdk/issues/87)) ([7a5ffda](https://github.com/intuiface/intuiface-cdk/commit/7a5ffda4da2d5b0c4beb072f7ed97685dd858a8c))
* **core:** expose `getInstance()` on system-info.service ([#84](https://github.com/intuiface/intuiface-cdk/issues/84)) ([02d4cfe](https://github.com/intuiface/intuiface-cdk/commit/02d4cfeee6797e040b89170d9159acdeb56ae87f))
* **interface-asset:** PN-3098: Can't build an IA with the CDK and Nodejs 20 and 22 ([d7c73ff](https://github.com/intuiface/intuiface-cdk/commit/d7c73ff933f11421a30e3ef2b4cd9927905e1994))


### Code Refactoring

* **core:** remove deprecated callbacks in usb serial service and work with promises ([d7c73ff](https://github.com/intuiface/intuiface-cdk/commit/d7c73ff933f11421a30e3ef2b4cd9927905e1994))

## [1.4.0](https://github.com/intuiface/intuiface-cdk/compare/v1.3.1...v1.4.0) (2024-08-28)


### Features

* **core:** manage complex object type in property ([#78](https://github.com/intuiface/intuiface-cdk/issues/78)) ([8740ba6](https://github.com/intuiface/intuiface-cdk/commit/8740ba61070c88240ed2098dae111f8cf1655079))
* **interface-asset:** Allow usage of `window` in interface asset ([#79](https://github.com/intuiface/intuiface-cdk/issues/79)) ([e2f4fc6](https://github.com/intuiface/intuiface-cdk/commit/e2f4fc6a00b2ae46a8c18d082a334c1b3651b72a))

## [1.3.1](https://github.com/intuiface/intuiface-cdk/compare/v1.3.0...v1.3.1) (2024-06-05)


### Bug Fixes

* **interface-asset:** Adds an example parameter to the Trigger ([#74](https://github.com/intuiface/intuiface-cdk/issues/74)) ([bd11688](https://github.com/intuiface/intuiface-cdk/commit/bd11688b68e2f01f4a7a33bd17629d7f5cbf8b77))

## [1.3.0](https://github.com/intuiface/intuiface-cdk/compare/v1.2.0...v1.3.0) (2023-12-21)


### Features

* **interface-asset:** Add Category property to Asset and Collections ([#67](https://github.com/intuiface/intuiface-cdk/issues/67)) ([fe5aafc](https://github.com/intuiface/intuiface-cdk/commit/fe5aafc87ad3301ca4b4e456645e98e2b0395b8f))


### Code Refactoring

* **core:** mark getInstance of USBSerialService as deprecated and expose createInstance ([#69](https://github.com/intuiface/intuiface-cdk/issues/69)) ([f435f3a](https://github.com/intuiface/intuiface-cdk/commit/f435f3ad3fb0a30a824dfa23e6cf71eae1cac362))

## [1.2.0](https://github.com/intuiface/intuiface-cdk/compare/v1.1.2...v1.2.0) (2023-11-15)


### Features

* **core:** Add color types ([99576f7](https://github.com/intuiface/intuiface-cdk/commit/99576f781e45897bfa1ea2bb1c9e2a31e80140de))
* **core:** Fix color types ([8e153a9](https://github.com/intuiface/intuiface-cdk/commit/8e153a9ef0facc6bc928f53b092be732ceed8088))
* **core:** Update solid color type ([fe90e83](https://github.com/intuiface/intuiface-cdk/commit/fe90e83edea790d279a8807e15a1af6183c475d4))
* Update Angular 16 ([de7bc7c](https://github.com/intuiface/intuiface-cdk/commit/de7bc7c92dccf96b1dac013ce68a11b11f970ffb))


### Bug Fixes

* **core:** PN-2933 use displayName in Action ([2c150b1](https://github.com/intuiface/intuiface-cdk/commit/2c150b125919236eee3eab98253c88961fd6adca))
* **core:** PN-3170 Add IA Title/Description, Add Description for all decorators ([09e729c](https://github.com/intuiface/intuiface-cdk/commit/09e729ce65fcb202c89cc968ab09949ea8cf7427))
* **interface-asset:** apply camelCase naming convention with ESLint ([00e6155](https://github.com/intuiface/intuiface-cdk/commit/00e6155682b1ca31066a110c4919212b423dd890))


### Dependencies

* **intuiface-cdk:** fix missing deps ([8162ec6](https://github.com/intuiface/intuiface-cdk/commit/8162ec6d5983241af875cf799978793f1afc6f6b))
* **intuiface-cdk:** update nx and angular to 16.10.0 ([176a53f](https://github.com/intuiface/intuiface-cdk/commit/176a53fde11e95038af2b0dfb5ca042c5f760f18))

## [1.1.2](https://github.com/intuiface/intuiface-cdk/compare/v1.1.1...v1.1.2) (2023-01-26)


### Bug Fixes

* **custom-asset:** update generation of custom asset ([adef5ae](https://github.com/intuiface/intuiface-cdk/commit/adef5ae748f701f39bcf4bfb372274e6c54437e6))
* **intuiface-cdk:** add 'deps' option for commit messages ([87279c0](https://github.com/intuiface/intuiface-cdk/commit/87279c0b7efe5cf9032114ebb4bc9114033252c2))


### Dependencies

* **intuiface-cdk:** clean packages ([adef5ae](https://github.com/intuiface/intuiface-cdk/commit/adef5ae748f701f39bcf4bfb372274e6c54437e6))
* **intuiface-cdk:** update nodejs & github actions ([adef5ae](https://github.com/intuiface/intuiface-cdk/commit/adef5ae748f701f39bcf4bfb372274e6c54437e6))
* **intuiface-cdk:** update packages and angular 14 ([adef5ae](https://github.com/intuiface/intuiface-cdk/commit/adef5ae748f701f39bcf4bfb372274e6c54437e6))

## [1.1.1](https://github.com/intuiface/intuiface-cdk/compare/v1.1.0...v1.1.1) (2022-12-01)


### Bug Fixes

* **interface-asset:** AbortSignal duplication when building IA ([#53](https://github.com/intuiface/intuiface-cdk/issues/53)) ([3c2506c](https://github.com/intuiface/intuiface-cdk/commit/3c2506c97d927293f772c57150fb52e8d334297d))

## [1.1.0](https://github.com/intuiface/intuiface-cdk/compare/v1.0.3...v1.1.0) (2022-11-22)


### Features

* **core:** add cacheScope option for CacheService ([0edfe0c](https://github.com/intuiface/intuiface-cdk/commit/0edfe0c990bc2e5bfe7a10ad914a4fad5cc2a8aa))
* **core:** expose CacheService ([112d963](https://github.com/intuiface/intuiface-cdk/commit/112d963309cb2ea2e8bc3e510911a471c5615c87))
* **interface-asset:** include timestamp in ifd version to increase at each build ([af238e2](https://github.com/intuiface/intuiface-cdk/commit/af238e2c1e740e54dc979e80a669c6b7792578b9))


### Bug Fixes

* **core:** generate correct syntax in ifd file for array of primitive ([9b0a3d2](https://github.com/intuiface/intuiface-cdk/commit/9b0a3d2fadc1f80041779c6c20331651cb4b4353))

## [1.0.3](https://github.com/intuiface/intuiface-cdk/compare/v1.0.2...v1.0.3) (2022-09-21)


### Bug Fixes

* **interface-asset:** Change initialization of workspace file for schematics ([b728cf8](https://github.com/intuiface/intuiface-cdk/commit/b728cf8343de7ef5e5c8c193cb9b3ab69bfb9421))

## [1.0.2](https://github.com/intuiface/intuiface-cdk/compare/v1.0.1...v1.0.2) (2022-09-21)


### Bug Fixes

* **interface-asset:** remove .vscode folder from gitignore ([01cc0dc](https://github.com/intuiface/intuiface-cdk/commit/01cc0dcc33292d81ef1245473f1a87270b9aa3f8))

## [1.0.1](https://github.com/intuiface/intuiface-cdk/compare/v1.0.0...v1.0.1) (2022-09-08)


### Bug Fixes

* **intuiface-cdk:** add shx to dev deps ([8d36560](https://github.com/intuiface/intuiface-cdk/commit/8d3656049a6db825435f5fa162797055f735c625))


### Code Refactoring

* **core:** change trigger propagation parameters ([be2bc81](https://github.com/intuiface/intuiface-cdk/commit/be2bc81747bf5b0acb081e3bae85b161663231df))

## 1.0.0 (2022-08-24)

* **intuiface-cdk:** release 1.0.0 ([3e36b15](https://github.com/intuiface/intuiface-cdk/commit/3e36b15b1126bf3a83bccf476416ed5b3f84973c))
