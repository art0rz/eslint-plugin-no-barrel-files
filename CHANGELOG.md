## [1.3.1](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/v1.3.0...v1.3.1) (2026-04-12)


### Bug Fixes

* refresh lockfile for npm 11 ci ([e6efe55](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e6efe55859c7584ab7608e2960641a1e9b34d8b8))

# [1.3.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/v1.2.2...v1.3.0) (2026-04-12)


### Features

* support ESLint 10 ([71dba90](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/71dba909c52504f2aa17497db5714624121486b2))

## [3.0.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v2.3.0...eslint-plugin-no-barrel-files-v3.0.0) (2026-12-06)


### ⚠ BREAKING CHANGES

* **deps:** the plugin requires Node.js 20 or Node.js 22 and newer.

### Bug Fixes

* **ci:** avoid early grep exit in release override ([52966f8](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/52966f813fa5bafc2b67b9dac7bce6bf9ecb7c85))
* **deps:** update minimatch to v11 ([19df18b](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/19df18b33349140f308c27fd9a591532626ae080))

## [2.3.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v2.2.0...eslint-plugin-no-barrel-files-v2.3.0) (2026-10-20)


### Features

* resolve default and namespace re-exports ([cae8bf1](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/cae8bf1046184d624ef0bfa2dbca0c6ff11cb3b9))


### Bug Fixes

* add meta.defaultOptions and schema descriptions to rules ([9725c06](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/9725c067a52d94ad90e7644700779919e8fd8023))
* report plain imports of types re-exported via export all ([e63460f](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e63460f813da40f1e3e5d884827fa964cdb27de6))
* report type-only imports re-exported without the type modifier ([24d7c0b](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/24d7c0be5eb5a584805c4f1f8e8689938b31fd0e))

## [2.2.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v2.1.1...eslint-plugin-no-barrel-files-v2.2.0) (2026-07-28)


### Features

* allow intentional barrel files ([7adda7a](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/7adda7ae03dd3eebe2c15028ff53ca56d7a00e27))
* ignore intentional barrel imports ([e69920a](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e69920a0b0396077283c2f8e29cb4c2b46ccabc1))
* rewrite direct default barrel imports ([9618ad3](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/9618ad3e4d9a5b62faf173b41e1100fc3fbb8967))


### Bug Fixes

* regenerate npm lockfile ([369de08](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/369de08638c4642c22d4389da393d938047815b1))
* support npm 10 lockfile installs ([423e61f](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/423e61f69ee3d37789204a71e62d20879ee5d736))

## [2.1.1](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v2.1.0...eslint-plugin-no-barrel-files-v2.1.1) (2026-07-27)


### Performance Improvements

* avoid unnecessary import analysis ([e445136](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e4451360f855c9d6e50a18fe10b564da6f79aabb))
* share TypeScript resolution caches ([d0e43fa](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/d0e43fa603d674320b5404c01b9cf6c21a87f79b))
* skip external module resolution ([ddc726d](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/ddc726df8ab69ea3c203d1346ec99e2ce609684b))

## [2.1.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v2.0.2...eslint-plugin-no-barrel-files-v2.1.0) (2026-07-27)


### Features

* resolve local re-export barrels ([627ac19](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/627ac196fe9af6a4a4d1cf9516dcdf6ba93bad19))
* support TypeScript 6 ([fa1176a](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/fa1176a38c96d6f4dbb6495433a9eada9b9d64f2))


### Bug Fixes

* resolve aliases from configured base paths ([31fe0f8](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/31fe0f8bbc9c9177b6df89768682c0c6f89dda15))

## [2.0.2](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v2.0.1...eslint-plugin-no-barrel-files-v2.0.2) (2026-07-27)


### Bug Fixes

* derive plugin metadata version ([8d1ffab](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/8d1ffab5eac7276857020cedf26640c21869f14b))
* detect imports declared after exports ([3f0011e](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/3f0011e8ed03455ffed6f38eec51e4e1ed3f7496))


### Miscellaneous Chores

* release 2.0.2 ([91a17f8](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/91a17f842f44d756c68ee69ec0b6b45b553fd761))

## [2.0.1](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v2.0.0...eslint-plugin-no-barrel-files-v2.0.1) (2026-07-27)


### Bug Fixes

* build package before publishing ([c8c8ab4](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/c8c8ab4fdf4292a15a32acadb5cbec8b5d593a2b))

## [2.0.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v1.4.0...eslint-plugin-no-barrel-files-v2.0.0) (2026-04-26)


### Features

* add alias-aware source import fixes ([b2819c1](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/b2819c1e15c981fff4f540f11782f61bf1ae35e4))
* add dual-rule recommended config ([5f07cc1](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/5f07cc19e61ca41a7d5e5734802d7ae56f99b676))
* add prefer-source-imports rule ([867b772](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/867b7729a6a2477db075e7353545dec346f3ca19))


### Bug Fixes

* cover prefer-source-imports re-export edge cases ([8996d4a](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/8996d4a0498255acce53554879d3ea14732ab9ec))
* harden prefer-source-imports runtime and caches ([adbd1f5](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/adbd1f52c35a7e39748fbac90c144b9cae52555e))
* make prefer-source-imports typescript optional ([46862b9](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/46862b98567d1ab361d55389d3d91cb7b88bed9e))
* tighten optional typescript handling ([a9eb6e6](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/a9eb6e6e4364ded6091cfbee58f73c28eb758f16))


### Performance Improvements

* cache prefer-source-imports analysis ([b362aba](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/b362aba7af00704d179100b31b842ac5d7e1ae50))


### Miscellaneous Chores

* release 2.0.0 ([c484700](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/c484700f95d72e3f295b053e6ed3d502f904e6f5))

## [1.4.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/eslint-plugin-no-barrel-files-v1.3.1...eslint-plugin-no-barrel-files-v1.4.0) (2026-04-26)


### Features

* add linting ([e904dc9](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e904dc9e2f94a2b1c36c784dec0ae2bfff6280d9))
* add README ([60b11bd](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/60b11bd88dde540982b45e7dc9d56bdf56e0c430))
* add semantic-release ([2b1e892](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/2b1e892d37c0427c0318e7dc574173908629576b))
* additional test ([2fd3a0f](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/2fd3a0f97127a682d3cf6646943aed31f18fd8bd))
* detect named from exports ([f950fbc](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/f950fbcc90bf0a81cde2f330bbd7b4552c9a1920))
* **eslint:** add eslint-plugin-eslint-plugin ([0c6deec](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/0c6deec18125c76c4abaee13b741486dbcdab225))
* implement rule ([6bf5dec](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/6bf5deca3b05f4b1e61e5daf01eab65b15445da3))
* initial commit ([a2a58fb](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/a2a58fb5ffc3017e098854ec04f42bc020231abf))
* release workflow ([32c01ea](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/32c01ead881149b0140bb688b7b02180f023a670))
* support ESLint 10 ([71dba90](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/71dba909c52504f2aa17497db5714624121486b2))
* support flat config ([74ccee8](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/74ccee8fc62b66f66fd5a5a5328ccc1dd5872c13))


### Bug Fixes

* [#2](https://github.com/art0rz/eslint-plugin-no-barrel-files/issues/2) with named exports, the exported name instead of the local name would be checked ([9e2dfb9](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/9e2dfb9ade23b2fc24809e7d6f0b018b51be9b1d))
* [#2](https://github.com/art0rz/eslint-plugin-no-barrel-files/issues/2) with named exports, the exported name instead of the local name would be checked ([86ae096](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/86ae0962f235a2b1a6d6a7467c629060af1b0249))
* ensure 'error' is inferred as literal type in flat config ([420b152](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/420b152fc074952a199302a27ca8eb3a7f823eed))
* ensure 'error' is inferred as literal type in flat config ([e547a36](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e547a361470315e6fc278ad00335055c881032f5))
* **module:** [#7](https://github.com/art0rz/eslint-plugin-no-barrel-files/issues/7) missing types in build ([e88c6fb](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e88c6fb4ae0e5efa6d98e664afa7720aa33e51b7))
* refresh lockfile for npm 11 ci ([e6efe55](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e6efe55859c7584ab7608e2960641a1e9b34d8b8))
* use correct flag for installation ([9784934](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/9784934db8ebe6fe10a175e6b9b7ab9c41057a59))

## [1.2.2](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/v1.2.1...v1.2.2) (2025-07-24)


### Bug Fixes

* ensure 'error' is inferred as literal type in flat config ([e547a36](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e547a361470315e6fc278ad00335055c881032f5))

## [1.2.1](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/v1.2.0...v1.2.1) (2025-02-04)


### Bug Fixes

* **module:** [#7](https://github.com/art0rz/eslint-plugin-no-barrel-files/issues/7) missing types in build ([e88c6fb](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e88c6fb4ae0e5efa6d98e664afa7720aa33e51b7))

# [1.2.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/v1.1.2...v1.2.0) (2024-11-08)


### Features

* support flat config ([74ccee8](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/74ccee8fc62b66f66fd5a5a5328ccc1dd5872c13))

## [1.1.2](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/v1.1.1...v1.1.2) (2024-11-03)


### Bug Fixes

* use correct flag for installation ([9784934](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/9784934db8ebe6fe10a175e6b9b7ab9c41057a59))

## [1.1.1](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/v1.1.0...v1.1.1) (2024-05-29)


### Bug Fixes

* [#2](https://github.com/art0rz/eslint-plugin-no-barrel-files/issues/2) with named exports, the exported name instead of the local name would be checked ([86ae096](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/86ae0962f235a2b1a6d6a7467c629060af1b0249))

# [1.1.0](https://github.com/art0rz/eslint-plugin-no-barrel-files/compare/v1.0.0...v1.1.0) (2023-08-24)


### Features

* additional test ([2fd3a0f](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/2fd3a0f97127a682d3cf6646943aed31f18fd8bd))

# 1.0.0 (2023-08-24)


### Features

* add linting ([e904dc9](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/e904dc9e2f94a2b1c36c784dec0ae2bfff6280d9))
* add README ([60b11bd](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/60b11bd88dde540982b45e7dc9d56bdf56e0c430))
* add semantic-release ([2b1e892](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/2b1e892d37c0427c0318e7dc574173908629576b))
* detect named from exports ([f950fbc](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/f950fbcc90bf0a81cde2f330bbd7b4552c9a1920))
* **eslint:** add eslint-plugin-eslint-plugin ([0c6deec](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/0c6deec18125c76c4abaee13b741486dbcdab225))
* implement rule ([6bf5dec](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/6bf5deca3b05f4b1e61e5daf01eab65b15445da3))
* initial commit ([a2a58fb](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/a2a58fb5ffc3017e098854ec04f42bc020231abf))
* release workflow ([32c01ea](https://github.com/art0rz/eslint-plugin-no-barrel-files/commit/32c01ead881149b0140bb688b7b02180f023a670))
