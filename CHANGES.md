# Changes

Release notes for newer versions are in [GitHub Releases](https://github.com/mochify-js/driver-webdriver/releases).

## 3.0.0

### Breaking changes

- [`5b7849c`](https://github.com/mochify-js/driver-webdriver/commit/5b7849c0eb7f5822075dd0ca6d2cb450597f430a)
  Require a newer Node.js version. Upgrade Node.js before you install this release:
  - Node.js 22: 22.23.4 or later
  - Node.js 24: 24.22.1 or later
  - Node.js 26: 26.12.1 or later
  - Node.js 23 and 25 are no longer supported.

### Changes

- [`c4bbeb7`](https://github.com/mochify-js/driver-webdriver/commit/c4bbeb71c40c4d6f820e648c16109a4c21f61ed2)
  Upgrade `webdriver` from 9 to 10.

[All commits since 2.0.0](https://github.com/mochify-js/driver-webdriver/compare/v2.0.0...v3.0.0)

_Released by Yashar Fakhari on 2026-12-22._

## 2.0.0

- [`ebdea67`](https://github.com/mochify-js/driver-webdriver/commit/ebdea670924912f0706e07658a50b8607e6556af)
  chore: update dependencies (Yashar Fakhari)
    >
    > @mochify/mochify (peer): 1.0.1 -> 2.0.0
    >
    > mocha (dev): 11.8.0 -> 12.0.0-rc.6
    >
- [`1e007da`](https://github.com/mochify-js/driver-webdriver/commit/1e007da45f669cdef47163db3f9732a6fffd290c)
  chore(deps-dev): upgrade typescript to 7.0.2, drop @studio/tsconfig (Yashar Fakhari)
    >
    > @studio/tsconfig capped typescript at ^5, blocking the upgrade. Its
    > settings are now inlined in tsconfig.json (Node 22+, nodenext), with
    > tsconfig.pack.json and test/tsconfig.types-check.json extending it
    > locally.
    >
- [`6214e4e`](https://github.com/mochify-js/driver-webdriver/commit/6214e4e0762d0c760bca27a012855957604047fc)
  chore: update dependencies (Yashar Fakhari)
    >
    > eslint (dev): 9.39.2 -> 10.9.1
    > @studio/eslint-config (dev): 8.0.1 -> 9.0.1
    >
- [`a2baa02`](https://github.com/mochify-js/driver-webdriver/commit/a2baa02c635eab4102e7a0c24114d5c6de460386)
  chore(deps-dev): bump mocha from 11.7.5 to 11.8.0 (#72) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`a38d814`](https://github.com/mochify-js/driver-webdriver/commit/a38d814692e781f4a8104410103dc3ed0a95e43d)
  chore(deps-dev): bump lint-staged from 17.2.0 to 17.3.0 (#71) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`88f997e`](https://github.com/mochify-js/driver-webdriver/commit/88f997eedd2e81442de5212071db118cca7279c0)
  chore(deps-dev): bump @types/node from 26.1.2 to 26.2.0 (#70) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`fc8d453`](https://github.com/mochify-js/driver-webdriver/commit/fc8d453e7395a14f087dd8f4a04acbd5bdd8f574)
  chore(deps): bump webdriver from 9.27.2 to 9.31.2 (#73) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`1d5c521`](https://github.com/mochify-js/driver-webdriver/commit/1d5c521238608e0fea2bd9ba51f38b412f84b158)
  ci: use NodeJs 22+; fix dependabot run issues (Yashar Fakhari)
- [`7e077ec`](https://github.com/mochify-js/driver-webdriver/commit/7e077ec1d5026071bcdffb7e91b6ce6405a018bc)
  chore(deps-dev): bump @types/node from 26.0.1 to 26.1.2 (#67) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`cb19450`](https://github.com/mochify-js/driver-webdriver/commit/cb194502b704dd2aa23e00b2c7e360c9541dd2b7)
  chore(deps-dev): bump c8 from 11.0.0 to 12.0.0 (#66) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`ce1e4b5`](https://github.com/mochify-js/driver-webdriver/commit/ce1e4b5302d06478538956dc4aae256d94e2ddf2)
  chore(deps-dev): bump lint-staged from 16.4.0 to 17.2.0 (#69) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`9a61eef`](https://github.com/mochify-js/driver-webdriver/commit/9a61eef5329d05d57ce5752287267a34969c2be2)
  chore(deps-dev): bump prettier from 3.8.1 to 3.9.6 (#64) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`6e3f084`](https://github.com/mochify-js/driver-webdriver/commit/6e3f0843bc535c5ce8ceacc044b8e8a007f30461)
  chore(deps): bump actions/checkout from 6 to 7 (#62) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`4de22f3`](https://github.com/mochify-js/driver-webdriver/commit/4de22f31d8b82bb6bc6ee60354bbcc5703ec9984)
  chore(deps-dev): bump @types/node from 25.9.1 to 26.0.1 (#57) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`62a0e2e`](https://github.com/mochify-js/driver-webdriver/commit/62a0e2e06966f6c2e56471c57921ed61d3958dbf)
  chore(deps-dev): bump @types/node from 25.6.0 to 25.9.1 (#56) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`6a25337`](https://github.com/mochify-js/driver-webdriver/commit/6a253376f68a4aeef1410f2b1559d714154b1165)
  chore(deps): bump webdriver from 9.27.1 to 9.27.2 (#52) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`9961b65`](https://github.com/mochify-js/driver-webdriver/commit/9961b65f5887645a525f1a4f12623553c17ca963)
  chore(deps): bump webdriver from 9.27.0 to 9.27.1 (#51) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`bd61d2c`](https://github.com/mochify-js/driver-webdriver/commit/bd61d2c30fcc0f39515db9079b69492469419bb7)
  chore(deps-dev): bump @types/node from 25.5.0 to 25.6.0 (#49) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`9bdcdbb`](https://github.com/mochify-js/driver-webdriver/commit/9bdcdbbe3efcd7835280fe3d2da1a4320a8bb92d)
  chore(deps-dev): bump lint-staged from 16.3.0 to 16.4.0 (#45) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`c89eecb`](https://github.com/mochify-js/driver-webdriver/commit/c89eecb0c34b915d14bb9205ea0c7dae73658e24)
  chore(deps): bump webdriver from 9.24.0 to 9.27.0 (#43) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`49cfb2d`](https://github.com/mochify-js/driver-webdriver/commit/49cfb2d6ca3394d9b36cb7118c121186fb704e23)
  chore(deps-dev): bump @types/node from 25.3.3 to 25.5.0 (#40) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`999eac6`](https://github.com/mochify-js/driver-webdriver/commit/999eac6a7428452d178a68540d01d49f44e197a6)
  chore(deps-dev): bump @sinonjs/referee-sinon from 12.0.0 to 12.0.1 (#41) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`91b1446`](https://github.com/mochify-js/driver-webdriver/commit/91b14465a4ff4ff05c4cd54b80935c491cd44b47)
  chore(deps-dev): bump c8 from 10.1.3 to 11.0.0 (#38) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`d92bb0e`](https://github.com/mochify-js/driver-webdriver/commit/d92bb0ef8a7d7054f2691f1e30a90e73b03d1691)
  chore(deps-dev): bump lint-staged from 16.2.7 to 16.3.0 (#35) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`a02c395`](https://github.com/mochify-js/driver-webdriver/commit/a02c3953f68b914f48456d958f3b49d002c0f763)
  chore(deps-dev): bump prettier from 3.7.4 to 3.8.1 (#32) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`1968139`](https://github.com/mochify-js/driver-webdriver/commit/196813983ce1e0edd81e1dd6d80a421c61220100)
  chore(deps): bump webdriver from 9.23.2 to 9.24.0 (#36) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`ab31fdc`](https://github.com/mochify-js/driver-webdriver/commit/ab31fdcc6cbc81be19ddc5bb36d4a5ba150bf172)
  chore(deps-dev): bump @types/node from 25.1.0 to 25.3.3 (#37) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`ae06106`](https://github.com/mochify-js/driver-webdriver/commit/ae06106a294e633e1077257fceb8a52ca4640d6b)
  chore(deps-dev): bump rimraf from 6.1.2 to 6.1.3 (#34) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`a55ff4e`](https://github.com/mochify-js/driver-webdriver/commit/a55ff4ed859a00af09830e829056e883efcb218d)
  chore(deps-dev): bump @types/node from 25.0.3 to 25.1.0 (#33) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`506c61a`](https://github.com/mochify-js/driver-webdriver/commit/506c61adeb27537a5b4f71564bd3e98cc8dc1b71)
  chore(deps): bump webdriver from 9.22.0 to 9.23.2 (#31) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`bb34689`](https://github.com/mochify-js/driver-webdriver/commit/bb34689564cab4bc09cdd4a130e79c0b9c599fc3)
  chore(deps): bump actions/checkout from 5 to 6 (#30) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`eac3772`](https://github.com/mochify-js/driver-webdriver/commit/eac3772979e11722ce63341f79d45f7dc0b02d7a)
  chore(deps): bump actions/setup-node from 5 to 6 (#29) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`bff9545`](https://github.com/mochify-js/driver-webdriver/commit/bff95455f3ff4d5eaf460a138b5b2863803ccd6a)
  chore(deps-dev): bump @types/node from 24.10.1 to 25.0.3 (#27) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`76f7200`](https://github.com/mochify-js/driver-webdriver/commit/76f720044e71a70554520569bfbc3d96f8804c26)
  chore(deps-dev): bump prettier from 3.7.3 to 3.7.4 (#28) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`8c1f42a`](https://github.com/mochify-js/driver-webdriver/commit/8c1f42aaf723a44e0532a6b2b752ac454b828063)
  chore(deps): bump webdriver from 9.21.0 to 9.22.0 (#26) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`f34e495`](https://github.com/mochify-js/driver-webdriver/commit/f34e495fb468a64cd9162c36f8d98b4fae5f0446)
  chore(deps-dev): bump eslint from 9.39.1 to 9.39.2 (#25) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`74e6332`](https://github.com/mochify-js/driver-webdriver/commit/74e633257aa653882f5570b9f2050e26d8cd5a8a)
  chore(deps-dev): bump lint-staged from 16.2.6 to 16.2.7 (#23) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`6eb5cc8`](https://github.com/mochify-js/driver-webdriver/commit/6eb5cc855d8102139eb10a5dda6cf7ffd4ba1341)
  chore(deps-dev): bump rimraf from 6.1.0 to 6.1.2 (#20) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`447137b`](https://github.com/mochify-js/driver-webdriver/commit/447137b6b6374c3f069aa6ada920d1ce5695ade8)
  chore(deps-dev): bump eslint from 9.39.0 to 9.39.1 (#21) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`58274c9`](https://github.com/mochify-js/driver-webdriver/commit/58274c94c0cd663b942eecf8b94e6ac5ac96de7f)
  chore(deps-dev): bump prettier from 3.6.2 to 3.7.3 (#22) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`164106f`](https://github.com/mochify-js/driver-webdriver/commit/164106f96c0be914fe2533ae5dbe663333aab9eb)
  chore(deps-dev): bump @types/node from 24.9.2 to 24.10.1 (#18) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`505762e`](https://github.com/mochify-js/driver-webdriver/commit/505762ebb4c151cc05a465b033eeafa454bf04bf)
  chore(deps): bump webdriver from 9.20.0 to 9.21.0 (#24) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`b2e5363`](https://github.com/mochify-js/driver-webdriver/commit/b2e5363ed3d98a971deddc1dd00c59f70ae1853f)
  chore(deps-dev): bump mocha from 11.7.4 to 11.7.5 (#19) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`615521d`](https://github.com/mochify-js/driver-webdriver/commit/615521de252c9816c68dbf0c4f5afd4d163db2bb)
  chore(deps-dev): bump lint-staged from 16.1.5 to 16.2.6 (#15) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`6df28df`](https://github.com/mochify-js/driver-webdriver/commit/6df28df814f2c211dd35bbae7cfea43de3035fd4)
  chore(deps-dev): bump mocha from 11.7.3 to 11.7.4 (#17) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`e80b07c`](https://github.com/mochify-js/driver-webdriver/commit/e80b07cf0324f64c5642f6440440e8f6275c2e79)
  chore(deps-dev): bump rimraf from 6.0.1 to 6.1.0 (#16) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`4e37c2b`](https://github.com/mochify-js/driver-webdriver/commit/4e37c2b18e16a423f2b4b32c2bbb9bc57754708f)
  chore(deps-dev): bump eslint from 9.36.0 to 9.39.0 (#14) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`2298621`](https://github.com/mochify-js/driver-webdriver/commit/22986218db3630927292f304c42142ac7976cadc)
  chore(deps-dev): bump @types/node from 24.6.1 to 24.9.2 (#13) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`ac86b82`](https://github.com/mochify-js/driver-webdriver/commit/ac86b8275846a6e7cabd96fa23c24344368e9132)
  chore(deps): bump actions/setup-node from 4 to 5 (#12) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`98ef111`](https://github.com/mochify-js/driver-webdriver/commit/98ef1119ff5257ba591ab4fc3ff7e9925ec43997)
  chore(deps-dev): bump typescript from 5.9.2 to 5.9.3 (#10) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`bef870d`](https://github.com/mochify-js/driver-webdriver/commit/bef870d6077df134304a8bf12bce13228b316c1c)
  chore(deps): bump webdriver from 9.19.2 to 9.20.0 (#9) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`d8374dd`](https://github.com/mochify-js/driver-webdriver/commit/d8374dd9e34d3561f5373eaf414052417ef25139)
  chore(deps-dev): bump mocha from 11.7.1 to 11.7.3 (#8) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`32f13b9`](https://github.com/mochify-js/driver-webdriver/commit/32f13b9c003a8bc166d67701ab6700c2bfac03f3)
  chore(deps-dev): bump eslint from 9.34.0 to 9.36.0 (#7) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`3000fbe`](https://github.com/mochify-js/driver-webdriver/commit/3000fbee35930dda42d2447f72705f7ba57bac62)
  chore(deps-dev): bump @types/node from 24.3.0 to 24.6.1 (#6) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`59b1188`](https://github.com/mochify-js/driver-webdriver/commit/59b11882c169c13c9b042b85b2c76fc1decad1eb)
  chore(deps-dev): bump eslint from 9.33.0 to 9.34.0 (#5) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`6b75293`](https://github.com/mochify-js/driver-webdriver/commit/6b752933cd005fa93867129740ec621c0f86d3de)
  chore(deps): bump webdriver from 9.19.1 to 9.19.2 (#4) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

_Released by Yashar Fakhari on 2026-08-25._

## 1.0.0

- [`f225c5f`](https://github.com/mochify-js/driver-webdriver/commit/f225c5fcd1344442b8af9ba3c344e4f0ecfad606)
  ci: add c8 code coverage and Dependabot configs (Yashar Fakhari)
- [`07bcd5d`](https://github.com/mochify-js/driver-webdriver/commit/07bcd5dbe3c13ebb40effc7e7a4c3f6430775a07)
  chore: Update dependencies and Github workflow (Yashar Fakhari)
    >
    > - Upgrade ESLint to v9.33.0
    >   - Add eslint.config.js as the flat config
    >   - Upgrade @studio/eslint-config to v8.0.1 for the studio eslint configs
    > - Upgrade husky to v9
    >   - Remove deprecated script code from Husky pre-commit script
    > - Upgrade other dependencies
    > - Update NodeJS engine requirement to NodeJS 20+
    > - Update GitHub workflow
    >   - Add read-only permissions
    >   - Update to Node.js 20/22 matrix

_Released by Yashar Fakhari on 2025-08-16._

## 0.2.1

- [`2dc997d`](https://github.com/mochify-js/driver-webdriver/commit/2dc997de45bb6423f7f624f0e00b493b08032a45)
  Add mochify v0.5.0 as peer
- [`b0712c4`](https://github.com/mochify-js/driver-webdriver/commit/b0712c4a9f38e33294f7f861ec1cee681967beee)
  Add sleep to wait for Selenium
- [`fbd88ab`](https://github.com/mochify-js/driver-webdriver/commit/fbd88abe442229b633ce315e1790597134864d41)
  Ping selenium server before running integration test
- [`935c71b`](https://github.com/mochify-js/driver-webdriver/commit/935c71b7c8063ead55227cdd0ae44d03b9e02301)
  Add GitHub action

_Released by [Maximilian Antoni](https://github.com/mantoni) on 2023-12-27._

## 0.2.0

- Initial release

_Released by [Maximilian Antoni](https://github.com/mantoni) on 2023-12-24._
