# Changelog

All notable changes to this project are documented in this file. See
[Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [1.4.1](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/compare/1.4.0...1.4.1) (2026-12-21)


### Bug Fixes

* Re-enable Ubuntu 24 support ([#15](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/15)) ([c71bb2e](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/c71bb2e1e7682b1830da221d254a3a3ba34b9c47))

# [1.4.0](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/compare/1.3.0...1.4.0) (2026-11-11)


### Features

* Extend minimal data retention policy ([#14](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/14)) ([7200013](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/720001374a33c6b56ed1650bb8e7807674dcc5c7))

# [1.3.0](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/compare/1.2.0...1.3.0) (2026-11-09)


### Features

* Enable user-defined data cleanup schedule ([#13](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/13)) ([b63fa2d](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/b63fa2d5bde0b886022dcbaf93736f5d51959281))

# [1.2.0](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/compare/1.1.1...1.2.0) (2026-11-09)


### Features

* Readiness probe measures reception based on lastest 24h logs ([#12](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/12)) ([ed24299](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/ed2429990671ee06816c1e8dfe19c083e2f5cb88))

## [1.1.1](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/compare/1.1.0...1.1.1) (2026-09-24)


### Bug Fixes

*  Readiness probe, ensure idemptency and log writeout for TER-4 and TER-5  ([#11](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/11)) ([d4dd8f3](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/d4dd8f3258ef0613f4a7f9d287bc6fcffc6b5e5b))

# [1.1.0](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/compare/1.0.2...1.1.0) (2026-09-17)


### Features

* Configure TER-4 and TER-5 relays by default ([#10](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/10)) ([049a56c](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/049a56c9e39acc5b7e4d0d8bc15825de69fb5433))

## [1.0.2](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/compare/1.0.1...1.0.2) (2026-07-17)


### Bug Fixes

* Remove version pinning and generate SBOM automatically ([#8](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/8)) ([f549b9d](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/f549b9dea5e70d46c49976109957c5529122ef45))

## [1.0.1](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/compare/1.0.0...1.0.1) (2026-07-17)


### Bug Fixes

* Run log cleanup as root to ensure deletion permissions ([#7](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/7)) ([307d431](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/307d43168d1ae74094951021cfc07cbfe2628835))

# 1.0.0 (2026-04-17)


### Bug Fixes

* Client config for TER-3 relay missing in AMT 2.0-2 ([c04e33e](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/c04e33e0dd177642751aa208e9caf1cb4bb49efe))


### Features

* Add user input validation ([00d37d8](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/00d37d81b2109b8288acf83e64a33cf39c205c4a))
* Configure networking for AMT stable connectivity ([c9736d4](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/c9736d414d737afd4aba694450a3e9ad0ddbc3f5))
* Configure, enable and start core services ([f359b82](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/f359b821807eeb63dcdf0315544fc68a13e1fef2))
* Designated local linux user to run client applications ([18fc11f](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/18fc11f4ffe9788d703e0103827cd79d2a550f29))
* Install eumetcast core dependencies ([429bdf4](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/429bdf421badff2f00af44e37f50865e1fdc38dd))
* Install general dependencies ([e6aab5f](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/e6aab5f71c2952e289e9b850f684ee748e885718))
* Linux distro check to ensure deployment on Ubuntu 22 only ([43e6c3f](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/43e6c3ff2b67c967c0ba18db86e0aa036c0e1adc))
* List installed package versions ([f8b8d6a](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/f8b8d6a80d6177a798edeec0dcf292b82a20550a))
* Overwrite Tellicast service configuration ([e403f79](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/e403f793697d8174e9416b0012c132ac4b1cdb35))
* Pin packages versions ([cb39331](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/cb393315d1b3e6464c2d1b89c7015d2f1462bdaa))
* Probe for readiness ([dbb490e](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/dbb490e0d5b22aa7e3349743fd733018f9612086))
* Pull eumetcast core dependencies ([b72cddd](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/b72cddd3e60862a3f29ba975a897f07d685465fa))
* Pull latest dependency versions from designated sources ([#1](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/issues/1)) ([22549de](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/22549deae812ee4b268b3f6a6bbd4cea241ce83c))
* Schedule file system cleanup jobs for quality of life ([e9981a0](https://github.com/ewcloud/ewc-ansible-role-eumetcast-terrestrial-amt/commit/e9981a056cafa9c341c7dea4eb87019ee753b863))
