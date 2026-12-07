# Changelog

## [2.8.9](https://github.com/JakobMelchard/.github/compare/v2.8.8...v2.8.9) (2026-12-07)


### Bug Fixes

* **deps:** update dependency marked to v18.3.0 ([#301](https://github.com/JakobMelchard/.github/issues/301)) ([952c499](https://github.com/JakobMelchard/.github/commit/952c4995d605bd93e49c73f59323e6f49ddd0d6b))

## [2.8.8](https://github.com/JakobMelchard/.github/compare/v2.8.7...v2.8.8) (2026-12-06)


### Bug Fixes

* **python:** cache uv only on github-hosted runners ([#297](https://github.com/JakobMelchard/.github/issues/297)) ([1988331](https://github.com/JakobMelchard/.github/commit/1988331d566d70c1d1dbe21e4e053a1d36ccad7e))

## [2.8.7](https://github.com/JakobMelchard/.github/compare/v2.8.6...v2.8.7) (2026-12-06)


### Bug Fixes

* **ai-review:** review once with deepseek and a 540s timeout ([#295](https://github.com/JakobMelchard/.github/issues/295)) ([31dfa2b](https://github.com/JakobMelchard/.github/commit/31dfa2b5c642957d9f1230e2a3def5536a7c651c))

## [2.8.6](https://github.com/JakobMelchard/.github/compare/v2.8.5...v2.8.6) (2026-12-04)


### Bug Fixes

* **xcode:** key the changes concurrency group on test-cmd ([#293](https://github.com/JakobMelchard/.github/issues/293)) ([39412d0](https://github.com/JakobMelchard/.github/commit/39412d0523f78b917084f7a4c5cf2b524544c334))

## [2.8.5](https://github.com/JakobMelchard/.github/compare/v2.8.4...v2.8.5) (2026-11-27)


### Bug Fixes

* **deps:** update minor ([#288](https://github.com/JakobMelchard/.github/issues/288)) ([cc9d2ae](https://github.com/JakobMelchard/.github/commit/cc9d2ae84dc828a314fc7bb6688756aec0a61c7f))

## [2.8.4](https://github.com/JakobMelchard/.github/compare/v2.8.3...v2.8.4) (2026-11-21)


### Bug Fixes

* use deepseek flash for pr-agent ([#286](https://github.com/JakobMelchard/.github/issues/286)) ([5a82b6a](https://github.com/JakobMelchard/.github/commit/5a82b6a1371eae9c974898f6d4903716c3a596d7))
* **xcode:** run pr-title on Linux, gate ci on code changes ([#281](https://github.com/JakobMelchard/.github/issues/281)) ([e9ef57d](https://github.com/JakobMelchard/.github/commit/e9ef57d77ebbcdf8dd346062b8c2f569a627eac5))

## [2.8.3](https://github.com/JakobMelchard/.github/compare/v2.8.2...v2.8.3) (2026-11-16)


### Bug Fixes

* **deps:** update dependency marked to v18.1.3 ([#278](https://github.com/JakobMelchard/.github/issues/278)) ([e809f3b](https://github.com/JakobMelchard/.github/commit/e809f3b739bbeb19efa3dd64b946151ae7b76b09))

## [2.8.2](https://github.com/JakobMelchard/.github/compare/v2.8.1...v2.8.2) (2026-11-12)


### Bug Fixes

* **automerge:** skip the run's own check by run id, not caller job name ([#267](https://github.com/JakobMelchard/.github/issues/267)) ([b4598ae](https://github.com/JakobMelchard/.github/commit/b4598ae2ea2921f70ee9462513c8b98a2f38e52d))
* **gitleaks:** bump the action to 8.30.1 and let Renovate track it ([#268](https://github.com/JakobMelchard/.github/issues/268)) ([1d2449e](https://github.com/JakobMelchard/.github/commit/1d2449ecb4c9407bb9ad3fe6d427f394f65fe67a))

## [2.8.1](https://github.com/JakobMelchard/.github/compare/v2.8.0...v2.8.1) (2026-11-09)


### Bug Fixes

* **deps:** update dependency marked to v18.1.2 ([#270](https://github.com/JakobMelchard/.github/issues/270)) ([b47ea69](https://github.com/JakobMelchard/.github/commit/b47ea691b4a5ebd513ad3c4090d8fb6c23b80cbb))

## [2.8.0](https://github.com/JakobMelchard/.github/compare/v2.7.0...v2.8.0) (2026-11-07)


### Features

* **workflows:** fold the title and changes jobs into ci behind an input ([#269](https://github.com/JakobMelchard/.github/issues/269)) ([26699d8](https://github.com/JakobMelchard/.github/commit/26699d85c3e3f7e31aa3efdaf57ad246d7e6d45c))


### Bug Fixes

* **ci:** check-latest for setup-node ([#262](https://github.com/JakobMelchard/.github/issues/262)) ([ca5de41](https://github.com/JakobMelchard/.github/commit/ca5de418b5f4fa58a564cae55d09709677926daa))

## [2.7.0](https://github.com/JakobMelchard/.github/compare/v2.6.0...v2.7.0) (2026-11-03)


### Features

* **hooks:** add web-tokens, checking vendored copies of web tokens.css ([#261](https://github.com/JakobMelchard/.github/issues/261)) ([8864785](https://github.com/JakobMelchard/.github/commit/88647856fe1f3babbbcfb596594f04de191399b1))

## [2.6.0](https://github.com/JakobMelchard/.github/compare/v2.5.0...v2.6.0) (2026-10-27)


### Features

* **platform:** import config and hooks as components ([#254](https://github.com/JakobMelchard/.github/issues/254)) ([98496ea](https://github.com/JakobMelchard/.github/commit/98496ea77cfca9e811173edcac681a7e538be254))


### Bug Fixes

* **release:** pin the output helper to a commit on main ([#255](https://github.com/JakobMelchard/.github/issues/255)) ([ac11a36](https://github.com/JakobMelchard/.github/commit/ac11a3682f3966e41fb8a76f565d28d5c12e7459))

## [2.5.0](https://github.com/JakobMelchard/.github/compare/v2.4.2...v2.5.0) (2026-10-26)


### Features

* **ai-review:** take the Infisical identity and project as inputs ([#250](https://github.com/JakobMelchard/.github/issues/250)) ([e38b7a6](https://github.com/JakobMelchard/.github/commit/e38b7a609f8840c54aa98d2bed314189efd8837a))

## [2.4.2](https://github.com/JakobMelchard/.github/compare/v2.4.1...v2.4.2) (2026-10-26)


### Bug Fixes

* **deps:** update minor ([#252](https://github.com/JakobMelchard/.github/issues/252)) ([ab72c90](https://github.com/JakobMelchard/.github/commit/ab72c900eda511c47bcc8d4a68b8f2c2d701dbf8))
* **tofu:** turn PR plans off by default ([#245](https://github.com/JakobMelchard/.github/issues/245)) ([50567c5](https://github.com/JakobMelchard/.github/commit/50567c5c9179d0383ff219fed644c662f4726010))

## [2.4.1](https://github.com/JakobMelchard/.github/compare/v2.4.0...v2.4.1) (2026-10-16)


### Bug Fixes

* **workflows:** fall back to ubuntu-latest, never Blacksmith ([#240](https://github.com/JakobMelchard/.github/issues/240)) ([2dadb40](https://github.com/JakobMelchard/.github/commit/2dadb406ae8d2281dfaf60ddc7faba3aed648a0f))

## [2.4.0](https://github.com/JakobMelchard/.github/compare/v2.3.1...v2.4.0) (2026-10-16)


### Features

* **routines:** default to a free zero-retention opencode model ([#234](https://github.com/JakobMelchard/.github/issues/234)) ([2558d33](https://github.com/JakobMelchard/.github/commit/2558d33894575e9f9f432987b9783c94b8e7d56f))

## [2.3.1](https://github.com/JakobMelchard/.github/compare/v2.3.0...v2.3.1) (2026-10-15)


### Bug Fixes

* **workflows:** call the tested jm-* scripts instead of inline run blocks ([#236](https://github.com/JakobMelchard/.github/issues/236)) ([faf77e6](https://github.com/JakobMelchard/.github/commit/faf77e62aa2ec1b763af1342b2e9871483488b4b))

## [2.3.0](https://github.com/JakobMelchard/.github/compare/v2.2.3...v2.3.0) (2026-10-15)


### Features

* **actions:** add the scripts action with tested jm-* workflow scripts ([#232](https://github.com/JakobMelchard/.github/issues/232)) ([9026f68](https://github.com/JakobMelchard/.github/commit/9026f686e54c42894717fdcb441be4cbc0345567))

## [2.2.3](https://github.com/JakobMelchard/.github/compare/v2.2.2...v2.2.3) (2026-10-15)


### Bug Fixes

* run public repos on ubuntu-latest when RUNNER_LINUX is unset ([#229](https://github.com/JakobMelchard/.github/issues/229)) ([6db110d](https://github.com/JakobMelchard/.github/commit/6db110d75598f876cb3ea2ab2a38c436735e318b))

## [2.2.2](https://github.com/JakobMelchard/.github/compare/v2.2.1...v2.2.2) (2026-10-15)


### Bug Fixes

* **ai-review:** raise the default daily cap to 10 runs per repo ([#225](https://github.com/JakobMelchard/.github/issues/225)) ([f0e3c04](https://github.com/JakobMelchard/.github/commit/f0e3c04034bd634459d3d1e71ad07e63fcf4c4b1))

## [2.2.1](https://github.com/JakobMelchard/.github/compare/v2.2.0...v2.2.1) (2026-10-15)


### Bug Fixes

* **ai-review:** cap daily runs per repo, shorten timeouts, no fallback on timeout or usage limit ([#223](https://github.com/JakobMelchard/.github/issues/223)) ([8edcff0](https://github.com/JakobMelchard/.github/commit/8edcff011957fd451ef81d2f32f9b52ee403d50d))
* **ai-review:** chunk large PRs, align token caps, ignore generated files ([#220](https://github.com/JakobMelchard/.github/issues/220)) ([fe173fe](https://github.com/JakobMelchard/.github/commit/fe173fe709272776c9ad151cdeda94efc53cd29e))
* **automerge:** enforce required checks and approvals the app bypasses ([#214](https://github.com/JakobMelchard/.github/issues/214)) ([5d9964f](https://github.com/JakobMelchard/.github/commit/5d9964fde47b1abaee6f35fbee79483285e38d94))
* **tofu:** fetch only the needed secrets in apply and drop the app key before tofu ([#216](https://github.com/JakobMelchard/.github/issues/216)) ([c889f67](https://github.com/JakobMelchard/.github/commit/c889f67a34adc1b1fdbf07ea4af8da7d585e6200))
* **workflow-templates:** pin starters to v2.2.0, add automerge, cf and tofu ([#221](https://github.com/JakobMelchard/.github/issues/221)) ([4e41d96](https://github.com/JakobMelchard/.github/commit/4e41d96540a97444d447e332a27bcca3024522d6))

## [2.2.0](https://github.com/JakobMelchard/.github/compare/v2.1.0...v2.2.0) (2026-10-14)


### Features

* **ai-review:** accept the model key as an optional secret ([#205](https://github.com/JakobMelchard/.github/issues/205)) ([d69182e](https://github.com/JakobMelchard/.github/commit/d69182ee878519a9aad85c28d5dddf5734370fdb))


### Bug Fixes

* **ci:** keep private-deps git credentials in the job env ([#190](https://github.com/JakobMelchard/.github/issues/190)) ([0e037dd](https://github.com/JakobMelchard/.github/commit/0e037ddd4189a26d155ffc1dad29e27191b2b2b2))
* **release:** load only the app secrets from Infisical ([#191](https://github.com/JakobMelchard/.github/issues/191)) ([ce72cb4](https://github.com/JakobMelchard/.github/commit/ce72cb4a8b9aa9f0f38b734b3aea6a51ecbfcf7d))
* **routines:** run only when ROUTINES is on, dispatch included ([#188](https://github.com/JakobMelchard/.github/issues/188)) ([d789117](https://github.com/JakobMelchard/.github/commit/d789117b4adbc7bda69df30d63acc574e17c9c96))
* **tofu:** keep plans out of the apply concurrency group ([#189](https://github.com/JakobMelchard/.github/issues/189)) ([8153c69](https://github.com/JakobMelchard/.github/commit/8153c6903e9947b761ebbc0c6eb20aefaf075c06))
* **tofu:** plan on any change when working-directory is the repo root ([#204](https://github.com/JakobMelchard/.github/issues/204)) ([47770bd](https://github.com/JakobMelchard/.github/commit/47770bd41d62bde013c60555f083832aa495bb16))

## [2.1.0](https://github.com/JakobMelchard/.github/compare/v2.0.1...v2.1.0) (2026-10-13)


### Features

* **automerge:** squash-merge labelled PRs once checks pass ([#153](https://github.com/JakobMelchard/.github/issues/153)) ([b50d893](https://github.com/JakobMelchard/.github/commit/b50d8938f139db43b34103f8dfa0c3cd03cc93fe))


### Bug Fixes

* **actions:** keep tokens-check as a no-op for pinned callers ([#149](https://github.com/JakobMelchard/.github/issues/149)) ([83a8ba3](https://github.com/JakobMelchard/.github/commit/83a8ba3ef6322e188b4a8b50a7a31f6a8f1a2df7))
* **automerge:** merge only after two polls see the same checks ([#176](https://github.com/JakobMelchard/.github/issues/176)) ([51d6380](https://github.com/JakobMelchard/.github/commit/51d6380d9bdc79ca6f8a8160222bcaf9bbb11099))
* **automerge:** skip its own check by name; the caller grants no actions read ([#154](https://github.com/JakobMelchard/.github/issues/154)) ([3136823](https://github.com/JakobMelchard/.github/commit/3136823a60259dfcfa34f4b81623472810a67d2b))
* keep listing repos when gh fails for one ([#173](https://github.com/JakobMelchard/.github/issues/173)) ([b80becf](https://github.com/JakobMelchard/.github/commit/b80becf940098c25e99998a0e6b6b608ab9a063e))
* keep the app key and the token out of the routine agent's reach ([#169](https://github.com/JakobMelchard/.github/issues/169)) ([143fac6](https://github.com/JakobMelchard/.github/commit/143fac64b021fb2fa77d6038d31e77f91514eeea))
* no next link on unlisted docs pages, per-run temp file in shell.yml ([#175](https://github.com/JakobMelchard/.github/issues/175)) ([42259da](https://github.com/JakobMelchard/.github/commit/42259da7da1c806799b7688630974bbc4ea0eb42))
* pin code-changed in the reusable workflows to a release and test its logic ([#172](https://github.com/JakobMelchard/.github/issues/172)) ([b443d73](https://github.com/JakobMelchard/.github/commit/b443d73f06d402bbe036449d29b95ae0dec9251f))
* **tofu:** load only the secrets a PR plan needs and blank the app key before it runs ([#170](https://github.com/JakobMelchard/.github/issues/170)) ([c150dd1](https://github.com/JakobMelchard/.github/commit/c150dd1390fdf2f27a3b7f29447bc888438574e8))
* verify the gitleaks download and pin the actionlint install ([#174](https://github.com/JakobMelchard/.github/issues/174)) ([2d0256d](https://github.com/JakobMelchard/.github/commit/2d0256dd515b05888ae829eee4bfa3b1e6b562e2))

## [2.0.1](https://github.com/JakobMelchard/.github/compare/v2.0.0...v2.0.1) (2026-10-11)


### Bug Fixes

* **tofu:** retry the state push so parallel roots do not lose state ([#143](https://github.com/JakobMelchard/.github/issues/143)) ([ee42cf3](https://github.com/JakobMelchard/.github/commit/ee42cf3be7ed0f801907f86989f19280e5f2ad1a))

## [2.0.0](https://github.com/JakobMelchard/.github/compare/v1.6.0...v2.0.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* drop the token secret from go, python and node ([#142](https://github.com/JakobMelchard/.github/issues/142))

### Features

* **cf:** reusable wrangler deploy for Workers with a Durable Object ([#134](https://github.com/JakobMelchard/.github/issues/134)) ([e65ef67](https://github.com/JakobMelchard/.github/commit/e65ef67c793877b9a6512de6eb5be2078f3cbe8d))
* drop the token secret from go, python and node ([#142](https://github.com/JakobMelchard/.github/issues/142)) ([df5f3ee](https://github.com/JakobMelchard/.github/commit/df5f3eeb693e350ab4b8c524c1283a4aaca13264))
* **tofu:** read a second Infisical project and map env names ([#137](https://github.com/JakobMelchard/.github/issues/137)) ([b7007fa](https://github.com/JakobMelchard/.github/commit/b7007fa8d7b234f1a5255ca50483d29b590c91d2))
* **tofu:** reusable plan, apply and encrypted state commit ([#124](https://github.com/JakobMelchard/.github/issues/124)) ([a1cd195](https://github.com/JakobMelchard/.github/commit/a1cd195ad9ac123e86b5e1954eaa701736091edc))
* workflow-templates as one-line callers ([#135](https://github.com/JakobMelchard/.github/issues/135)) ([507a794](https://github.com/JakobMelchard/.github/commit/507a794bade56a5b06a02e024f4b1d8c64b2de99))


### Bug Fixes

* simulator step and tofu token conditions ([#141](https://github.com/JakobMelchard/.github/issues/141)) ([806e63a](https://github.com/JakobMelchard/.github/commit/806e63a7d87a49bef9c12091e882754f69daed1b))

## [1.6.0](https://github.com/JakobMelchard/.github/compare/v1.5.0...v1.6.0) (2026-10-11)


### Features

* **review-label:** ai:* review labels and label-triggered cubic review ([#121](https://github.com/JakobMelchard/.github/issues/121)) ([3df05b5](https://github.com/JakobMelchard/.github/commit/3df05b5988afb7e6cf186702438e3f79e9dab893))

## [1.5.0](https://github.com/JakobMelchard/.github/compare/v1.4.0...v1.5.0) (2026-10-10)


### Features

* **ai-review:** add reusable PR-Agent review with a fallback model and a failing check ([#114](https://github.com/JakobMelchard/.github/issues/114)) ([15d66f6](https://github.com/JakobMelchard/.github/commit/15d66f61ce372d87ea4610cc488f2e2208feb8a2))

## [1.4.0](https://github.com/JakobMelchard/.github/compare/v1.3.0...v1.4.0) (2026-10-09)


### Features

* bot-threads gate fails while a bot review thread is unresolved ([#97](https://github.com/JakobMelchard/.github/issues/97)) ([e928afe](https://github.com/JakobMelchard/.github/commit/e928afe9859291830c8751de9d2c21d562038cdb))
* **infra:** adopt tu, drop deleted repos, manage homepages ([#100](https://github.com/JakobMelchard/.github/issues/100)) ([0a0c690](https://github.com/JakobMelchard/.github/commit/0a0c6905dd390d72d5d45151c0f517c9bf559efd))
* **infra:** declare the ai-review label ([#96](https://github.com/JakobMelchard/.github/issues/96)) ([04d5b56](https://github.com/JakobMelchard/.github/commit/04d5b56b43fdf67bc6154f590a284cc8325e8a9c))
* **infra:** manage lilfeelz/fz ([#101](https://github.com/JakobMelchard/.github/issues/101)) ([119acb4](https://github.com/JakobMelchard/.github/commit/119acb4b9b0c5addba9af6a95ffc6cbf7be38d27))
* **infra:** thread-resolution ruleset for private personal repos ([#103](https://github.com/JakobMelchard/.github/issues/103)) ([1c430a9](https://github.com/JakobMelchard/.github/commit/1c430a967651d0d019d9b9254fb2e8922046a822))
* **renovate:** automerge devDependencies and Actions minors, add release age ([#92](https://github.com/JakobMelchard/.github/issues/92)) ([df992a8](https://github.com/JakobMelchard/.github/commit/df992a886b29337a09252fcd3674dded77033913))
* **shell:** runs-on input picks the runner for every job ([#93](https://github.com/JakobMelchard/.github/issues/93)) ([52b4ca4](https://github.com/JakobMelchard/.github/commit/52b4ca48121805fe15a0a7fccc604fb2c6797a5f))


### Bug Fixes

* **hooks:** prettier and eslint skip with a notice when the repo has no ([d719f4a](https://github.com/JakobMelchard/.github/commit/d719f4a1773498b9e015b4bc5017baee043d5316))
* **infra:** protect dev from deletion in workspaces and .config ([#104](https://github.com/JakobMelchard/.github/issues/104)) ([be874d2](https://github.com/JakobMelchard/.github/commit/be874d2d33bd4f7f8921855b5541487b1e6a72c8))
* **infra:** turn on vulnerability alerts before dependabot security updates ([#102](https://github.com/JakobMelchard/.github/issues/102)) ([3f5c6de](https://github.com/JakobMelchard/.github/commit/3f5c6de7e17cfa5107a7f004189b99540b99c2aa))
* **routines:** run repository checks without GH_TOKEN ([#109](https://github.com/JakobMelchard/.github/issues/109)) ([fb10e85](https://github.com/JakobMelchard/.github/commit/fb10e85bafde86b4c524303e0454753c2bdb1578))

## [1.3.0](https://github.com/JakobMelchard/.github/compare/v1.2.0...v1.3.0) (2026-10-04)


### ⚠ BREAKING CHANGES

* drop actions/hooks, run this repo's hooks through prek ([#26](https://github.com/JakobMelchard/.github/issues/26))

### Features

* **actions:** code-changed, whether a change is more than Markdown ([#77](https://github.com/JakobMelchard/.github/issues/77)) ([26b6918](https://github.com/JakobMelchard/.github/commit/26b69187175306ec36a8a82cfdd9e93c27d79946))
* **ci:** reusable xcode workflow for iOS apps ([#19](https://github.com/JakobMelchard/.github/issues/19)) ([af66e47](https://github.com/JakobMelchard/.github/commit/af66e47915d145dbb03b1f43144b0a736239a072))
* docs action, markdown to pages in the docs.melchard.org shell ([#64](https://github.com/JakobMelchard/.github/issues/64)) ([bd0525d](https://github.com/JakobMelchard/.github/commit/bd0525d5c16bbaec80811d2fc3603f3ecd7b8420))
* dormant opencode fallback for the nightly routines ([#71](https://github.com/JakobMelchard/.github/issues/71)) ([203daa8](https://github.com/JakobMelchard/.github/commit/203daa87a026c9f9dea09f2eceb5687aabae2c65))
* feedback triage workflow and composite action ([#63](https://github.com/JakobMelchard/.github/issues/63)) ([b9f9382](https://github.com/JakobMelchard/.github/commit/b9f9382a08ff6002a6253b806aeedc1903f6c9df))
* **infra:** actions_can_approve_prs for personal repos ([#44](https://github.com/JakobMelchard/.github/issues/44)) ([1074207](https://github.com/JakobMelchard/.github/commit/10742079a24a656f69098a25c2ab2158ff390a0f))
* **infra:** keep Linux jobs on hosted runners, macOS on the self-hosted runner ([#35](https://github.com/JakobMelchard/.github/issues/35)) ([994f2b1](https://github.com/JakobMelchard/.github/commit/994f2b15aacd7e8e0ce24c356f9d3e504aa72cd9))
* **infra:** manage lilfeelz repos and required-check rulesets ([#41](https://github.com/JakobMelchard/.github/issues/41)) ([9d1818b](https://github.com/JakobMelchard/.github/commit/9d1818b9965cbe72bc70f49793ad9cb5f61de5c7))
* **infra:** manage lilfeelz/chrome-extensions ([#75](https://github.com/JakobMelchard/.github/issues/75)) ([977412d](https://github.com/JakobMelchard/.github/commit/977412d7cdf3d36bf4320439599a21b94c903200))
* **infra:** rulesets on public repos, plan/apply CI, encrypted state ([#42](https://github.com/JakobMelchard/.github/issues/42)) ([268e9e3](https://github.com/JakobMelchard/.github/commit/268e9e374887569a049f8c5fe25cc35fe9327245))
* **infra:** sentry label for issues opened from Sentry alerts ([#74](https://github.com/JakobMelchard/.github/issues/74)) ([baef10e](https://github.com/JakobMelchard/.github/commit/baef10e5ae52ef930c1cb941be13d9ce260b5ced))
* nightly cloud routines and the agent:cloud label ([#69](https://github.com/JakobMelchard/.github/issues/69)) ([26e64c4](https://github.com/JakobMelchard/.github/commit/26e64c4e5fb0d3b6b2ddd4710a13faebe4b7d922))
* permanent interaction limits, feedback triage only for collaborators ([#67](https://github.com/JakobMelchard/.github/issues/67)) ([2145c1a](https://github.com/JakobMelchard/.github/commit/2145c1a50897e40cc07d19becc9bc590894cb14b))
* reusable android workflow and starter ([#28](https://github.com/JakobMelchard/.github/issues/28)) ([c2ac19b](https://github.com/JakobMelchard/.github/commit/c2ac19b848cb2a2464c2c4e8f886f72172e4e066))
* reusable prek workflow, Renovate pre-commit manager, public .githooks ([#23](https://github.com/JakobMelchard/.github/issues/23)) ([d201055](https://github.com/JakobMelchard/.github/commit/d201055eab036576c5cda6009b551f433a77cb7e))
* **routines-fallback:** read check runs and workflow runs ([#72](https://github.com/JakobMelchard/.github/issues/72)) ([2a4b0fb](https://github.com/JakobMelchard/.github/commit/2a4b0fbd307d70413d5b2224b9a4bd2f35e6cbf3))
* weekly grouped Renovate updates ([#68](https://github.com/JakobMelchard/.github/issues/68)) ([51d5edd](https://github.com/JakobMelchard/.github/commit/51d5edd4b90abe6d73b49d977855a32502e4f01c))
* **xcode:** clone public sibling repos; swiftkit becomes public ([#27](https://github.com/JakobMelchard/.github/issues/27)) ([9f07fa0](https://github.com/JakobMelchard/.github/commit/9f07fa0f3a6e80fc1fba30e50cdcbaa5bb49dd69))


### Bug Fixes

* **ci:** route drill, agenx, content and android jobs to Blacksmith ([#86](https://github.com/JakobMelchard/.github/issues/86)) ([4e68f98](https://github.com/JakobMelchard/.github/commit/4e68f98b2ec564f25d63d050e7e7a12d513ea56f))
* **infra:** keep cf's dev branch when the promotion PR merges ([#85](https://github.com/JakobMelchard/.github/issues/85)) ([27afef4](https://github.com/JakobMelchard/.github/commit/27afef417d644e8a6e28ce8b55140cb0765c8238))
* **infra:** keyboard required checks that actually report ([#65](https://github.com/JakobMelchard/.github/issues/65)) ([1f1af34](https://github.com/JakobMelchard/.github/commit/1f1af347ec099af70b6682a30e886b4f5b833fc7))
* **infra:** make tofu plan succeed: skip archived repos, sync settings with GitHub ([#24](https://github.com/JakobMelchard/.github/issues/24)) ([17045ea](https://github.com/JakobMelchard/.github/commit/17045eaa101fc8f5b0947e205c6033e682f3db82))
* **infra:** request auto-merge only on public repos ([#25](https://github.com/JakobMelchard/.github/issues/25)) ([03a702a](https://github.com/JakobMelchard/.github/commit/03a702af55aa3472064aca04185f4b629b9719a0))
* **shell:** syntax-check zsh scripts whose shebang has arguments ([#45](https://github.com/JakobMelchard/.github/issues/45)) ([a03b66e](https://github.com/JakobMelchard/.github/commit/a03b66e890218db9ccd44e6cb2e2747941eadfdb))
* **xcode:** create the destination simulator when the runner has none ([#30](https://github.com/JakobMelchard/.github/issues/30)) ([238de31](https://github.com/JakobMelchard/.github/commit/238de31d86432ae352279a264db3facd334deb78))


### Miscellaneous Chores

* drop actions/hooks, run this repo's hooks through prek ([#26](https://github.com/JakobMelchard/.github/issues/26)) ([56a4c9d](https://github.com/JakobMelchard/.github/commit/56a4c9d4225a0c55868b7ede529d42b55534fa9f))
* release 1.3.0 ([25a169b](https://github.com/JakobMelchard/.github/commit/25a169b26d71fb7c1774eea1b0362a23abdfc68b))

## [1.2.0](https://github.com/JakobMelchard/.github/compare/v1.1.0...v1.2.0) (2026-09-27)


### Features

* **release:** release PRs authored by the org app so CI runs on them ([fd5158e](https://github.com/JakobMelchard/.github/commit/fd5158ef11bbccc1114cd2b9a0d94f1dc0ed93b7))

## [1.1.0](https://github.com/JakobMelchard/.github/compare/v1.0.0...v1.1.0) (2026-09-27)


### Features

* **ci:** conventional PR titles and workflow provenance in every reusable workflow ([7688236](https://github.com/JakobMelchard/.github/commit/7688236eae4e2a6b615b672ddbabcb1c7298f8f5))
* org community files, declared labels, public Renovate preset ([49ab337](https://github.com/JakobMelchard/.github/commit/49ab33701c00019cbc3c28e577582ba8cdfb080d))
* self release with immutable tags, weekly fleet-sync, auto starter workflow ([7603faa](https://github.com/JakobMelchard/.github/commit/7603faa86acc6a7b89c9144642e90719e388e108))
