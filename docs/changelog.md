# Changelog

## [1.2.2](https://github.com/equinor/mercury/compare/v1.2.1...v1.2.2) (2026-12-21)


### Miscellaneous Chores

* **deps-dev:** bump @kubb/plugin-fetch from 5.11.0 to 6.5.0 in /web ([4ae27a3](https://github.com/equinor/mercury/commit/4ae27a31136725fb4995a82bd17f63c79a25b593))
* **deps-dev:** bump @testing-library/jest-dom in /web ([0d85ed2](https://github.com/equinor/mercury/commit/0d85ed27c037da335eceabe255d2b4e7f1664e6f))
* **deps-dev:** bump jsdom from 30.1.3 to 31.3.0 in /web ([9e70b47](https://github.com/equinor/mercury/commit/9e70b471e34e42b50b6bb8fb718aeaee31a8d0ac))
* **deps-dev:** bump vite-plugin-checker from 0.14.5 to 1.1.0 in /web ([2810a51](https://github.com/equinor/mercury/commit/2810a51e2f139fba96573505789eca170194c9de))
* **deps:** bump actions/create-github-app-token in /.github/workflows ([087f65c](https://github.com/equinor/mercury/commit/087f65ceb9b5470d9d019cf7621371e3b4eb7174))
* **deps:** bump cachetools from 7.2.8 to 8.0.5 in /api ([e7b8a81](https://github.com/equinor/mercury/commit/e7b8a81f4105295f00e32983de6adf7ad7dedd4e))
* **deps:** bump docker/login-action in /.github/workflows ([19c8bf0](https://github.com/equinor/mercury/commit/19c8bf096481b3a2903f4624649c63cb129318f3))
* **deps:** bump equinor/radix-github-actions in /.github/workflows ([43fb4c2](https://github.com/equinor/mercury/commit/43fb4c20df71cd21dc1f606b4099a97ff6aee660))
* **deps:** bump filelock from 4.2.7 to 4.3.0 in /api ([c3b0f65](https://github.com/equinor/mercury/commit/c3b0f65b05e35918eede0203cf01c3625b85b5bf))
* **deps:** bump jdx/mise-action in /.github/workflows ([1c84b8f](https://github.com/equinor/mercury/commit/1c84b8f65872cf9631763f12a3c84c034c879c9d))
* **deps:** bump the back-end group across 1 directory with 9 updates ([bdc719d](https://github.com/equinor/mercury/commit/bdc719d56e15376aa471bfd9afafec060d0a45c8))
* **deps:** bump the dockerfile group across 2 directories with 2 updates ([3fd86d4](https://github.com/equinor/mercury/commit/3fd86d44a5810fa06bfb3c31fa5668dfa1236847))

## [1.2.1](https://github.com/equinor/mercury/compare/v1.2.0...v1.2.1) (2026-11-24)


### Continuous Integration

* update ghcr private image hub user ([484deaa](https://github.com/equinor/mercury/commit/484deaa9d8ba0e055a1386cc70b469eccf6df47b))

## [1.2.0](https://github.com/equinor/mercury/compare/v1.1.15...v1.2.0) (2026-11-06)


### Features

* add ty and remove mypy ([099ca5b](https://github.com/equinor/mercury/commit/099ca5bc249c9905447af2f52fced15d8189cfa2))
* add ty to devcontainer extensions ([674a7c5](https://github.com/equinor/mercury/commit/674a7c514b8cbe62f3a2399a8239fb8b2363b2d1))
* replace yarn with pnpm ([362d062](https://github.com/equinor/mercury/commit/362d0626f2ee618d259dd7d3f5a14ca1f218c483))
* update docs ([af9c499](https://github.com/equinor/mercury/commit/af9c49985a8dfb714725d772f4098a6fd1327f53))
* update runbook and fix diagrams that were impossible to read ([fe0b21c](https://github.com/equinor/mercury/commit/fe0b21c5df70e2e28ed1621c52c7e36ae9e7cf46))


### Bug Fixes

* add new azure identity client id ([58ce032](https://github.com/equinor/mercury/commit/58ce032a4eacbda6629fa7eb82f7709f9f26408f))
* better feedback text on login/logout ([6b09b56](https://github.com/equinor/mercury/commit/6b09b56bda94e5351c92a9dadad69ad6f7b87c50))
* fix small brain fart ([1d73cd4](https://github.com/equinor/mercury/commit/1d73cd43e22cb85140d6a34becb17d4daff38366))
* formatting and linting fixes ([4f3050a](https://github.com/equinor/mercury/commit/4f3050a67710d46b209bbfd64ebb86004224baa7))
* ignore changlelog.md in releaseplease ([c189399](https://github.com/equinor/mercury/commit/c1893995f16779d67d469f086326853f80421f71))
* linting passes ([353cf13](https://github.com/equinor/mercury/commit/353cf137714505ae8369589fa1b8c1ac994f6cc5))
* mini minor updates ([95da9d8](https://github.com/equinor/mercury/commit/95da9d8f9d4f720af828a35521b394b4e7070137))
* move the token from component-scope to module-scope ([369b973](https://github.com/equinor/mercury/commit/369b97337ba4e2c9e7eaf39f49d81972d83e9e5b))
* remove login page and improve login flow ([d571294](https://github.com/equinor/mercury/commit/d571294059a7c0e7804d4c8b7cf4c65fbf675545))
* remove the edge case AuthError logout screen ([b56f052](https://github.com/equinor/mercury/commit/b56f0520763c980da08e0d6fc0e9b761b7a279ff))
* revive devcontainer, update config (to be like ccs-hub), add equinor cert dockerfile, update node, cleanup extensions.json, and dependencies.toml ([5565a65](https://github.com/equinor/mercury/commit/5565a650c9c72293ee341989dd40f446ec144afb))
* set autoLogin to true ([091ead7](https://github.com/equinor/mercury/commit/091ead7eeb31dcf6c513ff94e7e93ea94282b673))
* update docs to follow newer biome standards, remove deprecated "recommended" field and fix faulty &lt;a&gt; setup ([566aab1](https://github.com/equinor/mercury/commit/566aab11b080155c8a2d5c54a9fecba1c680634b))
* update minors ([b7c6110](https://github.com/equinor/mercury/commit/b7c6110a433306ccb291bd9bd90c43b98edfe390))


### Documentation

* **wip:** write more in about section + add diagram ([87d06e4](https://github.com/equinor/mercury/commit/87d06e444ec05074a9e5ac1fbccda257638725c3))


### Miscellaneous Chores

* add managed identity connection ([80de3fa](https://github.com/equinor/mercury/commit/80de3fa9db128c8f9d5e943508cc62d23c8dd03f))
* add TS lint to precommit, cleanup lint.toml, revert kubb -&gt; do seperate pr, fix  vitest ([484e782](https://github.com/equinor/mercury/commit/484e7825a293ac4355660ead3cabf9ddf0cac806))
* backend dependency updates, update httpx-&gt;httpx2 ([a9e9430](https://github.com/equinor/mercury/commit/a9e9430bbbe8435e5529b42694598bfeb78dda8a))
* **deps-dev:** bump @types/node from 25.9.1 to 26.1.1 in /web ([4345df7](https://github.com/equinor/mercury/commit/4345df791bfa5f1d628acb06d45d337c71ea830a))
* **deps-dev:** bump types-cachetools in /api ([2a612e4](https://github.com/equinor/mercury/commit/2a612e4d469a990e876cac9100049863a8fd39bc))
* **deps-dev:** bump vite from 8.0.14 to 8.0.16 in /web ([86affcd](https://github.com/equinor/mercury/commit/86affcdb10ce723df1f758ff05ea190fa1f93333))
* **deps-dev:** bump vite from 8.0.16 to 8.1.0 in /web ([63d7d9e](https://github.com/equinor/mercury/commit/63d7d9ea5ee1ef4ea6a2133f97e326328f85c7a8))
* **deps-dev:** bump vite from 8.1.0 to 8.1.1 in /web ([e9b7a74](https://github.com/equinor/mercury/commit/e9b7a745854483cd56bedc2e726ff09045a6c856))
* **deps-dev:** bump vite from 8.1.1 to 8.1.2 in /web ([4382ebb](https://github.com/equinor/mercury/commit/4382ebbf53fec1d2a84cf16e4d66b899ba25cf3d))
* **deps-dev:** bump vite from 8.1.2 to 8.1.3 in /web ([844c5b0](https://github.com/equinor/mercury/commit/844c5b0ba4e52da6dc7781694ed873dcfd2d57ca))
* **deps:** bump @babel/core from 7.29.0 to 7.29.7 in /web ([6aee9d7](https://github.com/equinor/mercury/commit/6aee9d7053656280aea9d960e9ce7469a8ea3c20))
* **deps:** bump @nevware21/ts-utils from 0.13.0 to 0.14.0 in /web ([c360291](https://github.com/equinor/mercury/commit/c3602918913b38c8493aa8bf41d1450f88940f49))
* **deps:** bump actions/checkout in /.github/workflows ([152a3ff](https://github.com/equinor/mercury/commit/152a3ff8446c3f3471be7ae77cc08d3250692ff9))
* **deps:** bump actions/checkout in /.github/workflows ([1904cde](https://github.com/equinor/mercury/commit/1904cdeede93cfcded6bf159944f1001a91c6f5a))
* **deps:** bump azure/login in /.github/actions/azure-login ([554e5b8](https://github.com/equinor/mercury/commit/554e5b893694a0b1f778511f48d5c50e81b411bd))
* **deps:** bump cryptography from 46.0.7 to 48.0.1 in /api ([6beae44](https://github.com/equinor/mercury/commit/6beae44511120cb2eb844bfe844c93d63f1253e1))
* **deps:** bump docker/build-push-action in /.github/workflows ([52fda82](https://github.com/equinor/mercury/commit/52fda82504115cb2a9b34c025f0e8135db3646c3))
* **deps:** bump docker/login-action in /.github/workflows ([f4b4536](https://github.com/equinor/mercury/commit/f4b4536437ad575beeec43df5cbaf118a109e665))
* **deps:** bump docker/login-action in /.github/workflows ([1bc0e3e](https://github.com/equinor/mercury/commit/1bc0e3e26e6a79e6456dd355a93c2248090c0a5a))
* **deps:** bump docker/setup-buildx-action in /.github/workflows ([5614578](https://github.com/equinor/mercury/commit/56145786f11bff06c99dbddc96ce4b45480bd6a1))
* **deps:** bump fast-uri from 3.1.2 to 3.1.4 in /web ([5fe894b](https://github.com/equinor/mercury/commit/5fe894bf41f78902ec3daaf405ab31af275a20f7))
* **deps:** bump jdx/mise-action in /.github/workflows ([a7c0243](https://github.com/equinor/mercury/commit/a7c0243289fee85e0023769044067b22281ba87e))
* **deps:** bump jdx/mise-action in /.github/workflows ([7762e42](https://github.com/equinor/mercury/commit/7762e421a5a6ab125d27597391a70d3d77499417))
* **deps:** bump js-yaml from 4.1.1 to 4.2.0 in /web ([94506cb](https://github.com/equinor/mercury/commit/94506cb8c037293819ab80e8ad558ebfb0b9b8e5))
* **deps:** bump js-yaml from 4.2.0 to 4.3.0 in /web ([faae741](https://github.com/equinor/mercury/commit/faae7410dde67f57261beabf660e3fd938360b17))
* **deps:** bump mkdocs-material from 9.7.6 to 9.7.7 in /api ([c007203](https://github.com/equinor/mercury/commit/c007203cb0b15583eab7dac9f67bfa042f040dc9))
* **deps:** bump nginx ([ed851cf](https://github.com/equinor/mercury/commit/ed851cf05700d6eeeb5e237aa6cec50f4cc3c700))
* **deps:** bump pydantic-settings from 2.14.1 to 2.14.2 in /api ([f3e6ad5](https://github.com/equinor/mercury/commit/f3e6ad5869a864e20fbce2f518ebfcba5e798e01))
* **deps:** bump pyjwt from 2.13.0 to 2.15.0 in /api ([8c35a3a](https://github.com/equinor/mercury/commit/8c35a3a273ce90ef4a74afb99441e6b36e9a982d))
* **deps:** bump pymdown-extensions from 10.21.2 to 10.21.3 in /api ([a1710fa](https://github.com/equinor/mercury/commit/a1710faae978a9a4a7fafa6e12b8bee6cca86259))
* **deps:** bump shell-quote from 1.8.3 to 1.8.4 in /web ([3feac56](https://github.com/equinor/mercury/commit/3feac5625b3adbde29c320c04b50d128f889f481))
* **deps:** bump shell-quote from 1.8.4 to 1.10.0 in /web ([bde72ac](https://github.com/equinor/mercury/commit/bde72ac5d52d7cbd63c62547935010ca630a8f7f))
* **deps:** bump starlette from 0.50.0 to 1.0.1 in /api ([19cc07a](https://github.com/equinor/mercury/commit/19cc07ac96bf7c8cd302ea98e96b4cc9c8d55a62))
* **deps:** bump starlette from 1.0.1 to 1.3.1 in /api ([d746834](https://github.com/equinor/mercury/commit/d74683424447c810125671fdce68498969e57a9e))
* **deps:** bump the back-end group across 1 directory with 15 updates ([7a539bb](https://github.com/equinor/mercury/commit/7a539bb22a35c2fae72a5cfb543180489acabea8))
* **deps:** bump the back-end group across 1 directory with 8 updates ([1d69126](https://github.com/equinor/mercury/commit/1d691260cb8f6050f5b7b7310b79ff4a934be85a))
* **deps:** bump the dockerfile group across 2 directories with 2 updates ([ede3f20](https://github.com/equinor/mercury/commit/ede3f2037cdec69eb7ede9da22441049ebe3328d))
* **deps:** bump the front-end group across 1 directory with 21 updates ([ad3e9f9](https://github.com/equinor/mercury/commit/ad3e9f910009daa33416067cc8fe76167a63b7ff))
* **deps:** bump the front-end group in /web with 16 updates ([410ce63](https://github.com/equinor/mercury/commit/410ce635d64501b8e0908bd445b3c14876a81e8e))
* **deps:** bump undici from 7.25.0 to 7.28.0 in /web ([98e8b72](https://github.com/equinor/mercury/commit/98e8b72c628835b9aaafe54cb0a2e45b7edaa349))
* **deps:** bump urllib3 from 2.7.0 to 2.8.0 in /api ([3497d7b](https://github.com/equinor/mercury/commit/3497d7b79bfee9eaffd9f79e83270b40b60db84e))
* enable auto route tracking for tracking users ([ba2ac9a](https://github.com/equinor/mercury/commit/ba2ac9afc74a23f441942fed1725ebf338ef29d6))
* jsdom + jstest ([34e95d3](https://github.com/equinor/mercury/commit/34e95d3d4dc386ed5c7a8371a33c9512b2a196c6))
* leftover changes from kubb migrations ([eb99816](https://github.com/equinor/mercury/commit/eb99816d35ba818a17676f6937ee7448422fe772))
* migrate kubb 4-&gt;5 ([b599896](https://github.com/equinor/mercury/commit/b59989632f17ed2d0acf6b823be056ada4611753))
* remove archived architecture contract from app, this is found in official equinor systems now ([6c06858](https://github.com/equinor/mercury/commit/6c0685807efdff9aa9d42b7ab1220799ed762e66))
* remove comment and run prek ([50b33ff](https://github.com/equinor/mercury/commit/50b33ffebb3b1ab955906ebf03b720a48d5acf34))
* remove LIBHG_VERSION as a github variable ([49fa2d3](https://github.com/equinor/mercury/commit/49fa2d3e042934843a04d5e3fed72301f1020f63))
* remove metrics and openapi spam in app insights ([c01d890](https://github.com/equinor/mercury/commit/c01d890fbe02c22408980e6c176aa227d576ea7d))
* revert StricMode deletion ([5a97536](https://github.com/equinor/mercury/commit/5a9753661e0eb8d6c156696be47bf30718c63c94))
* update gitignore ([3f42112](https://github.com/equinor/mercury/commit/3f4211286b9ec9d5902f675d34b53f75bfe6e7e5))
* update pre-commit ([e6c7aad](https://github.com/equinor/mercury/commit/e6c7aad9760482756d8a3396a44846ee2ec0b11b))
* update TS to 7 ([ff43e8e](https://github.com/equinor/mercury/commit/ff43e8e00696c50107686ef405950bbb5bfdb64a))
* update vite major ([a1ffb2d](https://github.com/equinor/mercury/commit/a1ffb2d8f1817e63df0d4468ea5080e242154da4))


### Continuous Integration

* ids are not sensitive, hardcoding them in the composite action reduces the lines of code needed, and gives us a single source of truth ([fb70af0](https://github.com/equinor/mercury/commit/fb70af025e7d50dd0a02da6d3dcfd68acf52ec2e))
* ids for new subscription is added ([4ec520d](https://github.com/equinor/mercury/commit/4ec520d48f01d05e74164c72209164213d3474fa))
* update github actions and nginx base image ([49b6ad9](https://github.com/equinor/mercury/commit/49b6ad95e6e25859ce64cdffb950e6b05874f412))
* update workflows to use secret directly from keyvault ([f89dcb1](https://github.com/equinor/mercury/commit/f89dcb1936a8358e539c35f6566f7ece700d2079))

## [1.1.15](https://github.com/equinor/mercury/compare/v1.1.14...v1.1.15) (2026-05-20)

### Styles

- fix biome formatting in devcontainer.json ([a208ffb](https://github.com/equinor/mercury/commit/a208ffb851558d7fde8e96232da06eed8900a541))


### Miscellaneous Chores

- **deps-dev:** bump @vitejs/plugin-react from 5.2.0 to 6.0.1 in /web ([9723bd1](https://github.com/equinor/mercury/commit/9723bd16b50e82b41401ec496994fffd5512dc1c))
- **deps-dev:** bump mypy from 1.20.2 to 2.1.0 in /api ([8922b6b](https://github.com/equinor/mercury/commit/8922b6b4fae3df7f63ac4450a13162ffe5485944))
- **deps-dev:** bump types-cachetools in /api ([51fe5c6](https://github.com/equinor/mercury/commit/51fe5c6dc54e8702c70598e3432947983e6d7d57))
- **deps:** bump alpine ([8a39cde](https://github.com/equinor/mercury/commit/8a39cde1b2fba1c0e2ae4ed9b6293259316064f4))
- **deps:** bump fast-uri from 3.1.0 to 3.1.2 in /web ([65c5547](https://github.com/equinor/mercury/commit/65c5547069075b28b21667034a355edcfea27695))
- **deps:** bump googleapis/release-please-action in /.github/workflows ([cbfccbf](https://github.com/equinor/mercury/commit/cbfccbffceeff6baeac62eb5a48f5b800021f889))
- **deps:** bump idna from 3.11 to 3.15 in /api ([0fef0d4](https://github.com/equinor/mercury/commit/0fef0d44fcc46d6bc8a8cb235267c0498be8c994))
- **deps:** bump python-dotenv from 1.2.1 to 1.2.2 in /api ([7b06b32](https://github.com/equinor/mercury/commit/7b06b323720cef9a0cc86d3c1c4c82521232f0bc))
- **deps:** bump the back-end group across 1 directory with 3 updates ([3b7f0bc](https://github.com/equinor/mercury/commit/3b7f0bcc23169a25b352b7498b359fa9efa231b5))
- **deps:** bump the back-end group in /api with 9 updates ([8f77632](https://github.com/equinor/mercury/commit/8f776328f178e9c388951af091c65b0e32e0dacc))
- **deps:** bump the front-end group in /web with 21 updates ([4de22ed](https://github.com/equinor/mercury/commit/4de22edbe197415cef2e3bd48cdac4c90b60cf48))
- **deps:** bump the front-end group in /web with 7 updates ([3bcc561](https://github.com/equinor/mercury/commit/3bcc56106c60e889d9fb8229cde5c4e0b38b2169))
- **deps:** bump urllib3 from 2.6.3 to 2.7.0 in /api ([8c90e82](https://github.com/equinor/mercury/commit/8c90e829634304b09d67963aab4bdd1785482a67))


### Build System

- harden against supply-chain attacks ([13b6694](https://github.com/equinor/mercury/commit/13b669477305da298e8ac3e65531d8d06052bc60))

## [1.1.14](https://github.com/equinor/mercury/compare/v1.1.13...v1.1.14) (2026-04-16)

### Miscellaneous Chores

- **deps-dev:** bump pytest from 9.0.2 to 9.0.3 in /api ([e60a1ca](https://github.com/equinor/mercury/commit/e60a1cae67e818c8af5d8de82a8af4fb02249795))
- **deps-dev:** bump types-cachetools in /api ([c049495](https://github.com/equinor/mercury/commit/c049495a7c76929a71636ee3037f39aa809c96a1))
- **deps:** bump cryptography from 46.0.6 to 46.0.7 in /api ([3fcbd2d](https://github.com/equinor/mercury/commit/3fcbd2dad0a1e04730a63968ed0800f794261398))
- **deps:** bump the back-end group in /api with 4 updates ([4ef66ba](https://github.com/equinor/mercury/commit/4ef66ba163039892fadf32bc5874e72a9050b01f))

## [1.1.13](https://github.com/equinor/mercury/compare/v1.1.12...v1.1.13) (2026-04-07)

### Bug Fixes

- use bundler moduleResolution for TypeScript 6 compatibility ([e16524d](https://github.com/equinor/mercury/commit/e16524da5e3567b09712478293c1ba61cca18358))


### Miscellaneous Chores

- **deps-dev:** bump typescript from 5.9.3 to 6.0.2 in /web ([beeee3a](https://github.com/equinor/mercury/commit/beeee3ab234e512dc12568e0b1051d5c46965f6c))
- **deps-dev:** bump vite from 7.3.1 to 7.3.2 in /web ([2acb722](https://github.com/equinor/mercury/commit/2acb722103fcddba09aa8bcefac250f80030b8ca))
- **deps-dev:** bump vite from 7.3.1 to 8.0.3 in /web ([4c41e96](https://github.com/equinor/mercury/commit/4c41e9642dca15b924cef1aff1f164db0235976f))
- **deps-dev:** bump vite-plugin-svgr from 4.5.0 to 5.0.0 in /web ([d8ee4a8](https://github.com/equinor/mercury/commit/d8ee4a81eb7fd2bffbc710d3388d2c3410bcdf49))
- **deps:** bump cryptography from 46.0.5 to 46.0.6 in /api ([a02040e](https://github.com/equinor/mercury/commit/a02040eef61233f1192008fcf1b3edd9a0f35acb))
- **deps:** bump lodash from 4.17.23 to 4.18.1 in /web ([0703be5](https://github.com/equinor/mercury/commit/0703be5201b51698337e2154053a2d71d3362fed))
- **deps:** bump the back-end group across 1 directory with 8 updates ([1e52571](https://github.com/equinor/mercury/commit/1e52571210e66db2aaeef0039d56deaf71478d8c))
- **deps:** bump the front-end group in /web with 12 updates ([8d624ab](https://github.com/equinor/mercury/commit/8d624abcc890ca2077907d751370add40e79fa89))

## [1.1.12](https://github.com/equinor/mercury/compare/v1.1.11...v1.1.12) (2026-03-26)

### Miscellaneous Chores

- **deps:** bump picomatch from 4.0.3 to 4.0.4 in /web ([1b68e7f](https://github.com/equinor/mercury/commit/1b68e7f52671c190d815b6c8872d6ccfb94eb0a2))
- **deps:** bump requests from 2.32.5 to 2.33.0 in /api ([d1fcfae](https://github.com/equinor/mercury/commit/d1fcfae88c463b185f29fe0956abee7638de4b02))

## [1.1.11](https://github.com/equinor/mercury/compare/v1.1.10...v1.1.11) (2026-03-17)

### Miscellaneous Chores

- add patterns to pre-commit dependabot group ([0485912](https://github.com/equinor/mercury/commit/04859120b4f3786550da7d9df34c2fe52b8c68be))
- add pre-commit ecosystem to dependabot config ([ce0e765](https://github.com/equinor/mercury/commit/ce0e765c2507b4398d3f48e9a8b923ec6a39c746))
- **deps-dev:** bump @vitejs/plugin-react from 5.1.4 to 5.2.0 in /web ([282348a](https://github.com/equinor/mercury/commit/282348afd38c703619b8df32903cbf01b23bff81))
- **deps-dev:** bump jsdom from 28.1.0 to 29.0.0 in /web ([6bb2b72](https://github.com/equinor/mercury/commit/6bb2b72c912c11edb482b63ec3ccdb98275a3d11))
- **deps-dev:** bump the front-end group in /web with 8 updates ([550b42f](https://github.com/equinor/mercury/commit/550b42f5e3bf0dc1749691100734154f8b9874eb))
- **deps-dev:** bump types-cachetools in /api ([cca7e88](https://github.com/equinor/mercury/commit/cca7e88976e1fcf429475099209bc842e1a4e35d))
- **deps:** bump actions/create-github-app-token in /.github/workflows ([2e33022](https://github.com/equinor/mercury/commit/2e33022e23287767ee48ae78a6e3702c6776de83))
- **deps:** bump docker/build-push-action in /.github/workflows ([acd41ac](https://github.com/equinor/mercury/commit/acd41ac082e0bd54c4e1163c7874632aaf337e49))
- **deps:** bump docker/login-action from 3 to 4 in /.github/workflows ([9c9bc4a](https://github.com/equinor/mercury/commit/9c9bc4a0065d35b796fdf798dc1ec91ff7c97a20))
- **deps:** bump docker/setup-buildx-action in /.github/workflows ([7fa70f2](https://github.com/equinor/mercury/commit/7fa70f2b63a4e79ffd32f7f0ac2e63b4986f61af))
- **deps:** bump jdx/mise-action from 3 to 4 in /.github/workflows ([4a5fdef](https://github.com/equinor/mercury/commit/4a5fdef54d312a2d3893d2a58c4a66667e2b326b))
- **deps:** bump the back-end group in /api with 5 updates ([c64d368](https://github.com/equinor/mercury/commit/c64d368709f3486341749b7ebd5a50fbdeda673f))

## [1.1.10](https://github.com/equinor/mercury/compare/v1.1.9...v1.1.10) (2026-03-16)

### Miscellaneous Chores

- **deps:** bump pyjwt from 2.11.0 to 2.12.0 in /api ([ab54d08](https://github.com/equinor/mercury/commit/ab54d08f96ca8e3f1239edb6d10337c195eb4395))
- **deps:** bump undici from 7.22.0 to 7.24.1 in /web ([fff233c](https://github.com/equinor/mercury/commit/fff233c2175cf74294041c03723ef6bc0c516c9d))


### Code Refactoring

- fix response class for metrics endpoint ([d87540a](https://github.com/equinor/mercury/commit/d87540a9c56143366509be3be692b7eae43552a7))

## [1.1.9](https://github.com/equinor/mercury/compare/v1.1.8...v1.1.9) (2026-03-12)

### Bug Fixes

- address PR review comments ([3c9dc67](https://github.com/equinor/mercury/commit/3c9dc67e07059a3533d6ba9a8d51b6d6324998a9))
- **api:** handle expired JWT gracefully without traceback ([f2578b5](https://github.com/equinor/mercury/commit/f2578b5dcb6a760caa91ca7b988d49f7842f8ef3))
- **api:** remove orphaned timer() call and wrap np.allclose in bool() ([be3a084](https://github.com/equinor/mercury/commit/be3a0842819216d2426d9f049f36426f629a4e2e))
- **api:** use TestClient context manager for proper ASGI lifespan handling in tests ([1e93494](https://github.com/equinor/mercury/commit/1e93494d37e1ed8012eb84fd43ad4bbfda59244f)), closes [#741](https://github.com/equinor/mercury/issues/741)
- harden curl in pre-commit script\n\n- Use curl -sf to fail on HTTP errors\n- Use localhost instead of 0.0.0.0 for client requests\n- Add trap for temp file cleanup on all exit paths ([2396bd0](https://github.com/equinor/mercury/commit/2396bd0e96752b4c073f6131340f26889482524a))
- remove duplicate curl call in API client generation script ([87a78f1](https://github.com/equinor/mercury/commit/87a78f1ba29dbb946cc5c4b4e53752e1e47c0893))
- **web:** address PR review comments ([b53aaa9](https://github.com/equinor/mercury/commit/b53aaa9d93a2e726f9f18decd25d35cb24338434))
- **web:** feed flow input does not accept decimals or exponentials ([0869a0d](https://github.com/equinor/mercury/commit/0869a0d745890445278b0a5fc29baaa60db6fc15)), closes [#258](https://github.com/equinor/mercury/issues/258)
- **web:** handle unauthorized error on component fetch ([ccc72af](https://github.com/equinor/mercury/commit/ccc72afca2200218dba6354cf1678b89fcc113c3)), closes [#733](https://github.com/equinor/mercury/issues/733)
- **web:** reject whitespace and Infinity in feed flow input ([c710841](https://github.com/equinor/mercury/commit/c7108414956317661aaecd1c9c5812592c3a69c7))


### Documentation

- add revised docs ([bbcbfbc](https://github.com/equinor/mercury/commit/bbcbfbc88d8018f2defd2ea4af7b82dc478bc71a))
- Add SCM badge ([ac38b3b](https://github.com/equinor/mercury/commit/ac38b3ba59e499f946069ad44e9646b14f4df9c1))
- Add varia docs ([c12c049](https://github.com/equinor/mercury/commit/c12c049f8837f81d524c3275bb89241e8d51b59c))
- make docs live in Varia ([8fd2a48](https://github.com/equinor/mercury/commit/8fd2a48a8b140756c2404356d2a608ef62beb9df))
- move changelog ([533cbcf](https://github.com/equinor/mercury/commit/533cbcfea51453aa23f22a6120da0cedc158bf59))
- refactor readme ([ec00d52](https://github.com/equinor/mercury/commit/ec00d52f7f6a321d91f3e9357101256f0e26d73a))
- remove stale web readme ([ed2367b](https://github.com/equinor/mercury/commit/ed2367bafe0dbeb1a82ad780cc267f255df472a5))
- update readme ([61df7ad](https://github.com/equinor/mercury/commit/61df7ad72454a2ba8a74ac6c74a4dde377d7ea5c))
- update runbook to follow template ([f0ccc0a](https://github.com/equinor/mercury/commit/f0ccc0a30de8add65661b7da5bcc7e722cd8334c))


### Styles

- run biome on entire project ([2701e25](https://github.com/equinor/mercury/commit/2701e2502fb47227c00fa94a86d50da52d249735))


### Miscellaneous Chores

- Add to field validator ([f0898a9](https://github.com/equinor/mercury/commit/f0898a9f1acf0615e20e430010b43e0fcf192be6))
- add copilot instructions ([28697f8](https://github.com/equinor/mercury/commit/28697f8c48b1e90705844067280411f23db326d3))
- add devcontainer ([34ca743](https://github.com/equinor/mercury/commit/34ca7436d3f7e1fad071d8204eec519ec7db0063))
- add mise ([a1653dc](https://github.com/equinor/mercury/commit/a1653dc04bd66867c79d7684bc67136d47fc20a8))
- add mkdocs as dev dependency ([50a2237](https://github.com/equinor/mercury/commit/50a223777164027b697c459aaa54b624134b2f9b))
- add ops conventional commit keyword ([a1e5010](https://github.com/equinor/mercury/commit/a1e50108b0792646171688b87bbf37d64835af50))
- **api:** expand ruff rules for stricter linting ([59f27f4](https://github.com/equinor/mercury/commit/59f27f4ac2a08a068770e7f449accd4137079de3))
- clean up Docker config ([6d63f81](https://github.com/equinor/mercury/commit/6d63f8127ff7023bda4c6c8f5c9386d2e3bc7223))
- **deps-dev:** bump @biomejs/biome in /web in the front-end group ([6d45c2f](https://github.com/equinor/mercury/commit/6d45c2f8e03adffec88f902c32da9c581e5319c9))
- **deps-dev:** bump jsdom from 27.4.0 to 28.1.0 in /web ([4e626df](https://github.com/equinor/mercury/commit/4e626dfcd887f6a70579c43ee3aa87e9826393c9))
- **deps:** bump axios from 1.13.4 to 1.13.5 in /web ([f67b0b4](https://github.com/equinor/mercury/commit/f67b0b47b658916ebbcdcebe3052c0fa811cfa93))
- **deps:** bump cachetools from 6.2.6 to 7.0.1 in /api ([ac3694f](https://github.com/equinor/mercury/commit/ac3694f27b979897d853803fb4ecd4d3b3e66024))
- **deps:** bump cachetools in /api in the back-end group ([6a7f6b6](https://github.com/equinor/mercury/commit/6a7f6b6b56acad3285ada9917ba112d5132e75c1))
- **deps:** bump cryptography from 46.0.4 to 46.0.5 in /api ([09a2cfa](https://github.com/equinor/mercury/commit/09a2cfa1c196b80cb5a718d8d9f26f8c7a1ef94a))
- **deps:** bump node from 22-alpine to 25-alpine in /web ([36243be](https://github.com/equinor/mercury/commit/36243be0321a194ca9c00a6d1ad676642834da5d))
- **deps:** bump rollup from 4.57.1 to 4.59.0 in /web ([420af9a](https://github.com/equinor/mercury/commit/420af9a7205164c77ed7d24c20890279fb268889))
- **deps:** bump the back-end group in /api with 8 updates ([b22ed20](https://github.com/equinor/mercury/commit/b22ed20cafb255f3514762142ed131011401e8d8))
- **deps:** bump the dockerfile group across 2 directories with 2 updates ([4d6f2e5](https://github.com/equinor/mercury/commit/4d6f2e57afb743cfe3f6e7e673025836d0656f93))
- **deps:** bump the front-end group in /web with 12 updates ([e920625](https://github.com/equinor/mercury/commit/e9206252bc90f5145e39f04c0eb8273a484b5be4))
- fix alpine image for reproducability ([e74ee34](https://github.com/equinor/mercury/commit/e74ee3426b053d34051053273ac2ffdc6c07748d))
- fix repo configs and improve .gitignore ([c1a8c87](https://github.com/equinor/mercury/commit/c1a8c87dea1f790e386c47dde7bd27fa500e23c8))
- release 1.8.1 ([a91feef](https://github.com/equinor/mercury/commit/a91feef9477790a69723b4face687e83514e30db))
- remove dead code and unused exports ([673d36c](https://github.com/equinor/mercury/commit/673d36cb0188e278ee9bea3b23596974cb4e4442))
- remove stale [@types](https://github.com/types) packages and use vitest/globals types ([fae3324](https://github.com/equinor/mercury/commit/fae332458387a8faf4794f32356e91d45f7e9e92))
- update api dependencies ([4245227](https://github.com/equinor/mercury/commit/42452275fc304f86beec4ed35434de86bebad91a))
- use correct ruff code ([f2297d8](https://github.com/equinor/mercury/commit/f2297d849210e3ae4f08109fc49cd111055efe55))


### Code Refactoring

- fix components typing error ([fb054f9](https://github.com/equinor/mercury/commit/fb054f9bb72d38b5ab0f0baeffc290c475dca16f))
- make ErrorState component ([de217db](https://github.com/equinor/mercury/commit/de217dbbe02d4e7c4d7f7fcb24fbcf6e67525d57))
- make features consistent ([bfa15af](https://github.com/equinor/mercury/commit/bfa15af2bfc3da4d4fb1ec4fae094ef7533f9c30))
- migrate API client from openapi-typescript-codegen to Kubb ([a59e2c8](https://github.com/equinor/mercury/commit/a59e2c8e3efeee645e5a5d8054916705ee6f0579))
- move base model wrapper ([94d15e3](https://github.com/equinor/mercury/commit/94d15e3d0593c759ff8e68eb6ff269bf5d37a7be))
- move metrics to common ([5a96ab0](https://github.com/equinor/mercury/commit/5a96ab0917e63cc5d813fef767cdd211bfd3e45f))
- nginx config ([f8dd7b2](https://github.com/equinor/mercury/commit/f8dd7b2c77664c266afd6f2cd568241b6c7232b8))
- rename applicationInsight.js to .ts ([ee8ea02](https://github.com/equinor/mercury/commit/ee8ea0285e762455e579536e82c7e8cb1fee71f3))
- rename strict model file ([0c3fc02](https://github.com/equinor/mercury/commit/0c3fc02caa18c57022b7dad909f7a8b629b57edd))
- simplify API client generation ([3849130](https://github.com/equinor/mercury/commit/3849130203ca84149c983feb9ce728c6e9432cc3))
- use BaseModelWrapper ([a5d4e5f](https://github.com/equinor/mercury/commit/a5d4e5fe905b8afc34522e8d6d518fe918e60ce3))
- use staticClass for Kubb service generation ([50a8789](https://github.com/equinor/mercury/commit/50a8789a0f1f57252effb4ae9408c305971d2624))


### Build System

- **api:** clean up unused and misplaced dependencies ([f27f72b](https://github.com/equinor/mercury/commit/f27f72b9bb83104f1dfe9d6a9a1360e99b5b30ce))
- Bump to current lts ([0a876a3](https://github.com/equinor/mercury/commit/0a876a3d101e0093556a5e4edb50d2381ebb5ced))
- Stay on python 3.13 ([ef67b3d](https://github.com/equinor/mercury/commit/ef67b3dbab9c80d7efd504f2e0b75c24eaab8614))
- update bicep and bicep readme ([9c6e75f](https://github.com/equinor/mercury/commit/9c6e75f5b405d0ca2c2f09dc2268108f06cd4636))


### Continuous Integration

- Bump pre-commit hooks ([cf95f6d](https://github.com/equinor/mercury/commit/cf95f6dd421e8c60fe64549ccd406a234ac9fcf6))
- disable docker build summary for tests build ([486cc6a](https://github.com/equinor/mercury/commit/486cc6a8bba310353dfc6eb61dc1f77c2c8e6c71))
- remove registry env variable ([2a029ee](https://github.com/equinor/mercury/commit/2a029ee3f558f76fd34f5da55dbfee9005287248))
- run tests with mise ([49b190c](https://github.com/equinor/mercury/commit/49b190c8c7c4815e27bf65d46a961ddf9a39dfb7))
- update codeowners to Team Hermes ([83e7e3d](https://github.com/equinor/mercury/commit/83e7e3dda2ce3faf3a6a34647aac536eb39ad9e0))
- use docker action to build and push ([3af8b50](https://github.com/equinor/mercury/commit/3af8b5046a58086bc7edd9b561cc884705e81cf6))
- use docker login action ([a25e29b](https://github.com/equinor/mercury/commit/a25e29bb4320ee51f268c9ecbfa9a606c21030d2))
- Use GitHub app for PAT generation ([8fcac94](https://github.com/equinor/mercury/commit/8fcac9463ef158eaf66c89d5912d543bd84fb13b))
- use matrix strategy for lints ([c69e522](https://github.com/equinor/mercury/commit/c69e5221837d9ea765771ed60856c51f360eed54))
- use mise to lint ([8626663](https://github.com/equinor/mercury/commit/86266638a4fe501f7151e1e1bd6b5643b9042c41))
- use repo variable for libhg version ([9b5f25b](https://github.com/equinor/mercury/commit/9b5f25bb62985f23a9cb116425fb3593115a346d))

## [1.1.8](https://github.com/equinor/mercury/compare/v1.1.7...v1.1.8) (2026-02-04)

### Continuous Integration

- update release workflows ([9125e43](https://github.com/equinor/mercury/commit/9125e43f91f89442e8f30713b3e3c4f634cc70f7))

## [1.1.7](https://github.com/equinor/mercury/compare/v1.1.6...v1.1.7) (2026-02-04)

### Miscellaneous Chores

- correct casing ([ea422bf](https://github.com/equinor/mercury/commit/ea422bf06b9faf6d147a1a58751d2682068ecd75))
- lock python to version 3.10 ([0ff4d5b](https://github.com/equinor/mercury/commit/0ff4d5b8c3045af27ed628d95924227dfca1aebd))
- make release-please update versions ([099bc63](https://github.com/equinor/mercury/commit/099bc6390da1c5bf9c648e28ff1e3dc561aa5979))
- mypy error ([b2a0b6f](https://github.com/equinor/mercury/commit/b2a0b6fdf11f41ed78f93d11d2ac851c6453164f))
- refactor mock authentication ([9037424](https://github.com/equinor/mercury/commit/903742420b78af9b09592343f4e1f74b38aedd33))
- run prek ([65f4e7d](https://github.com/equinor/mercury/commit/65f4e7dfe7e8540b85eb55d5849b090bb38f8df0))
- update api dependencies ([6f07dbf](https://github.com/equinor/mercury/commit/6f07dbfdeff1ab964bd86b66eae9ae8c87cd066e))
- update api dependencies ([ca4fab5](https://github.com/equinor/mercury/commit/ca4fab58381ff32aea8d62d186bfc9e531e8bd92))
- update dependencies ([5c18fe7](https://github.com/equinor/mercury/commit/5c18fe7315c74cd8630726fb675e88c8e5885ce7))
- update docs ([efd8549](https://github.com/equinor/mercury/commit/efd85496da91c0e5dc1804074730baf316350948))
- update to python 3.13 ([f121d5e](https://github.com/equinor/mercury/commit/f121d5ef646a081069b122d0d91e9a808e8b8e4a))
- update web dependencies ([c1df82b](https://github.com/equinor/mercury/commit/c1df82b19866829ada2bd3ad6203235182267891))
- update web dependencies ([53440df](https://github.com/equinor/mercury/commit/53440df305a91b6e6ae2da0d90cb45d072d3182e))
- upgrade biome ([0da0144](https://github.com/equinor/mercury/commit/0da01446ebf3ac0f0db04364dc4a1d1f367ceb2c))
- upgrade pre commit hooks ([918d159](https://github.com/equinor/mercury/commit/918d1590a4060272c4637506dfc9a645051f71e5))


### Code Refactoring

- add cli ([d3e43f1](https://github.com/equinor/mercury/commit/d3e43f14e22ef4d7760417f29c3945530df2f72e))
- add environment enum ([5d49433](https://github.com/equinor/mercury/commit/5d49433c5a34a0ea1a5dda0881ef692cf2bf43a7))
- add local logger middleware ([3884f71](https://github.com/equinor/mercury/commit/3884f71b842720f93fd7f33e9643410ce14ff0c6))
- adjust local telemetry setting ([fb15dbc](https://github.com/equinor/mercury/commit/fb15dbc6bfe8ff191445c0a0e4d12f018c22c965))
- authentication exception logic ([8244590](https://github.com/equinor/mercury/commit/8244590b16c1cd7c9d3d952a04e90ae7870873c9))
- change from poetry to uv ([629fd08](https://github.com/equinor/mercury/commit/629fd087ff2822816c1993b73fb83f6c8eb3b699))
- download libhg asset from repo ([9d8c3b3](https://github.com/equinor/mercury/commit/9d8c3b324a4716637bd3f9b37ace0955b0515603))
- make AppBar feature from Header ([802a692](https://github.com/equinor/mercury/commit/802a6924e3549ce99b57437a3407524de9cba1e0))
- make applicationinsight con string secret ([8374c78](https://github.com/equinor/mercury/commit/8374c782e67c5cb8bb2b68151bd8d2bf60e30f7c))
- move components into components ([43b60d9](https://github.com/equinor/mercury/commit/43b60d9e22c87e0efc79bc3d81af456f67ecb054))
- move tests out of src ([02cfb56](https://github.com/equinor/mercury/commit/02cfb5603a34d682c749f9c5b517045893332521))
- reorder files ([97a756d](https://github.com/equinor/mercury/commit/97a756dc71d5f53114667e55cd452f95e4fe2da5))
- use vite ([b606f2d](https://github.com/equinor/mercury/commit/b606f2d0205b601c9aba6145c751c19653f88539))
- uvicorn log config ([e5c8efa](https://github.com/equinor/mercury/commit/e5c8efa4b4012da5beb946cd23bfce359e1d78eb))


### Tests

- change pytest collection marker ([7497457](https://github.com/equinor/mercury/commit/7497457466dfb80fedb93cdfc16302364d593f04))
- fix broken front end test ([b6cfe8f](https://github.com/equinor/mercury/commit/b6cfe8f0f71fc2d6ac0d6781b2002e50550879bc))
- use conftest for mocking ([1b7b6f4](https://github.com/equinor/mercury/commit/1b7b6f4e12513fa2c08e057941e30ac473fed176))


### Continuous Integration

- add libhg repository deploy key secret to release ([fc5ddb1](https://github.com/equinor/mercury/commit/fc5ddb1106537272192619af285943e3ed8f40a4))
- add mypy to linting ([317008a](https://github.com/equinor/mercury/commit/317008a40a4854d746c4c5887c74028cc185cee4))
- add typescript type generation to pre-commit ([c10e063](https://github.com/equinor/mercury/commit/c10e06326c321a1c7aadb8c5ea74b8c9460c754b))
- enable release please PAT ([c4cfc46](https://github.com/equinor/mercury/commit/c4cfc460bf5481e1a02511d3f69280a23f57db95))
- fix broken regex ([26a1db7](https://github.com/equinor/mercury/commit/26a1db7853391b9dfedf9db912671b9945f2c19e))
- fix broken release workflow ([43b23c0](https://github.com/equinor/mercury/commit/43b23c015076231f7fd89806d5bca27263346368))
- fix incorrect input name ([a8a03e7](https://github.com/equinor/mercury/commit/a8a03e76bbc006b15c3da2f20571632a2db8f921))
- make docker compose override use amd64 ([efca6a7](https://github.com/equinor/mercury/commit/efca6a760ba31c3b915f85c478dfa0b06530feff))
- no auto deploy for prod environment ([0f4cf8a](https://github.com/equinor/mercury/commit/0f4cf8a97f95bedcdbe8b526e575f4996c56cfca))
- release please config and workflow ([1a823ad](https://github.com/equinor/mercury/commit/1a823ad8f66d3524a4742a0e2b969407d92e90ae))
- remove duplicated workflows ([515b57a](https://github.com/equinor/mercury/commit/515b57afdb1686aabbc3d803a1085813dba9acf9))
- switch back to old PAT ([625c5db](https://github.com/equinor/mercury/commit/625c5db96fc1208eb42b646f5ed9b7f3c8b6722b))
- update actions ([e4389be](https://github.com/equinor/mercury/commit/e4389beebe0d76952b525b73be0ff1e8092d1a17))
- update dependabot config ([05eedb4](https://github.com/equinor/mercury/commit/05eedb4e0ad8e2c340706b9d74971ea6954a6693))
- update dependabot settings ([1d64e66](https://github.com/equinor/mercury/commit/1d64e6661255c041ece3d558aecefc081fc58d81))
- update deploy.yaml workflow ([af1e10a](https://github.com/equinor/mercury/commit/af1e10a41566e0f5396d9d0fd05d6684ffebbe4c))
- update oauth to v2 ([8d2d7be](https://github.com/equinor/mercury/commit/8d2d7bee218bd64f877f01b7683c2461ea65015c))
- update pre-commit hooks ([af3d20c](https://github.com/equinor/mercury/commit/af3d20c50c81464a12d2e88170e0b5426ce03f0f))
- update publish.yaml workflow ([551b646](https://github.com/equinor/mercury/commit/551b64676719998b83d3e4cc8c10e6fcdb403799))
- update radixconfig ghcr config ([3ce1228](https://github.com/equinor/mercury/commit/3ce1228a37db948ed2f219861d0f02a1507af114))
- update release workflow ([29fe03b](https://github.com/equinor/mercury/commit/29fe03b288e50c3ba501371e39ce9a2808aa8be2))
- update tests.yaml workflow ([8151724](https://github.com/equinor/mercury/commit/81517249931c4d62c5e5d3a1055b54b038ebcdd8))
- upgrade release-please action ([93742e3](https://github.com/equinor/mercury/commit/93742e39b4e8340ca807ecbf16f73eaa11a6133b))
- use docker secrets for libhg repository deploy key ([65752bd](https://github.com/equinor/mercury/commit/65752bd2229b15ea60a69ca94ad9b2bae236ec96))
- use exec when running app ([ab5e4ad](https://github.com/equinor/mercury/commit/ab5e4ad0f5f45cd319a6565c6064ce85e4ee9094))
- use non deprecated release please ([1c79649](https://github.com/equinor/mercury/commit/1c79649cc5fafdfe5b080245a660416e060094d1))
- use prek instead of pre-commit ([22baa7a](https://github.com/equinor/mercury/commit/22baa7ae0873d6df49a4643920fd5ca606652e16))
- use uv venv in docker ([6bbbd8a](https://github.com/equinor/mercury/commit/6bbbd8a301641bfcea015e57cdf02ad0af7838e2))

## [1.1.6](https://github.com/equinor/mercury/compare/v1.1.5...v1.1.6) (2025-02-28)

### Bug Fixes

- reduce the number of worker connections ([617c052](https://github.com/equinor/mercury/commit/617c052339c682c453da4d4699e5d2697bd03d49))

## [1.1.5](https://github.com/equinor/mercury/compare/v1.1.4...v1.1.5) (2025-02-28)

### Bug Fixes

- bump pydantic and fastapi ([3a40678](https://github.com/equinor/mercury/commit/3a4067864e495e843ff9499362454c0a676d2a4c))
- install poetry without dev ([ea96db6](https://github.com/equinor/mercury/commit/ea96db63b6acf6dfbe2b0d1e6cb3820733bf59eb))
- poetry lock ([3a40678](https://github.com/equinor/mercury/commit/3a4067864e495e843ff9499362454c0a676d2a4c))
- pre-commit ([3a40678](https://github.com/equinor/mercury/commit/3a4067864e495e843ff9499362454c0a676d2a4c))
- replace opencensus and export telemetry with exception handling ([3a40678](https://github.com/equinor/mercury/commit/3a4067864e495e843ff9499362454c0a676d2a4c))
- tet ([3a40678](https://github.com/equinor/mercury/commit/3a4067864e495e843ff9499362454c0a676d2a4c))


### Miscellaneous Chores

- bump GH action versions ([dfc37cc](https://github.com/equinor/mercury/commit/dfc37cc0f37c62097353a28a121a3b66a2be6b4c))
- **deps:** bump numpy from 1.26.4 to 2.2.3 in /api ([7fa9bb1](https://github.com/equinor/mercury/commit/7fa9bb12acc966d85b18bb215dd68089ecb7a8da))
- **deps:** bump the front-end group in /web with 14 updates ([3330e0e](https://github.com/equinor/mercury/commit/3330e0e0d52967c145c241735d128fce42b62125))
- poetry 2.0 support ([0cc5f33](https://github.com/equinor/mercury/commit/0cc5f33164272c610fb2c7c19be6d085a60754b2))


### Continuous Integration

- add federated credentials for radix deploy ([cb14006](https://github.com/equinor/mercury/commit/cb14006432c91db78e8557ef3db8785c14e85499))
- added dependabot for github actions and docker ([430d860](https://github.com/equinor/mercury/commit/430d860d93b3a1786bb77278427f913fd9dcb99a))
- run workflow on release please pr updated ([4e60171](https://github.com/equinor/mercury/commit/4e6017179a953f4919dceb65b49592294bc2f5e7))
- substitute deprecated ifort compiler with ifx ([1476666](https://github.com/equinor/mercury/commit/14766666ceedf92f0434ca3a2dd70d5df940c78d))
- update to new docker compose syntax ([fc8128a](https://github.com/equinor/mercury/commit/fc8128a36f1e859f0eab4d104304534e7a5480bd))

## [1.1.4](https://github.com/equinor/mercury/compare/v1.1.3...v1.1.4) (2024-06-24)

### Bug Fixes

- typescript errors with eds ([48d4e18](https://github.com/equinor/mercury/commit/48d4e18e156c855a5bf33eec51d0b55aaf114559))


### Miscellaneous Chores

- **deps:** bump azure-identity from 1.16.0 to 1.16.1 in /api ([43bb1f5](https://github.com/equinor/mercury/commit/43bb1f5a923b85fe6bc80636fc1a08f0ee9434cb))
- **deps:** bump braces from 3.0.2 to 3.0.3 in /web ([47882c7](https://github.com/equinor/mercury/commit/47882c7d8d00d846b5232c0f92135f0993801874))
- **deps:** bump urllib3 from 2.2.1 to 2.2.2 in /api ([34d141c](https://github.com/equinor/mercury/commit/34d141c2119e3f3cf5abf6d4babecfcd91b396b5))
- **deps:** bump ws from 7.5.9 to 7.5.10 in /web ([0704882](https://github.com/equinor/mercury/commit/070488274c4cef43238e2405d0e984b2ba6cf1c7))

## [1.1.3](https://github.com/equinor/mercury/compare/v1.1.2...v1.1.3) (2024-06-06)

### Miscellaneous Chores

- bump dependencies ([29604f7](https://github.com/equinor/mercury/commit/29604f7feb938cce0471fad1cb45a9d0772d394b))
- **deps-dev:** bump httpx ([fcd56fd](https://github.com/equinor/mercury/commit/fcd56fd221ad36d67d53a6fc36361263040f9c41))
- **deps-dev:** bump pytest from 7.4.4 to 8.2.2 in /api ([a45fd9e](https://github.com/equinor/mercury/commit/a45fd9e9da961b561a302dfa918a4b5086a79219))
- **deps:** bump cryptography from 42.0.2 to 42.0.4 in /api ([3daa50d](https://github.com/equinor/mercury/commit/3daa50d69cbec2aac0e3560bc4c195b3af5ca501))

## [1.1.2](https://github.com/equinor/mercury/compare/v1.1.1...v1.1.2) (2024-02-12)

### Miscellaneous Chores

- bump deps ([17bbdc8](https://github.com/equinor/mercury/commit/17bbdc84ec8b4a75a5bb2ea9ddb2cc004cb60afd))
- **deps:** bump the back-end group in /api with 2 updates ([21c9402](https://github.com/equinor/mercury/commit/21c9402f8a5adb0dc6f258202a4552e4d650645d))


### Continuous Integration

- replace multiple tools with ruff ([cb30eb6](https://github.com/equinor/mercury/commit/cb30eb6a5c1b453b8cb5817160153b3919f983c4))

## [1.1.1](https://github.com/equinor/mercury/compare/v1.1.0...v1.1.1) (2023-11-30)

### Miscellaneous Chores

- **deps:** bump cryptography from 41.0.5 to 41.0.6 in /api ([608f380](https://github.com/equinor/mercury/commit/608f38068f1a778e9fa3062f0463bea2c06ccad5))
- linting, formatting and import sorting ([8499fa5](https://github.com/equinor/mercury/commit/8499fa5b4f54853a7b9b997dcd625d98ae1e4413))


### Code Refactoring

- add SECURITY.md ([adbf01a](https://github.com/equinor/mercury/commit/adbf01adaeda468ee64f66d2bb17cfa26f926e14))
- make license markdown ([19f1402](https://github.com/equinor/mercury/commit/19f140237d8a7e3b9205e186bc14383fafec70c6))


### Build System

- rebuild yarn.lock ([85d78ec](https://github.com/equinor/mercury/commit/85d78ec481c1bbd61b405f852ed8a100d2d12940))


### Continuous Integration

- switch to biome ([ffbff48](https://github.com/equinor/mercury/commit/ffbff484be057794ca5f983a9616de699dbf8959))
- use pre-commit action ([b8e3fc5](https://github.com/equinor/mercury/commit/b8e3fc593c075e441e9a3cea95b319d42d69922b))

## [1.1.0](https://github.com/equinor/mercury/compare/v1.0.1...v1.1.0) (2023-11-17)

### Features

- make help popover open on load ([b3ae175](https://github.com/equinor/mercury/commit/b3ae175a48091b70415049d788788c8b6081ef3b))


### Bug Fixes

- **eslint:** add appinsight as dependency ([0226292](https://github.com/equinor/mercury/commit/0226292b51d524fb26489dc9302e8ed3b77b50be))


### Miscellaneous Chores

- add timeout to get requests ([4b2e316](https://github.com/equinor/mercury/commit/4b2e31677affcf47e14cac6197efa3330c6be1af))
- eslint disable line ([13b9aa1](https://github.com/equinor/mercury/commit/13b9aa16453f6638356a07e9660d12d24da73c19))
- remove unsued MongoDB config vars ([6633bfb](https://github.com/equinor/mercury/commit/6633bfb90d0d4c0d889d2e4ffebca8e97cfdcfd0))
- update api dependencies ([c0f17b9](https://github.com/equinor/mercury/commit/c0f17b96d273d649aea3cbb270fcc30e20ffaec7))
- update CODEOWNERS ([2a21603](https://github.com/equinor/mercury/commit/2a2160371cb914dbb66080f57f5371e7cf843fee))
- update web dependencies ([8ae1503](https://github.com/equinor/mercury/commit/8ae15038afd28a2d6fab43034b3bf953c5736aea))


### Code Refactoring

- remove nested ternaries ([da696ca](https://github.com/equinor/mercury/commit/da696ca325c82b7fe3062436e0671fceeee4a0c2))


### Continuous Integration

- adjust eslint pre-commit settings ([f1ab8b7](https://github.com/equinor/mercury/commit/f1ab8b73b6f31a0db6070b0e376d62c3a5cbb859))
- change group-&gt;groups ([b9c634c](https://github.com/equinor/mercury/commit/b9c634c715638237feff73ee3b2c7e679e6acad1))

## [1.0.1](https://github.com/equinor/mercury/compare/v1.0.0...v1.0.1) (2023-11-10)

### Miscellaneous Chores

- **deps:** bump fastapi from 0.99.1 to 0.103.1 in /api ([4abd8bb](https://github.com/equinor/mercury/commit/4abd8bb5f9bc998730ca3194cae8416264f2d621))
- remove yarn pnp ([804610a](https://github.com/equinor/mercury/commit/804610aca54cc7e39e2f2ab5ac8ac1240587a604))
- upgrade web dependencies ([bf978c0](https://github.com/equinor/mercury/commit/bf978c07114d7b432ac5cb2fdc86170d8bf2695a))


### Build System

- bump insecure dependencies ([17395f0](https://github.com/equinor/mercury/commit/17395f02d1be1a465393fbe4fca0936c3da19c0d))
- lock pydantic to &gt;v2 ([09b260c](https://github.com/equinor/mercury/commit/09b260ccc262ab569b4b1806aad77788b6667b43))
- update privateImageHub config ([76114fb](https://github.com/equinor/mercury/commit/76114fbbec1fcb2a156c84f4eedcbe84c51f925a))


### Continuous Integration

- unlock release-please version ([e9596fd](https://github.com/equinor/mercury/commit/e9596fd2834f6e1782d7d826bffcb99b0d259cac))

## [1.0.0](https://github.com/equinor/mercury/compare/v0.6.0...v1.0.0) (2023-09-05)

### Bug Fixes

- bug with components having zero value ([0a27ef6](https://github.com/equinor/mercury/commit/0a27ef6f99a09d98a385b8d9fe9720f4f285efaf))
- remove wrongly commited files ([1efe71e](https://github.com/equinor/mercury/commit/1efe71eafac12b56fd5bd1f8f4dce8efda6ca961))


### Documentation

- add a minimal runbook ([7d49b75](https://github.com/equinor/mercury/commit/7d49b755d263f52a4918d26483f26e7eb589d2f3))
- add info about pgp error ([a5062ae](https://github.com/equinor/mercury/commit/a5062ae3b7612cf7d3c32100844336ef515bd7e4))


### Miscellaneous Chores

- add yarn upgrade script ([54f8901](https://github.com/equinor/mercury/commit/54f89011c873d02cfd46f69325fd838f6a92000f))
- bump dependencies in api and web ([dca3297](https://github.com/equinor/mercury/commit/dca329770b3dbd46c67a6409390461f97e7673b2))
- bump remaining packages ([faf3ccb](https://github.com/equinor/mercury/commit/faf3ccb2bdf5f026aab445b28d9ff4a1fd57bfa2))
- **deps:** bump cryptography from 39.0.0 to 39.0.1 in /api ([1638116](https://github.com/equinor/mercury/commit/16381164d0816c6e3864e0d759ea69e5eae45ac0))
- update api dependencies ([a3e6144](https://github.com/equinor/mercury/commit/a3e614485658d6f6bc45755b420cb79871279c34))
- update link to eds fonts ([3a9e3c6](https://github.com/equinor/mercury/commit/3a9e3c6da283a1c0c3bd0036d97ac9b88c386911))
- update web dependencies ([75f64dd](https://github.com/equinor/mercury/commit/75f64dd1af3d5870637073503736867af476b445))
- update yarn version ([598f393](https://github.com/equinor/mercury/commit/598f3937b1a6482b0572ef48e785d325f22629f1))
- upgrade api dependencies ([c373ddb](https://github.com/equinor/mercury/commit/c373ddb53031c393867077384d518350a5478b06))


### Tests

- add test for component composition with zero value ([2643d3a](https://github.com/equinor/mercury/commit/2643d3a804a05ffc14cab617749e97a32d3dcbe4))


### Build System

- Update api dependencies ([414aede](https://github.com/equinor/mercury/commit/414aedeab58a05566bf035fd3bc41fe1645bb5c3))
- Update web dependencies ([e6b73f6](https://github.com/equinor/mercury/commit/e6b73f6afc5693cf403c1241c5ae7905a8913aab))


### Continuous Integration

- add dependency groups to dependabot ([aadafb8](https://github.com/equinor/mercury/commit/aadafb8f9a7348dc6c1e700763d96ff8ac36af65))
- add release-please to workflow ([4e08c68](https://github.com/equinor/mercury/commit/4e08c68e4a89de0ca253d6148a54ad88db739606))
- fix eslint failure ([7086c50](https://github.com/equinor/mercury/commit/7086c50ce498c107ff22df48ecf8c5b71bf40032))
