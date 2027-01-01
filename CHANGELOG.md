# Changelog

## [0.3.0](https://github.com/yoramdelangen/lirox-notes/compare/v0.2.0...v0.3.0) (2026-12-06)


### Features

* **ci:** allow manual dispatch to rerun release ([2e8ed1c](https://github.com/yoramdelangen/lirox-notes/commit/2e8ed1c4c239b27454b411e551497cc7254b7b29))

## [0.2.0](https://github.com/yoramdelangen/lirox-notes/compare/v0.1.1...v0.2.0) (2026-11-19)


### Features

* **app:** create notes from the file tree ([#25](https://github.com/yoramdelangen/lirox-notes/issues/25)) ([69eb4e9](https://github.com/yoramdelangen/lirox-notes/commit/69eb4e9a8e2e9ccd8fc5f9a1d6e1c8c2ee1f4d51))
* **desktop:** macOS desktop app ([#26](https://github.com/yoramdelangen/lirox-notes/issues/26)) ([d68c6ea](https://github.com/yoramdelangen/lirox-notes/commit/d68c6ea8a4626b5f080fe6c883b82154cc97d21d))
* **editor:** start the cursor after the first line's heading marker ([d9a7074](https://github.com/yoramdelangen/lirox-notes/commit/d9a7074fd2344b04750b8fa52dd3ce209e583953))


### Bug Fixes

* **deps:** update libz-sys to address heap overflow advisory ([#27](https://github.com/yoramdelangen/lirox-notes/issues/27)) ([8fdef98](https://github.com/yoramdelangen/lirox-notes/commit/8fdef98af5d967f9cce53a28a628694904b93cf1))

## [0.1.1](https://github.com/yoramdelangen/lirox-notes/compare/v0.1.0...v0.1.1) (2026-11-02)


### Bug Fixes

* include the domain step's gap utility in the compiled CSS ([e969a7c](https://github.com/yoramdelangen/lirox-notes/commit/e969a7c59c68537079c5d5773c53dad6bccc24de))

## [0.1.0](https://github.com/yoramdelangen/lirox-notes/compare/v0.1.0...v0.1.0) (2026-11-02)


### Features

* add application reducer and defaults ([79fb4ea](https://github.com/yoramdelangen/lirox-notes/commit/79fb4ea2068c9375776d8cdf938cdb3ca01705b6))
* add authoritative onboarding bootstrap ([d8847a8](https://github.com/yoramdelangen/lirox-notes/commit/d8847a820be91f547cb2176ffbb80baead9da60c))
* add modal input resolver ([6d0f679](https://github.com/yoramdelangen/lirox-notes/commit/6d0f6793a39c135b654d5f800d2cb3b38d4d12fb))
* add passkey auth state model ([eddb850](https://github.com/yoramdelangen/lirox-notes/commit/eddb85056e230709ff7d832cf3533250b6b5b102))
* add passkey registration and login ([dfbc7da](https://github.com/yoramdelangen/lirox-notes/commit/dfbc7daf916dd8cabbf0a6ea0eaddf347864b0c3))
* add portable workspace surfaces ([e3149f0](https://github.com/yoramdelangen/lirox-notes/commit/e3149f0e32bb882688679e2cfccec27960492e92))
* add semantic command model ([cc1ed40](https://github.com/yoramdelangen/lirox-notes/commit/cc1ed408509d8a2e0afe635848a5548cca8ee34d))
* ask for passkey domains during onboarding ([#11](https://github.com/yoramdelangen/lirox-notes/issues/11)) ([5f4b0a8](https://github.com/yoramdelangen/lirox-notes/commit/5f4b0a8b54ad61f06d30a85dbff0f8693e82ec0d))
* configuration in .config/lirox/config.toml ([fa16ef2](https://github.com/yoramdelangen/lirox-notes/commit/fa16ef2bed054c5be16608212625bc0f54bd2139))
* connect centralized keyboard pipeline ([4878980](https://github.com/yoramdelangen/lirox-notes/commit/48789803e198deb02762496ad61c3b68b9833103))
* distroless static container image ([71d1b81](https://github.com/yoramdelangen/lirox-notes/commit/71d1b818fba84c99530a55bbf6f744f736630994))
* gate workbench behind passkey onboarding ([f1e2548](https://github.com/yoramdelangen/lirox-notes/commit/f1e25480b54e530cd7de4ba0026e73a36a8a397b))
* git credential and host-key policy ([39d9d43](https://github.com/yoramdelangen/lirox-notes/commit/39d9d434895aecab9a8da5d41f42dcb7273cb94b))
* in-process git network operations; drop git CLI ([67eeed3](https://github.com/yoramdelangen/lirox-notes/commit/67eeed384347029372f51db51ac3bcad192fdfee))
* make proper design ([9d23590](https://github.com/yoramdelangen/lirox-notes/commit/9d235905f019d54b112d83d837325742d041ff00))
* render keyboard-first workbench ([da872c7](https://github.com/yoramdelangen/lirox-notes/commit/da872c7edf9a91328328e6454fb45330fd779c31))


### Bug Fixes

* address task 7 review findings ([2cdc4b3](https://github.com/yoramdelangen/lirox-notes/commit/2cdc4b373139fd7400134491b55416f43f4b580d))
* allow passkeys on localhost in development ([acc48bf](https://github.com/yoramdelangen/lirox-notes/commit/acc48bf46bc7f2efe258bad0f8527b8a18ec1fdc))
* clarify input resolution edge cases ([3b97df6](https://github.com/yoramdelangen/lirox-notes/commit/3b97df6448b1d1b26323e4dd1410ec62ebd1d576))
* close final architectural review gaps ([4af62fe](https://github.com/yoramdelangen/lirox-notes/commit/4af62fe5d01509d8b1fe7ae741d9e0a60d146eb9))
* close onboarding auth verification gaps ([84f1e03](https://github.com/yoramdelangen/lirox-notes/commit/84f1e03289d7ae48405cb3f53932321e17ac1b96))
* close onboarding fallback gaps ([5d2f226](https://github.com/yoramdelangen/lirox-notes/commit/5d2f226da4521650c9ce6947d943095d114b0fed))
* close passkey auth review gaps ([08c2ca0](https://github.com/yoramdelangen/lirox-notes/commit/08c2ca017a1ddaac3377a2d70c252195f27df785))
* complete fresh install auth flow ([cdae3ce](https://github.com/yoramdelangen/lirox-notes/commit/cdae3ce0b192405ca5bfe23d67d5fa70bdf0636c))
* complete onboarding auth effect flow ([cff41d9](https://github.com/yoramdelangen/lirox-notes/commit/cff41d9f7e7556b4cb109a35e6fd25b7698cd4cc))
* correct the connect screen's Git credentials copy ([930a4c8](https://github.com/yoramdelangen/lirox-notes/commit/930a4c807dd18e51b1f382270e403ecfe8d7ed6b))
* default the image's passkey origin to http://localhost:8080 ([9575cb3](https://github.com/yoramdelangen/lirox-notes/commit/9575cb374405390ef256de04365628087e547fdc))
* **deps:** update rustls, rustls-webpki and webpki-roots ([80c877f](https://github.com/yoramdelangen/lirox-notes/commit/80c877f82e087016f3f1282dae61e130983fc504))
* functional issues ([583990e](https://github.com/yoramdelangen/lirox-notes/commit/583990e3546d08a05c71d00b92959f4de68f1480))
* harden auth record persistence ([12371e4](https://github.com/yoramdelangen/lirox-notes/commit/12371e458226b0cd4cefc2bc5d02a18e595a5cb3))
* harden file tree reducer behavior ([8d8c34f](https://github.com/yoramdelangen/lirox-notes/commit/8d8c34f235d4688d442c4ddb6775657a312ba7c7))
* honor overlay input and preserve effects ([55cb9e1](https://github.com/yoramdelangen/lirox-notes/commit/55cb9e180a0f4e9c8e84793dcf26772d18ded257))
* integrate workbench with gateway ([df93c7d](https://github.com/yoramdelangen/lirox-notes/commit/df93c7d50d75e93da5b003c3b32244da6846294e))
* make auth effect scheduling reactive ([84e6081](https://github.com/yoramdelangen/lirox-notes/commit/84e608118106a7f0d4991d97ea347ef0a751e3c2))
* make onboarding completion marker authoritative ([02cc5e7](https://github.com/yoramdelangen/lirox-notes/commit/02cc5e753c263317feece0ae4ca31eb2c5b02e28))
* open narrow file tree as modal overlay ([2e86b44](https://github.com/yoramdelangen/lirox-notes/commit/2e86b44716e5fe40710be4590a4f4b424a3b6712))
* preserve app SSR compatibility boundary ([46a5382](https://github.com/yoramdelangen/lirox-notes/commit/46a53829578f2c4141a61ececc4c1c13b215201c))
* preserve onboarding completion on setup retry ([7c9bac6](https://github.com/yoramdelangen/lirox-notes/commit/7c9bac67a3094bfaf84367b83483005ec13fb0c5))
* preserve task 3 auth contracts ([8077db3](https://github.com/yoramdelangen/lirox-notes/commit/8077db3d35832a5bfa2e9b0b03d2fee67354378f))
* release environment branch policy in the release checklist ([9c914d3](https://github.com/yoramdelangen/lirox-notes/commit/9c914d3f64cdcbf68c752ffe058f6c5c5770edae))
* remove dead install form ([680662b](https://github.com/yoramdelangen/lirox-notes/commit/680662b80717a7ec3e6fc3a640c64629f9e6fbbc))
* remove demo workspace fixtures ([899bd36](https://github.com/yoramdelangen/lirox-notes/commit/899bd36189288b964dfcc2fd72e6d772fa8d6e19))
* remove lirox label from onboarding top bar ([1360a75](https://github.com/yoramdelangen/lirox-notes/commit/1360a750d912ae16a2e8e496f96fbed9be0a51c1))
* restore empty workspace selection semantics ([93aa46f](https://github.com/yoramdelangen/lirox-notes/commit/93aa46f6f99ca6fae08a06076bfe3f784d396c6c))
* scope the git token to the URL libgit2 authenticates against ([66f7d5b](https://github.com/yoramdelangen/lirox-notes/commit/66f7d5bdd4af49a508fb7c92ac8b3315d4ceaa70))
* serialize auth persistence updates ([ac64ea5](https://github.com/yoramdelangen/lirox-notes/commit/ac64ea5a3f6b98ec2f0a1cd7bb1bf75b768fa2d6))
* serialize setup marker persistence ([9d0f500](https://github.com/yoramdelangen/lirox-notes/commit/9d0f5005a0d29527cfdd7737c6911fc0692e01a2))
* sidebar stuff ([a9dd7db](https://github.com/yoramdelangen/lirox-notes/commit/a9dd7db152074122c7a2e528a00f460d281511fb))
* stage2 and stage 3, WIP stage 4 ([65706aa](https://github.com/yoramdelangen/lirox-notes/commit/65706aa00a7439e9c0f26bf572f673a4bba8df14))
* treat known_hosts entries of another key type as unknown ([da594bf](https://github.com/yoramdelangen/lirox-notes/commit/da594bfe6322efcf37469bc53945e68b39a6718e))

## Changelog
