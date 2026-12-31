# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).
This file is generated from conventional commits by [git-cliff](https://git-cliff.org).

## [0.1.19](https://github.com/schmug/clodcast/compare/v0.1.18...v0.1.19) (2026-12-31)


### Features

* **tts:** register voxcpm2, zonos2, chatterbox and higgs engines for evaluation ([#260](https://github.com/schmug/clodcast/issues/260)) ([74e7781](https://github.com/schmug/clodcast/commit/74e77812619768e710c1048d516e03985caccabd))


### Bug Fixes

* **r2:** never evict feed manifest entries; bound bytes instead ([#124](https://github.com/schmug/clodcast/issues/124)) ([#280](https://github.com/schmug/clodcast/issues/280)) ([d0e7be0](https://github.com/schmug/clodcast/commit/d0e7be08cd88b33a2b5e3593f6683578d68ff161))
* **syw:** exclude writer-unreadable openai.com cross-posts ([#245](https://github.com/schmug/clodcast/issues/245)) ([#249](https://github.com/schmug/clodcast/issues/249)) ([c8cb7b0](https://github.com/schmug/clodcast/commit/c8cb7b06cd1501f0fc0b79fbea30882238dfec03))

## [0.1.18](https://github.com/schmug/clodcast/compare/v0.1.17...v0.1.18) (2026-09-26)


### Features

* **syw:** show cover art ([#247](https://github.com/schmug/clodcast/issues/247)) ([fa9317b](https://github.com/schmug/clodcast/commit/fa9317b2892f109740a32a210a7d92005c80df3e))

## [0.1.17](https://github.com/schmug/clodcast/compare/v0.1.16...v0.1.17) (2026-09-26)


### Features

* **syw:** Show Your Work — a frontier-lab alignment explainer show (audio) ([#239](https://github.com/schmug/clodcast/issues/239)) ([40182e6](https://github.com/schmug/clodcast/commit/40182e637746d31f3e8d10c1dcdc9ed11bbcd4c8))
* **video:** render published episodes as YouTube videos ([#233](https://github.com/schmug/clodcast/issues/233)) ([552bf75](https://github.com/schmug/clodcast/commit/552bf756728efedaf02799712e8b11b9305f4988))


### Bug Fixes

* **fc:** credit the frontier-commits host as Schmug ([#242](https://github.com/schmug/clodcast/issues/242)) ([de70b76](https://github.com/schmug/clodcast/commit/de70b76c8a8e273f575265785b7e0cf9bbefce08))
* **syw:** clip-clone cast and tuned bands from the first rehearsal ([#244](https://github.com/schmug/clodcast/issues/244)) ([805ba23](https://github.com/schmug/clodcast/commit/805ba2307027cd7789afcfb6878e5d2785e7387e))
* **syw:** harden the unattended weekly run's edges ([#236](https://github.com/schmug/clodcast/issues/236)) ([#240](https://github.com/schmug/clodcast/issues/240)) ([9f3db01](https://github.com/schmug/clodcast/commit/9f3db01876c575b96887d48c01e98fa21ef099ab))

## [0.1.16](https://github.com/schmug/clodcast/compare/v0.1.15...v0.1.16) (2026-09-14)


### Features

* **daily:** open on a fourth-wall line instead of the host's name ([#231](https://github.com/schmug/clodcast/issues/231)) ([4cd36dc](https://github.com/schmug/clodcast/commit/4cd36dc4a09a16fac213f4709a861917cd5a97a0))

## [0.1.15](https://github.com/schmug/clodcast/compare/v0.1.14...v0.1.15) (2026-09-10)


### Bug Fixes

* **orchestrate:** bound run_render's subprocess wait and disambiguate its failure ([#229](https://github.com/schmug/clodcast/issues/229)) ([bdea2e7](https://github.com/schmug/clodcast/commit/bdea2e7795558c45ec397e441c0964d082e63fc6)), closes [#64](https://github.com/schmug/clodcast/issues/64) [#71](https://github.com/schmug/clodcast/issues/71)

## [0.1.14](https://github.com/schmug/clodcast/compare/v0.1.13...v0.1.14) (2026-09-10)


### Features

* close the sign-off on a machine joke instead of the host's name ([#223](https://github.com/schmug/clodcast/issues/223)) ([4555b6e](https://github.com/schmug/clodcast/commit/4555b6ef701829f2a8a91780e9e638a8a7d61c13))
* **daily:** ship the daily show web-only and retire save-to-spotify ([#218](https://github.com/schmug/clodcast/issues/218)) ([#220](https://github.com/schmug/clodcast/issues/220)) ([6704e05](https://github.com/schmug/clodcast/commit/6704e05e51b45fca6a739172d1a7f0c20e58f49b))
* **incidents:** drain the new/ queue by archiving handled reports ([#207](https://github.com/schmug/clodcast/issues/207)) ([#214](https://github.com/schmug/clodcast/issues/214)) ([37bb14a](https://github.com/schmug/clodcast/commit/37bb14a61976dae6dac498e991fb143376363197))
* **render:** optional intro/outro music for both shows ([#227](https://github.com/schmug/clodcast/issues/227)) ([dad8b05](https://github.com/schmug/clodcast/commit/dad8b052583c130ff646b2e528830441061f1c5a))


### Bug Fixes

* **render:** warn on a title-less segment instead of publishing "Segment N" ([#96](https://github.com/schmug/clodcast/issues/96)) ([#219](https://github.com/schmug/clodcast/issues/219)) ([39da0ad](https://github.com/schmug/clodcast/commit/39da0ad35eff80be9acf931e3ecb89d65365b836))

## [0.1.13](https://github.com/schmug/clodcast/compare/v0.1.12...v0.1.13) (2026-09-04)


### Features

* **render:** chunked rendering and a derailment detector for short-take engines ([#202](https://github.com/schmug/clodcast/issues/202)) ([#212](https://github.com/schmug/clodcast/issues/212)) ([1c1561e](https://github.com/schmug/clodcast/commit/1c1561e52ffb3bb94c84391849da69ce908a9547))
* **render:** gate vocal events and per-line voice direction on the engine's capabilities ([#213](https://github.com/schmug/clodcast/issues/213)) ([e3d2600](https://github.com/schmug/clodcast/commit/e3d26008f8e20cacdffb007aa4d9083890ccf121))
* **tts-eval:** bench a TTS engine from the registry against the production engine ([#209](https://github.com/schmug/clodcast/issues/209)) ([9aeab3d](https://github.com/schmug/clodcast/commit/9aeab3d7c06c2e3357201a5add9d6c8ec1738e9e))

## [0.1.12](https://github.com/schmug/clodcast/compare/v0.1.11...v0.1.12) (2026-09-04)


### Features

* **render:** tts_engine registry with Breeze-TTS-2 as engine two ([#206](https://github.com/schmug/clodcast/issues/206)) ([21f4722](https://github.com/schmug/clodcast/commit/21f4722ed775be01b41b855b2bcdafd2dde37420))

## [0.1.11](https://github.com/schmug/clodcast/compare/v0.1.10...v0.1.11) (2026-09-04)


### Features

* **frontier-commits:** guard the weekly run against a same-week double ship ([#198](https://github.com/schmug/clodcast/issues/198)) ([6c451eb](https://github.com/schmug/clodcast/commit/6c451ebb88a3f3d92850e0af9ca454fc7638045f)), closes [#197](https://github.com/schmug/clodcast/issues/197)

## [0.1.10](https://github.com/schmug/clodcast/compare/v0.1.9...v0.1.10) (2026-09-03)


### Bug Fixes

* **render:** weekly cover took an ISO date it is never handed ([#195](https://github.com/schmug/clodcast/issues/195)) ([02eddf5](https://github.com/schmug/clodcast/commit/02eddf5b164e7b7dee023fe1cce340f4df0e0c20))

## [0.1.9](https://github.com/schmug/clodcast/compare/v0.1.8...v0.1.9) (2026-09-03)


### Features

* **render:** commit-rail episode cover for Frontier Commits ([#192](https://github.com/schmug/clodcast/issues/192)) ([6c91511](https://github.com/schmug/clodcast/commit/6c915117db5ec7b8562a47a447c0d31fbc538c76))

## [0.1.8](https://github.com/schmug/clodcast/compare/v0.1.7...v0.1.8) (2026-08-26)


### Features

* **frontier-commits:** topic-first episode titles, weekly variant of [#147](https://github.com/schmug/clodcast/issues/147) ([#161](https://github.com/schmug/clodcast/issues/161)) ([01cfedb](https://github.com/schmug/clodcast/commit/01cfedb2f9fe3ade97f55d260ba9168083cb6b57))
* **render:** ASCII-horizon episode cover for the daily show ([#163](https://github.com/schmug/clodcast/issues/163)) ([#168](https://github.com/schmug/clodcast/issues/168)) ([c4e841c](https://github.com/schmug/clodcast/commit/c4e841c27f745bc96fb37c1245d155c9917d4487))
* **render:** bloopers bin archives the clips the recovery deletes ([#169](https://github.com/schmug/clodcast/issues/169)) ([#170](https://github.com/schmug/clodcast/issues/170)) ([66308f7](https://github.com/schmug/clodcast/commit/66308f769dce35d882bf54001dc486b7b1eb3b86))
* **render:** manifest cover_image supplies a show's own episode art ([#164](https://github.com/schmug/clodcast/issues/164)) ([#166](https://github.com/schmug/clodcast/issues/166)) ([5a35cd6](https://github.com/schmug/clodcast/commit/5a35cd6969d0a0232cb9881988bc6240dc86b47e))
* **render:** multi-voice scenes via a `lines` layer inside a segment ([#172](https://github.com/schmug/clodcast/issues/172)) ([#180](https://github.com/schmug/clodcast/issues/180)) ([51cdd59](https://github.com/schmug/clodcast/commit/51cdd591d76ba18b07f8f884e8651be63238cf9f))
* **render:** per-show episode slugs via manifest slug_prefix ([#162](https://github.com/schmug/clodcast/issues/162)) ([#167](https://github.com/schmug/clodcast/issues/167)) ([5aed501](https://github.com/schmug/clodcast/commit/5aed501d8ec1a6cd94f8e6b131253d8801406d52))
* **surface-tension:** recorded cast clips, show art, and the render path they needed ([#177](https://github.com/schmug/clodcast/issues/177)) ([#189](https://github.com/schmug/clodcast/issues/189)) ([e7b8881](https://github.com/schmug/clodcast/commit/e7b88818a8954f2e75cfeaf2c4f19ae5284c89f6))
* **surface-tension:** scene writer, SKILL.md and the desk's content guards ([#176](https://github.com/schmug/clodcast/issues/176)) ([#185](https://github.com/schmug/clodcast/issues/185)) ([9233706](https://github.com/schmug/clodcast/commit/9233706efda73b88e0d1ba52a04b003d6ae53e5c))
* **surface-tension:** two-source candidate gather ranked on real votes ([#183](https://github.com/schmug/clodcast/issues/183)) ([21895fc](https://github.com/schmug/clodcast/commit/21895fc1b618ac5b8b53d2ddf91bb8235b280865))
* **surface-tension:** week-seeded role, stance, turn and bit assignment ([#174](https://github.com/schmug/clodcast/issues/174)) ([#179](https://github.com/schmug/clodcast/issues/179)) ([1423745](https://github.com/schmug/clodcast/commit/1423745b1ce10133d96666a999c31c628a2ff93d))


### Bug Fixes

* **surface-tension:** stop the plan telling the writer to quote a caller ([#184](https://github.com/schmug/clodcast/issues/184)) ([51e0943](https://github.com/schmug/clodcast/commit/51e0943ccd6826a4dc545832ef63d1251ba7514b))

## [0.1.7](https://github.com/schmug/clodcast/compare/v0.1.6...v0.1.7) (2026-08-24)


### Features

* **render:** per-show description footer via manifest description_footer_text ([#152](https://github.com/schmug/clodcast/issues/152)) ([#160](https://github.com/schmug/clodcast/issues/160)) ([fca7eb3](https://github.com/schmug/clodcast/commit/fca7eb331db179fe5820e7e5814efa1268c48bf7))
* **render:** web-only ship mode publishes to R2/RSS without save-to-spotify ([#155](https://github.com/schmug/clodcast/issues/155)) ([#156](https://github.com/schmug/clodcast/issues/156)) ([7f043a9](https://github.com/schmug/clodcast/commit/7f043a9a32e73016a25f82ad43c9c9c7af7e0e38))


### Bug Fixes

* **render:** manifest show_name overrides the cover's show branding ([#157](https://github.com/schmug/clodcast/issues/157)) ([#159](https://github.com/schmug/clodcast/issues/159)) ([24a48e3](https://github.com/schmug/clodcast/commit/24a48e3d206afe7862967d5359f909e2a1229658))

## [0.1.6](https://github.com/schmug/clodcast/compare/v0.1.5...v0.1.6) (2026-08-24)


### Features

* **frontier-commits:** fc_common foundation + test isolation (n1) ([#120](https://github.com/schmug/clodcast/issues/120)) ([a490fd4](https://github.com/schmug/clodcast/commit/a490fd45329d9c1673018100d86212a983b1c9a2))
* **frontier-commits:** labs.json aggregation, hash-gated R2 publish, snapshot CLI ([#136](https://github.com/schmug/clodcast/issues/136)) ([497c25b](https://github.com/schmug/clodcast/commit/497c25bfdc5cd3f0446d79ad3363d60df6941ee6))
* **frontier-commits:** org sweep, AI filter, release detection (n2) ([#122](https://github.com/schmug/clodcast/issues/122)) ([f93d314](https://github.com/schmug/clodcast/commit/f93d3148d54465fe392c17404b2af9db5c5491c8))
* **frontier-commits:** SKILL.md, prompts, drift tests, README (n6) ([#140](https://github.com/schmug/clodcast/issues/140)) ([fa4ebb8](https://github.com/schmug/clodcast/commit/fa4ebb8de4db4b21f44e83d878e2ecaccd54f1a5))
* **frontier-commits:** story detector — six types, mention-once, detect/mark CLI ([#127](https://github.com/schmug/clodcast/issues/127)) ([cdcd096](https://github.com/schmug/clodcast/commit/cdcd0966a6fa180c397e5cf85e5775c44fb93c6b))
* **frontier-commits:** week-seeded rotation with verified 6x6 Latin square ([#138](https://github.com/schmug/clodcast/issues/138)) ([5eb98f3](https://github.com/schmug/clodcast/commit/5eb98f3f1cdb4a0f4ba4f395fee3f5322d63ba5a))
* **render:** credit the source list at the end of every description ([#132](https://github.com/schmug/clodcast/issues/132)) ([fb2c68e](https://github.com/schmug/clodcast/commit/fb2c68e5bd4630d082ac609a055b895f69c12eea)), closes [#130](https://github.com/schmug/clodcast/issues/130)
* **render:** optional r2_key_prefix manifest key namespaces second-show episode/cover objects ([#142](https://github.com/schmug/clodcast/issues/142)) ([#154](https://github.com/schmug/clodcast/issues/154)) ([5dfeaf7](https://github.com/schmug/clodcast/commit/5dfeaf7a1f4479a6b0a5a153d720c0a0e5ba7553))
* **render:** optional r2_manifest_name manifest key for second-show web feeds ([#121](https://github.com/schmug/clodcast/issues/121)) ([8835a46](https://github.com/schmug/clodcast/commit/8835a46a1c83d5ac41ed33eccdda2d7699ff34c6)), closes [#118](https://github.com/schmug/clodcast/issues/118)
* **titles:** back-fill topical titles onto the 75 published episodes ([#144](https://github.com/schmug/clodcast/issues/144)) ([#151](https://github.com/schmug/clodcast/issues/151)) ([17f34bc](https://github.com/schmug/clodcast/commit/17f34bcc55133e4f0924adc1d9c0f2bc7690f4f9))
* **titles:** name the lead stories in episode titles ([#139](https://github.com/schmug/clodcast/issues/139)) ([#147](https://github.com/schmug/clodcast/issues/147)) ([bf29c3e](https://github.com/schmug/clodcast/commit/bf29c3eb817a97b1c0ccec1ba097deaeec37c3d6))


### Bug Fixes

* **config:** credit the host as Schmug, matching the public show ([#134](https://github.com/schmug/clodcast/issues/134)) ([74a5900](https://github.com/schmug/clodcast/commit/74a590016e8bf9ec4e676ab33810444832c028e0)), closes [#129](https://github.com/schmug/clodcast/issues/129)
* **frontier-commits:** collapse a release train to one story per repo ([#149](https://github.com/schmug/clodcast/issues/149)) ([1388130](https://github.com/schmug/clodcast/commit/1388130dceba7781759b2618bc08fe2348156bba)), closes [#148](https://github.com/schmug/clodcast/issues/148)

## [0.1.5](https://github.com/schmug/clodcast/compare/v0.1.4...v0.1.5) (2026-08-23)


### Features

* **script:** assign segues instead of requesting them ([#110](https://github.com/schmug/clodcast/issues/110)) ([d458373](https://github.com/schmug/clodcast/commit/d458373f380634132a48591f3954308c28023006))
* **script:** replace the fixed script template with a date-seeded rotation ([#103](https://github.com/schmug/clodcast/issues/103)) ([fcb9300](https://github.com/schmug/clodcast/commit/fcb93007fcd6a2f53eaa22f4da08cfaf58f922ca))


### Bug Fixes

* **curation:** name the three duplicate-story shapes and drop weekly roundups ([#102](https://github.com/schmug/clodcast/issues/102)) ([b7b6639](https://github.com/schmug/clodcast/commit/b7b6639faa078154469c34d9aa6ca6daf2c9019d))
* **script:** replace the shape stride with a Latin square ([#108](https://github.com/schmug/clodcast/issues/108)) ([f7ff6c3](https://github.com/schmug/clodcast/commit/f7ff6c3817d01a329f78ba051c85648c5d7ebbdf))

## [0.1.4](https://github.com/schmug/clodcast/compare/v0.1.3...v0.1.4) (2026-08-22)


### Features

* **gate:** reject TTS-degenerated segments via speech-rate outlier check ([#90](https://github.com/schmug/clodcast/issues/90)) ([cf7b50e](https://github.com/schmug/clodcast/commit/cf7b50e82ba63c3b95d57fb2e1e1ac65b0d535ba))


### Bug Fixes

* **render:** drop the obsolete sub-30s chapter cap and its silence padding ([#101](https://github.com/schmug/clodcast/issues/101)) ([0abfce0](https://github.com/schmug/clodcast/commit/0abfce08abc2e4606eabccf23591c0f54dabaef2)), closes [#99](https://github.com/schmug/clodcast/issues/99)

## [0.1.3](https://github.com/schmug/clodcast/compare/v0.1.2...v0.1.3) (2026-08-08)


### Features

* **reliability:** pre-flight gate, artifact gate, durable state, incident capture ([#84](https://github.com/schmug/clodcast/issues/84)) ([55333e7](https://github.com/schmug/clodcast/commit/55333e7baccb7853fbf9168d549e3cc47bb66318))

## [0.1.2](https://github.com/schmug/clodcast/compare/v0.1.1...v0.1.2) (2026-07-19)


### Features

* **render:** auto-prune oldest episodes on cap 429 upload failure ([#78](https://github.com/schmug/clodcast/issues/78)) ([#79](https://github.com/schmug/clodcast/issues/79)) ([4a42afe](https://github.com/schmug/clodcast/commit/4a42afe0e730c424540fede7d8563806fec8a2ba))

## [0.1.1](https://github.com/schmug/clodcast/compare/v0.1.0...v0.1.1) (2026-06-05)


### Features

* per-item orchestrator to contain the cyber-content classifier block ([#63](https://github.com/schmug/clodcast/issues/63)) ([95339c0](https://github.com/schmug/clodcast/commit/95339c07eb43729065c0f86f976abcbc91d4d2f1))


### Bug Fixes

* fail fast when scheduled claude -p cannot authenticate (401) ([#70](https://github.com/schmug/clodcast/issues/70)) ([7055dd5](https://github.com/schmug/clodcast/commit/7055dd5fe3d967e54bbcacee6a6e1a976cb1adee))
* parse nested-loudnorm result so a successful real ship isn't reported FAILED ([#69](https://github.com/schmug/clodcast/issues/69)) ([0b8772a](https://github.com/schmug/clodcast/commit/0b8772a92dc18895fc9cdbbda6ceae77e920b670))

## [0.1.0] - 2026-06-03

### Features

- Initial commit — daily-podcast skill
- Resolve house voice from ~/.config/daily-podcast/voices/ (#23)
- Add marketplace manifest so clodcast is installable as a plugin (#31)
- Source cover date from manifest and make post-upload idempotent (#38)
- Add manifest schema validation + pre-TTS text normalization (#39)
- Publish episode mp3 + manifest to Cloudflare R2 after Spotify (#33) (#41)
- Resolve PAGES_DEPLOY_HOOK_URL from secrets.json/config, not env-only (#44)

### Bug Fixes

- Remove verbal show-notes closer from script template (#29)
- Pin headless render.py to ${CLAUDE_PLUGIN_ROOT} and drop Skill-tool step (#32)
- Renderer quick-win hardening (#6, #8, #10, #12) (#34)

### Documentation

- Add durable-voices guide
- Add CLAUDE.md with architecture + invariants (#22)
- Add MIT LICENSE file (#24)
- Capture save-to-spotify 0.1.1 diagnostic quirks (#27)

### Testing

- Add pytest suite for render.py invariants (#30)

### Styling

- Apply ruff format

### Miscellaneous

- Project tooling foundation — deps, ruff, CI, pre-commit (#1, #2, #14, #15) (#35)
- Enforce ruff format as a blocking gate
