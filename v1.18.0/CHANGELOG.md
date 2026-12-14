# Changelog

## [1.18.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.17.0...v1.18.0) (2026-12-13)


### Features

* **deps:** bump @localstack/appinspector-ui to 1.0.229 ([#378](https://github.com/localstack/localstack-toolkit-vscode/issues/378)) ([b82ddb4](https://github.com/localstack/localstack-toolkit-vscode/commit/b82ddb4147d4ea761b25608f35bf209a3cccad63))


### Bug Fixes

* **lstk:** bump bundled lstk to v2.1.1 ([#377](https://github.com/localstack/localstack-toolkit-vscode/issues/377)) ([116edb5](https://github.com/localstack/localstack-toolkit-vscode/commit/116edb5353acfda5a2ebada29fef104ee9400e90))

## [1.17.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.16.0...v1.17.0) (2026-12-10)


### Features

* clean up the Instances view and add Reset LocalStack ([#361](https://github.com/localstack/localstack-toolkit-vscode/issues/361)) ([d975df1](https://github.com/localstack/localstack-toolkit-vscode/commit/d975df1795d0fb7d142d17fd2a59603227e3fe31))
* New Deploy Workspace panel for guiding deployments to LocalStack ([#364](https://github.com/localstack/localstack-toolkit-vscode/issues/364)) ([feda575](https://github.com/localstack/localstack-toolkit-vscode/commit/feda5751b1a469b13b0623f13127ec0a9ce71e1f))


### Bug Fixes

* **ci:** replace the expired bot token, harden the Resource Details e2e helper ([#363](https://github.com/localstack/localstack-toolkit-vscode/issues/363)) ([7d82bba](https://github.com/localstack/localstack-toolkit-vscode/commit/7d82bbaedfcf01ecdcd40ea2e4b9d8af0f718670))
* **resources:** use /_localstack/resources for the Resource Browser ([#367](https://github.com/localstack/localstack-toolkit-vscode/issues/367)) ([28cefb7](https://github.com/localstack/localstack-toolkit-vscode/commit/28cefb75b59ed4fa7a9d6b73fbbc3ec250b91d1c))

## [1.16.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.15.0...v1.16.0) (2026-11-24)


### Features

* add missing telemetry for existing Toolkit interactions ([#352](https://github.com/localstack/localstack-toolkit-vscode/issues/352)) ([568c1d9](https://github.com/localstack/localstack-toolkit-vscode/commit/568c1d9d7e082c84d136c0ef5342991172ba53aa))
* **deps:** bump @localstack/appinspector-ui to 1.0.223 ([51e7933](https://github.com/localstack/localstack-toolkit-vscode/commit/51e79334cce0b344c462ca11567f5b607e1e53f3))
* report CloudFormation, CDK and SAM findings in the Unsupported IaC Resources view ([#343](https://github.com/localstack/localstack-toolkit-vscode/issues/343)) ([b176447](https://github.com/localstack/localstack-toolkit-vscode/commit/b17644733b54991757277dc91525a863a51188c8))


### Bug Fixes

* **flakey CI:** open unsupported-resource findings already on their line ([#354](https://github.com/localstack/localstack-toolkit-vscode/issues/354)) ([a6e804d](https://github.com/localstack/localstack-toolkit-vscode/commit/a6e804dea4c362373d9a906b85c7147d24c33ad3))

## [1.15.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.14.0...v1.15.0) (2026-11-19)


### Features

* **app-inspector:** show the context menu on selected text ([#344](https://github.com/localstack/localstack-toolkit-vscode/issues/344)) ([b67e3c8](https://github.com/localstack/localstack-toolkit-vscode/commit/b67e3c8a1faa40285f18fe5da055941d93a6a0c9))
* navigate to IaC resources LocalStack doesn't support ([#335](https://github.com/localstack/localstack-toolkit-vscode/issues/335)) ([480c6d5](https://github.com/localstack/localstack-toolkit-vscode/commit/480c6d572d96c2e2e9e111a10ce81b4f548696ac))


### Bug Fixes

* **app-inspector:** show the webview context menu only on editable text ([#338](https://github.com/localstack/localstack-toolkit-vscode/issues/338)) ([dc15c23](https://github.com/localstack/localstack-toolkit-vscode/commit/dc15c2336ee5674f8e6847a66ea8fefb4f8cf692))
* **ci:** stop running lstk binaries while fetching them ([#305](https://github.com/localstack/localstack-toolkit-vscode/issues/305)) ([bfd473d](https://github.com/localstack/localstack-toolkit-vscode/commit/bfd473d0e87c2a32cd2c18f72eb376057a3ad80e))
* **e2e:** launch VS Code on macOS by overriding @vscode/test-electron ([#334](https://github.com/localstack/localstack-toolkit-vscode/issues/334)) ([46513ef](https://github.com/localstack/localstack-toolkit-vscode/commit/46513eff8cdf0be2e85dc75f118beb163c69c8e2))
* load App Inspector's spans worker from its own file ([#312](https://github.com/localstack/localstack-toolkit-vscode/issues/312)) ([48b647f](https://github.com/localstack/localstack-toolkit-vscode/commit/48b647ffe9f1eb7fd967fd84c2266f23f9a26881))

## [1.14.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.13.0...v1.14.0) (2026-10-02)


### Features

* offer to deploy the workspace's IaC to LocalStack ([#285](https://github.com/localstack/localstack-toolkit-vscode/issues/285)) ([79605e2](https://github.com/localstack/localstack-toolkit-vscode/commit/79605e291bc239b2c3bde3ea630715b529799998))

## [1.13.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.12.0...v1.13.0) (2026-09-24)


### Features

* bundle lstk's bundled extensions in the VSIX ([#297](https://github.com/localstack/localstack-toolkit-vscode/issues/297)) ([83b1daf](https://github.com/localstack/localstack-toolkit-vscode/commit/83b1dafbef61a8820ea260d0bdc956fe2fb90df6))

## [1.12.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.11.0...v1.12.0) (2026-09-23)


### Features

* add a refresh button to the Instances view ([#261](https://github.com/localstack/localstack-toolkit-vscode/issues/261)) ([d7a6dd7](https://github.com/localstack/localstack-toolkit-vscode/commit/d7a6dd7ffbe907f2d25c2b63aa38bd9635a05bc3))
* **lstk:** add Login and Logout commands ([#246](https://github.com/localstack/localstack-toolkit-vscode/issues/246)) ([91e0d1f](https://github.com/localstack/localstack-toolkit-vscode/commit/91e0d1f673fde0bbd2e794bd0a7e159cd43b4aa2))
* **lstk:** implement `LocalStack: Edit Configuration` command ([#245](https://github.com/localstack/localstack-toolkit-vscode/issues/245)) ([e938647](https://github.com/localstack/localstack-toolkit-vscode/commit/e9386473d6db8fe42ef2bbcfd777e565350d620f))
* **lstk:** bundle the lstk CLI with the extension, no separate install needed ([#240](https://github.com/localstack/localstack-toolkit-vscode/issues/240)) ([7ce913e](https://github.com/localstack/localstack-toolkit-vscode/commit/7ce913eff26b4e8c251b8b1642288687ff7fbee1))


### Bug Fixes

* add Start/Stop to the instance row's context menu ([#274](https://github.com/localstack/localstack-toolkit-vscode/issues/274)) ([0298b9a](https://github.com/localstack/localstack-toolkit-vscode/commit/0298b9a8df732f3c811b07bc3da8aca6c4fcbd50))
* clearer start errors and correct stale status after Docker dies ([#263](https://github.com/localstack/localstack-toolkit-vscode/issues/263)) ([f03ee0d](https://github.com/localstack/localstack-toolkit-vscode/commit/f03ee0d08109822b390b434d02765b5ffb1bbc6c))
* don't flag setup as an error once LocalStack is running ([#290](https://github.com/localstack/localstack-toolkit-vscode/issues/290)) ([fa48ddb](https://github.com/localstack/localstack-toolkit-vscode/commit/fa48ddb516abbda523d75aa0b77e8676017ad17f))
* don't treat logged-out as setup-required ([#273](https://github.com/localstack/localstack-toolkit-vscode/issues/273)) ([c6cea5e](https://github.com/localstack/localstack-toolkit-vscode/commit/c6cea5e92efa748ff7aaa274cef61e8f15cfa6c9))
* handle missing auth token and a StringDecoder crash on start ([#293](https://github.com/localstack/localstack-toolkit-vscode/issues/293)) ([edb2cec](https://github.com/localstack/localstack-toolkit-vscode/commit/edb2cec9a9908eecfd12d13e0ef0a27d1b639eaa))
* let users stop LocalStack when it's stuck starting ([#288](https://github.com/localstack/localstack-toolkit-vscode/issues/288)) ([7629810](https://github.com/localstack/localstack-toolkit-vscode/commit/76298103a5ace4766407d119948f60fcd30d6294))
* never delete the legacy auth.json file on logout ([#277](https://github.com/localstack/localstack-toolkit-vscode/issues/277)) ([dfe96a6](https://github.com/localstack/localstack-toolkit-vscode/commit/dfe96a654f255f841ec6d71b742e95baf97423e1))
* pass the real LocalStack endpoint to App Inspector ([#260](https://github.com/localstack/localstack-toolkit-vscode/issues/260)) ([ea602ae](https://github.com/localstack/localstack-toolkit-vscode/commit/ea602ae8a46d7daaebd889d54a1e56ec4da5cb9c))
* prevent overlapping resource refreshes from showing stale status ([#289](https://github.com/localstack/localstack-toolkit-vscode/issues/289)) ([def4341](https://github.com/localstack/localstack-toolkit-vscode/commit/def4341c87ce1d6c84ed08ee5f1242021422d6ad))
* read port from config.toml for LocalStack endpoint ([#259](https://github.com/localstack/localstack-toolkit-vscode/issues/259)) ([b933f5b](https://github.com/localstack/localstack-toolkit-vscode/commit/b933f5bc60ff5c6a3aad8e7afd9bb0a70c83da36))
* refresh the instance endpoint's port on status changes ([#294](https://github.com/localstack/localstack-toolkit-vscode/issues/294)) ([a628ece](https://github.com/localstack/localstack-toolkit-vscode/commit/a628ece4d120dc1c8a1605e83f4f5a02c2e690a7))
* show only login or logout button at a time ([#269](https://github.com/localstack/localstack-toolkit-vscode/issues/269)) ([c9aa438](https://github.com/localstack/localstack-toolkit-vscode/commit/c9aa4380c7487184cf6360557d04a9cd8855dc41))
* status bar staying red after setup is actually complete ([#295](https://github.com/localstack/localstack-toolkit-vscode/issues/295)) ([de1a469](https://github.com/localstack/localstack-toolkit-vscode/commit/de1a4698723e95babd740daafcb0d5795e7b9389))
* stop docker-events retry storm and clarify PATH errors on Windows ([#276](https://github.com/localstack/localstack-toolkit-vscode/issues/276)) ([2d517e1](https://github.com/localstack/localstack-toolkit-vscode/commit/2d517e1263e10aef19fbaaf30abe6664ff0d196e))
* show more detailed errors when stopping fails ([#265](https://github.com/localstack/localstack-toolkit-vscode/issues/265)) ([dddaf7c](https://github.com/localstack/localstack-toolkit-vscode/commit/dddaf7cea74a3be17c0df05961518e5dd07a85ad))

## [1.11.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.10.0...v1.11.0) (2026-07-14)


### Features

* Integrate Resource Browsers ([#183](https://github.com/localstack/localstack-toolkit-vscode/issues/183)) ([2135d32](https://github.com/localstack/localstack-toolkit-vscode/commit/2135d327c2dda18b37e8bec9cac13936a5607bac))

## [1.10.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.9.1...v1.10.0) (2026-06-30)


### Features

* **deps:** bump localstack/appinspector-ui to 1.0.155 ([#190](https://github.com/localstack/localstack-toolkit-vscode/issues/190)) ([4c0a2e4](https://github.com/localstack/localstack-toolkit-vscode/commit/4c0a2e43f7829b35107aa906cc35778239015b57))

## [1.9.1](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.9.0...v1.9.1) (2026-06-26)


### Bug Fixes

* **app-inspector:** remove padding from webview to maximize real estate ([#187](https://github.com/localstack/localstack-toolkit-vscode/issues/187)) ([da8a19b](https://github.com/localstack/localstack-toolkit-vscode/commit/da8a19b9c8d6e249c4294014edc0a48458ef65f5))

## [1.9.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.8.0...v1.9.0) (2026-06-25)


### Features

* **deps:** bump localstack/appinspector-ui to 1.0.147 ([#185](https://github.com/localstack/localstack-toolkit-vscode/issues/185)) ([e8495e5](https://github.com/localstack/localstack-toolkit-vscode/commit/e8495e5150f2d52994f98405cce5daf33385ff32))

## [1.8.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.7.0...v1.8.0) (2026-06-25)


### Features

* **feat:** [App Inspector](https://docs.localstack.cloud/aws/capabilities/web-app/app-inspector/) now includes text search for spans, so users can search traces by ARN fragments, resource names, payload snippets, and other span text.

## [1.7.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.6.3...v1.7.0) (2026-05-21)


### Miscellaneous Chores

* release 1.7.0 ([62610d3](https://github.com/localstack/localstack-toolkit-vscode/commit/62610d357f90b8b67630d3b46c3b40eb56cc07c0))

## [1.6.3](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.6.2...v1.6.3) (2026-05-12)


### Bug Fixes

* **ci:** add --repo flag to gh commands in auto-merge workflow ([#174](https://github.com/localstack/localstack-toolkit-vscode/issues/174)) ([4d1e972](https://github.com/localstack/localstack-toolkit-vscode/commit/4d1e97257602f2eef9681af76709cc2021839ba8))

## [1.6.2](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.6.1...v1.6.2) (2026-05-07)


### Bug Fixes

* **ci:** specify pnpm version in publish jobs ([#169](https://github.com/localstack/localstack-toolkit-vscode/issues/169)) ([50ac5e0](https://github.com/localstack/localstack-toolkit-vscode/commit/50ac5e0846561d412b5abeabb9ff7e4333692f44))

## [1.6.1](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.6.0...v1.6.1) (2026-05-07)


### Bug Fixes

* **ci:** add missing pnpm setup in publish jobs ([#167](https://github.com/localstack/localstack-toolkit-vscode/issues/167)) ([08b1b5e](https://github.com/localstack/localstack-toolkit-vscode/commit/08b1b5ed1af30ec518b34d3f40fbebf3ed4c311a))

## [1.6.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.5.0...v1.6.0) (2026-05-07)


### Features

* sync App Inspector theme with VS Code color theme ([#152](https://github.com/localstack/localstack-toolkit-vscode/issues/152)) ([9dd7882](https://github.com/localstack/localstack-toolkit-vscode/commit/9dd78826b84973c4bb60895eb2a54b73bf9ab959))

## [1.5.0](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.4.2...v1.5.0) (2026-04-29)


### Features

* feat: add [App Inspector](https://blog.localstack.cloud/introducing-app-inspector)

## [1.4.2](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.4.1...v1.4.2) (2026-03-31)


### Bug Fixes

* release workflow publishing ([#109](https://github.com/localstack/localstack-toolkit-vscode/issues/109)) ([370d6c0](https://github.com/localstack/localstack-toolkit-vscode/commit/370d6c073020d6ecfe8c01f50f42f322b4d61bcd))

## [1.4.1](https://github.com/localstack/localstack-toolkit-vscode/compare/v1.4.0...v1.4.1) (2026-03-31)

- chore: use release-please (#106)

## 1.3.0 (2026-02-11)

- fix: localstack installation on ubuntu/i3 (#77)
- feat: support more vscode-flavored editors (#81)

## 1.2.8 (2025-11-19)

- chore: Bump glob to tackle CVE

## 1.2.7 (2025-11-11)

- fix: Handle license check accordingly

## 1.2.6 (2025-11-06)

- chore: Publishing from Github action

## 1.2.5 (2025-11-05) (pre-release)

- chore: Testing publishing from Github action

## 1.2.4 (2025-10-13)

- chore: Update dependencies

## 1.2.3 (2025-09-12)

- fix: Show LocalStack Setup Wizard pop-up only when setup is required

## 1.2.2 (2025-09-11)

- chore: Update repository URL
- chore: Add AWS Toolkit integration information

## 1.2.1 (2025-09-10)

- fix: Add proactive DNS resolution check in AWS config check to timely detect configuration drift
- fix: Add a missing telemetry field in `setup_ended` event
- chore: Substitute periodic checks with file watchers for LocalStack setup status.


## 1.2.0 (2025-09-09)

- feat: Always show `Start` and `Stop` commands if LocalStack CLI is available
- feat: Always display LocalStack instance status if LocalStack CLI is available
- feat: Use modals to improve the clarity of installation and authentication setup steps
- feat: Pre-fetch LocalStack docker image during setup wizard
- fix: Reduce LocalStack health check calls to a necessary minimum
- fix: Improve LocalStack endpoint detection in AWS profile config process
- fix: Invalid status when stopping LocalStack externally
- fix: Don't show start localstack if already started during setup
- chore: Improve logging DNS resolution failure
- chore: Update telemetry events
- chore: Remove preview badge

## 1.1.0 (2025-09-04)

- feat: Add LocalStack license activation step to the setup wizard
- fix: Add various correctness and speed improvements to LocalStack status tracker reporting
- fix: Prevent starting LocalStack if it is already running or stopping when it is not running
- chore: Add profiling traces to the output channel for the startup times of the extension and its plugins

## 1.0.2 (2025-09-02)

- fix: LocalStack status tracker reporting affected by Lambda function invocation

## 1.0.1 (2025-09-01)

- fix: Fix browser redirect in Localstack authentication
- fix: Update Extension Marketplace assets

## 1.0.0 (2025-09-01)

This release adds features to setup and manage LocalStack from within VS Code. Features from initial preview release have been removed.

- feature: Add LocalStack installation and configuration setup wizard
- feature: Add LocalStack status bar indicator
- feature: Add `Start` and `Stop` LocalStack commands
- breaking change: Remove deploy and invoke Lambda features

## 0.2.0 (2025-08-18)

- feature: Add CodeLens support for JavaScript and TypeScript Lambda functions
- improvement: Remove requirement to use `samlocal` CLI, now uses `sam` CLI directly
- fix: Improve SAM template detection, now handling AWS SAM sample applications
- chore: Update all dependencies to latest versions

## 0.1.1 (2023-07-13)

- Update README with marketplace link
- Add animated GIFs for features

## 0.1.0 (2023-07-13)

Initial preview release.

- Add feature deploy Lambda to LocalStack
- Add feature invoke Lambda in LocalStack
- Add Python CodeLens for triggering deploy and invoke commands
