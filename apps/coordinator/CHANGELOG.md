# Changelog

## 1.20.1

### Patch Changes

- [#553](https://github.com/caravan-bitcoin/caravan/pull/553) [`178b520`](https://github.com/caravan-bitcoin/caravan/commit/178b5203a9346074148cd09d1b32d02bf8701820) Thanks [@jpcummins](https://github.com/jpcummins)! - Upgrade `@trezor/connect-web` from 9.6 to 10.0.1. Trezor stops supporting Connect 9 on December 31, 2026 (https://connect.trezor.io/9/changelog/).

  Connect 10 routes every Trezor call through Trezor Suite: the Suite desktop app (26.7.2+) over a localhost WebSocket, or Trezor Suite Web in a popup on Chromium-based browsers. The Trezor Connect popup and the standalone Trezor Bridge are gone, so Firefox and Safari users need Suite desktop.

  Breaking changes for apps that use `@caravan/wallets`:

  - If you set a Content Security Policy, allow `ws://127.0.0.1:21335` in `connect-src` (for Suite desktop) and `https://suite.trezor.io` in `frame-src` (for Suite Web's bootstrap iframe). A `Cross-Origin-Opener-Policy` of `same-origin` breaks the Suite Web popup; use `same-origin-allow-popups` instead.
  - `TREZOR_CONNECT_URL` (and its `REACT_APP_`/`VITE_` variants) is no longer read. Connect 10 has no `connectSrc` setting.
  - TrezorConnect is now initialized on the first Trezor interaction instead of at import time, so the browser's local network access prompt only appears for users who use a Trezor. If the user blocks that prompt, Trezor interactions use Trezor Suite Web instead of failing.

  Errors thrown by Trezor interactions now carry the TrezorConnect error `code` (e.g. `Browser_LocalNetworkPermissionMissing`), and interaction messages now refer to Trezor Suite instead of the Trezor Connect window.

- Updated dependencies [[`178b520`](https://github.com/caravan-bitcoin/caravan/commit/178b5203a9346074148cd09d1b32d02bf8701820)]:
  - @caravan/wallets@2.0.0

## 1.20.0

### Minor Changes

- [#517](https://github.com/caravan-bitcoin/caravan/pull/517) [`8e75811`](https://github.com/caravan-bitcoin/caravan/commit/8e7581115b8289b6dce4954f732d59d722884ea7) Thanks [@cc-unchained](https://github.com/cc-unchained)! - Add bitcoinjs-lib v6 utilities for identifying the public key behind each signature in finalized P2SH, P2SH-P2WSH, and P2WSH multisig transaction inputs.

- [#511](https://github.com/caravan-bitcoin/caravan/pull/511) [`948c273`](https://github.com/caravan-bitcoin/caravan/commit/948c2730ad519780dbfb257efe8ee3f9dcfd70f1) Thanks [@bucko13](https://github.com/bucko13)! - Add a message-signing category to the `/#/test` keystore test suite, exercising per-cosigner BIP-137 signing on Ledger, Trezor, Jade, and Coldcard. Includes a new Coldcard SD-card UX (download request `.txt`, upload signed `.txt`) and a `ColdcardTextReader` for the signed-message file.

### Patch Changes

- [#538](https://github.com/caravan-bitcoin/caravan/pull/538) [`ddd399e`](https://github.com/caravan-bitcoin/caravan/commit/ddd399e7418bd28057693fa4cc88c2c8e8d1110f) Thanks [@Shadouts](https://github.com/Shadouts)! - Fixes test #8 by adding the required fixture.

- Updated dependencies [[`8e75811`](https://github.com/caravan-bitcoin/caravan/commit/8e7581115b8289b6dce4954f732d59d722884ea7), [`2303478`](https://github.com/caravan-bitcoin/caravan/commit/2303478cbf7e15d85326e2d1d5eaa528e43bebec), [`9e10c2b`](https://github.com/caravan-bitcoin/caravan/commit/9e10c2ba17400ee800565358fe78c3e496309be3)]:
  - @caravan/transactions@1.1.0
  - @caravan/bitcoin@0.4.7
  - @caravan/wallets@1.0.0
  - @caravan/psbt@2.1.2

## 1.19.2

### Patch Changes

- [#471](https://github.com/caravan-bitcoin/caravan/pull/471) [`84b9b74`](https://github.com/caravan-bitcoin/caravan/commit/84b9b74bab069e1117392994c678afb058e7a7b8) Thanks [@RIYAKUMARI001](https://github.com/RIYAKUMARI001)! - Fix pending transaction tracking for transactions without change outputs (e.g., "MAX" sends).

- [#518](https://github.com/caravan-bitcoin/caravan/pull/518) [`5481629`](https://github.com/caravan-bitcoin/caravan/commit/5481629b5e63ff1f4e7e01c405637e571d9521a2) Thanks [@Shadouts](https://github.com/Shadouts)! - Updated some docker build dependencies

- Updated dependencies [[`0e5cce8`](https://github.com/caravan-bitcoin/caravan/commit/0e5cce8f6aa20499122491b2fd2d00bf992912b1)]:
  - @caravan/clients@1.0.5

## 1.19.1

### Patch Changes

- [#502](https://github.com/caravan-bitcoin/caravan/pull/502) [`f529483`](https://github.com/caravan-bitcoin/caravan/commit/f529483c859b3068f2f676d9bbf0d6d0f2ed7af1) Thanks [@bucko13](https://github.com/bucko13)! - Update direct dependency versions and remove unused axios declarations.

- Updated dependencies [[`9b139f3`](https://github.com/caravan-bitcoin/caravan/commit/9b139f3c2b8b6a9f8fa2e77b425883d773fb46db), [`f529483`](https://github.com/caravan-bitcoin/caravan/commit/f529483c859b3068f2f676d9bbf0d6d0f2ed7af1)]:
  - @caravan/wallets@0.10.1
  - @caravan/clients@1.0.4

## 1.19.0

### Minor Changes

- [#468](https://github.com/caravan-bitcoin/caravan/pull/468) [`f7077e8`](https://github.com/caravan-bitcoin/caravan/commit/f7077e893ce1dc4ad14f43fa61726ea90137577e) Thanks [@cc-unchained](https://github.com/cc-unchained)! - BCUR2 support for wallet registration and address confirmation.

### Patch Changes

- Updated dependencies [[`f7077e8`](https://github.com/caravan-bitcoin/caravan/commit/f7077e893ce1dc4ad14f43fa61726ea90137577e)]:
  - @caravan/wallets@0.10.0

## 1.18.3

### Patch Changes

- [#445](https://github.com/caravan-bitcoin/caravan/pull/445) [`7c97bdc`](https://github.com/caravan-bitcoin/caravan/commit/7c97bdcb9b8d47e6a70b9755eb518b6108aae653) Thanks [@Shadouts](https://github.com/Shadouts)! - update some packages

- Updated dependencies [[`7c97bdc`](https://github.com/caravan-bitcoin/caravan/commit/7c97bdcb9b8d47e6a70b9755eb518b6108aae653), [`7c97bdc`](https://github.com/caravan-bitcoin/caravan/commit/7c97bdcb9b8d47e6a70b9755eb518b6108aae653)]:
  - @caravan/bip32@1.0.4
  - @caravan/bitcoin@0.4.5
  - @caravan/clients@1.0.3
  - @caravan/health@1.0.1
  - @caravan/psbt@2.1.0
  - @caravan/wallets@0.9.5
  - @caravan/typescript-config@0.0.2

## 1.18.2

### Patch Changes

- [#441](https://github.com/caravan-bitcoin/caravan/pull/441) [`76773ed`](https://github.com/caravan-bitcoin/caravan/commit/76773edb584d9f16db7c94ce7fe2ef231fc691a8) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - Fixed the minimumCPFPFee calculation bug and UX details

- Updated dependencies [[`8af88d7`](https://github.com/caravan-bitcoin/caravan/commit/8af88d78f628b2730ee9201a210a9bca1e837974)]:
  - @caravan/bitcoin@0.4.4
  - @caravan/wallets@0.9.4
  - @caravan/psbt@2.0.5

## 1.18.1

### Patch Changes

- [#439](https://github.com/caravan-bitcoin/caravan/pull/439) [`8b666ec`](https://github.com/caravan-bitcoin/caravan/commit/8b666ecd201f1e6987cba017f6dd99705454da8e) Thanks [@cc-unchained](https://github.com/cc-unchained)! - Added `deriveXpubToPath` function for BIP32 key derivation and enhanced BCUR2 decoder with progress tracking and refactoring.

- Updated dependencies [[`8b666ec`](https://github.com/caravan-bitcoin/caravan/commit/8b666ecd201f1e6987cba017f6dd99705454da8e)]:
  - @caravan/wallets@0.9.3
  - @caravan/bip32@1.0.3

## 1.18.0

### Minor Changes

- [#434](https://github.com/caravan-bitcoin/caravan/pull/434) [`ed8cb67`](https://github.com/caravan-bitcoin/caravan/commit/ed8cb6740ad0a8068e8056195fddd210454b7004) Thanks [@bucko13](https://github.com/bucko13)! - Adds backward compatible support for multipath, BIP389 style descriptors. Improves compatibility with Sparrow

### Patch Changes

- Updated dependencies [[`3073ec8`](https://github.com/caravan-bitcoin/caravan/commit/3073ec833140cc45b058a375e06e4830d73c78e4)]:
  - @caravan/bitcoin@0.4.3
  - @caravan/psbt@2.0.4

## 1.17.0

### Minor Changes

- [#401](https://github.com/caravan-bitcoin/caravan/pull/401) [`50a972e`](https://github.com/caravan-bitcoin/caravan/commit/50a972ef10fc6e2c612b25c913f7859cd9b991bc) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - add download psbt with signatures functionality on a per key basis and for full tx. Also fixes bug on psbt importer where multiple keys signed for are not imported (only one sig being imported)

### Patch Changes

- [#429](https://github.com/caravan-bitcoin/caravan/pull/429) [`be36c5a`](https://github.com/caravan-bitcoin/caravan/commit/be36c5ae1e2110e22da31fabca6b439fd557af0d) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - I fixed duplicaiton bug in txhistory when using a public client

## 1.16.2

### Patch Changes

- [#419](https://github.com/caravan-bitcoin/caravan/pull/419) [`d9c92aa`](https://github.com/caravan-bitcoin/caravan/commit/d9c92aa9381774951f89f78bbfa691a804b5e301) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - fix importing of rbf psbts with signatures

## 1.16.1

### Patch Changes

- [#412](https://github.com/caravan-bitcoin/caravan/pull/412) [`ee9e1dd`](https://github.com/caravan-bitcoin/caravan/commit/ee9e1dd3c5b99545b9007fc59239227fefe9a8a4) Thanks [@Shadouts](https://github.com/Shadouts)! - update some packages

- Updated dependencies [[`ee9e1dd`](https://github.com/caravan-bitcoin/caravan/commit/ee9e1dd3c5b99545b9007fc59239227fefe9a8a4)]:
  - @caravan/bip32@1.0.2
  - @caravan/bitcoin@0.4.2
  - @caravan/clients@1.0.2
  - @caravan/fees@1.0.2
  - @caravan/health@1.0.0
  - @caravan/psbt@2.0.3
  - @caravan/wallets@0.9.1
  - @caravan/typescript-config@0.0.1

## 1.16.0

### Minor Changes

- [#352](https://github.com/caravan-bitcoin/caravan/pull/352) [`4d5fd81`](https://github.com/caravan-bitcoin/caravan/commit/4d5fd8136126dc98d0baa20dd445ce80ae0a4910) Thanks [@ice-009](https://github.com/ice-009)! - Added the transaction history tab in the coordinator and some minor changes in the caravan-clients to meet that need

### Patch Changes

- Updated dependencies [[`4d5fd81`](https://github.com/caravan-bitcoin/caravan/commit/4d5fd8136126dc98d0baa20dd445ce80ae0a4910)]:
  - @caravan/clients@1.0.1

## 1.15.0

### Minor Changes

- [#404](https://github.com/caravan-bitcoin/caravan/pull/404) [`7489629`](https://github.com/caravan-bitcoin/caravan/commit/7489629fa3f51531ff62c128cf7aec170aef2319) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - Adds support for Full RBF, allowing users to replace transactions that did not originally signal RBF support (BIP 125).

### Patch Changes

- [#398](https://github.com/caravan-bitcoin/caravan/pull/398) [`c68e10b`](https://github.com/caravan-bitcoin/caravan/commit/c68e10befdb5d973e9b1c2b68f788802761f8166) Thanks [@ChayanDass](https://github.com/ChayanDass)! - Fix footer position so it sticks to the bottom on short pages and moves down naturally on long pages.

## 1.14.0

### Minor Changes

- [#349](https://github.com/caravan-bitcoin/caravan/pull/349) [`5f999b9`](https://github.com/caravan-bitcoin/caravan/commit/5f999b916dac36db31748a58dbbccc8a23b61de5) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - Add support for Child-Pays-for-Parent (CPFP)

### Patch Changes

- Updated dependencies [[`5f999b9`](https://github.com/caravan-bitcoin/caravan/commit/5f999b916dac36db31748a58dbbccc8a23b61de5)]:
  - @caravan/clients@1.0.0

## 1.13.0

### Minor Changes

- [#324](https://github.com/caravan-bitcoin/caravan/pull/324) [`531186a`](https://github.com/caravan-bitcoin/caravan/commit/531186a7031961103752f612566a497557a5678f) Thanks [@Austin-Fulbright](https://github.com/Austin-Fulbright)! - Add support for the jade hardware wallet

### Patch Changes

- Updated dependencies [[`531186a`](https://github.com/caravan-bitcoin/caravan/commit/531186a7031961103752f612566a497557a5678f)]:
  - @caravan/wallets@0.9.0

## 1.12.1

### Patch Changes

- [#375](https://github.com/caravan-bitcoin/caravan/pull/375) [`e889db1`](https://github.com/caravan-bitcoin/caravan/commit/e889db1e7670e554222065ee17b75ba50558de4d) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - Fixed Bug : Expanding Receive Tab address causes React stack error in Chrome

## 1.12.0

### Minor Changes

- [#363](https://github.com/caravan-bitcoin/caravan/pull/363) [`ab19b86`](https://github.com/caravan-bitcoin/caravan/commit/ab19b86a38ec72ec1f4c8998b9390aa5adc312a0) Thanks [@krrish-sehgal](https://github.com/krrish-sehgal)! - Added support of BCUR2 xpub import and psbt signing in coordinator wallet.

## 1.11.3

### Patch Changes

- [#369](https://github.com/caravan-bitcoin/caravan/pull/369) [`66c44d2`](https://github.com/caravan-bitcoin/caravan/commit/66c44d2f09a22a49b1faf5e84ac50315a120b279) Thanks [@bucko13](https://github.com/bucko13)! - Include bip32 derivation for change output in unsignedPsbt

- [#370](https://github.com/caravan-bitcoin/caravan/pull/370) [`944d1e0`](https://github.com/caravan-bitcoin/caravan/commit/944d1e0d6118b6df838125c6045ba6cf1da8ab3b) Thanks [@sambradbury](https://github.com/sambradbury)! - Updated @ledgerhq/hw-app-btc from ^5.34.1 to 10.10.0, updated @ledgerhq/hw-transport-webusb from 6.27.12 to 6.29.8

- Updated dependencies [[`625191d`](https://github.com/caravan-bitcoin/caravan/commit/625191ddc8e1ddb1292c033448fee4fd77007aa6), [`944d1e0`](https://github.com/caravan-bitcoin/caravan/commit/944d1e0d6118b6df838125c6045ba6cf1da8ab3b)]:
  - @caravan/clients@0.6.1
  - @caravan/wallets@0.8.2

## 1.11.2

### Patch Changes

- [#345](https://github.com/caravan-bitcoin/caravan/pull/345) [`a3b674e`](https://github.com/caravan-bitcoin/caravan/commit/a3b674ef0de85188856ddb97fb145e83c6061679) Thanks [@benma](https://github.com/benma)! - bump bitbox dependency to support bitbox02 nova devices

- Updated dependencies [[`a3b674e`](https://github.com/caravan-bitcoin/caravan/commit/a3b674ef0de85188856ddb97fb145e83c6061679)]:
  - @caravan/wallets@0.8.1

## 1.11.1

### Patch Changes

- [#355](https://github.com/caravan-bitcoin/caravan/pull/355) [`ed62d7c`](https://github.com/caravan-bitcoin/caravan/commit/ed62d7cc7e2e731a590429c9e092b86a21d5ea1e) Thanks [@bucko13](https://github.com/bucko13)! - add input sequence support for caravan coordinator, psbt transformations, and trezor. Coordinator also gets some cleanup of old patterns that can be circumvented with better psbt tooling

- Updated dependencies [[`ed62d7c`](https://github.com/caravan-bitcoin/caravan/commit/ed62d7cc7e2e731a590429c9e092b86a21d5ea1e), [`ed62d7c`](https://github.com/caravan-bitcoin/caravan/commit/ed62d7cc7e2e731a590429c9e092b86a21d5ea1e)]:
  - @caravan/wallets@0.7.1
  - @caravan/psbt@2.0.2

## 1.11.0

### Minor Changes

- [#338](https://github.com/caravan-bitcoin/caravan/pull/338) [`0c66ab1`](https://github.com/caravan-bitcoin/caravan/commit/0c66ab1b9c8c6bc6362bdaf57b595c4deed8dcd2) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - This PR introduces foundational Replace-By-Fee (RBF) support, enabling users to accelerate or cancel unconfirmed transactions directly from the Pending Transactions tab.

- [#348](https://github.com/caravan-bitcoin/caravan/pull/348) [`ef7bc63`](https://github.com/caravan-bitcoin/caravan/commit/ef7bc635c5bc2066169862ebc1552da014fb7d8e) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - add support to read RBFed PSBT's

### Patch Changes

- [#344](https://github.com/caravan-bitcoin/caravan/pull/344) [`ccc05d3`](https://github.com/caravan-bitcoin/caravan/commit/ccc05d3cbed69c50e6df2ded3145813340d8de90) Thanks [@abbi4code](https://github.com/abbi4code)! - Add regtest network selection to ui for private clients

- Updated dependencies [[`d068e4e`](https://github.com/caravan-bitcoin/caravan/commit/d068e4e7c0203abe2ceafc079588c1ce37251d2a)]:
  - @caravan/clients@0.6.0

## 1.10.0

### Minor Changes

- [#311](https://github.com/caravan-bitcoin/caravan/pull/311) [`fed322e`](https://github.com/caravan-bitcoin/caravan/commit/fed322e026d496bd4842ab9bdabaa6e7b21aac70) Thanks [@ice-009](https://github.com/ice-009)! - Added the SWA Slider and minor improvements in the coordinator

### Patch Changes

- [#312](https://github.com/caravan-bitcoin/caravan/pull/312) [`136babd`](https://github.com/caravan-bitcoin/caravan/commit/136babdb9c03921cf8c4b206e48be676e3bd453f) Thanks [@RIYAKUMARI001](https://github.com/RIYAKUMARI001)! - Added missing `export` statements to the `WalletState` interface and selector functions in `wallet.ts`.
  Added `@caravan/fees` as a dependency to coordinator.
  Improves type safety and makes exports consistent across packages.
- Updated dependencies [[`d0d2d1d`](https://github.com/caravan-bitcoin/caravan/commit/d0d2d1df159a6ca6e049634ead1c5b89060f0e2b), [`65344a9`](https://github.com/caravan-bitcoin/caravan/commit/65344a9f5890b93f4833514a3f7d331458344ab5)]:
  - @caravan/bitcoin@0.4.1
  - @caravan/clients@0.5.1
  - @caravan/psbt@2.0.1

## 1.9.3

### Patch Changes

- [#322](https://github.com/caravan-bitcoin/caravan/pull/322) [`468d833`](https://github.com/caravan-bitcoin/caravan/commit/468d83311d977c0c06c313037093f60586ebfaa5) Thanks [@bucko13](https://github.com/bucko13)! - introduce tanstack query and patch transactions fetching

- [#326](https://github.com/caravan-bitcoin/caravan/pull/326) [`050b739`](https://github.com/caravan-bitcoin/caravan/commit/050b739a460df80dc5ef0777875f8f2969b3e9e3) Thanks [@robertshuford](https://github.com/robertshuford)! - Add docker image validation to test pipeline.

- Updated dependencies [[`8d22ab5`](https://github.com/caravan-bitcoin/caravan/commit/8d22ab5178b1b731858b2fd08683e7d3a1b0aa44)]:
  - @caravan/bitcoin@0.4.0
  - @caravan/psbt@2.0.0

## 1.9.2

### Patch Changes

- [#319](https://github.com/caravan-bitcoin/caravan/pull/319) [`33f8c17`](https://github.com/caravan-bitcoin/caravan/commit/33f8c17400bad7996c6a201cf22582b3d051c27d) Thanks [@ice-009](https://github.com/ice-009)! - Introduced the DustChip for coordinator.

## 1.9.1

### Patch Changes

- [#305](https://github.com/caravan-bitcoin/caravan/pull/305) [`c6f7607`](https://github.com/caravan-bitcoin/caravan/commit/c6f76071e151fd359bc12d05c9e038d32995bf5d) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - Import Partially Signed PSBT works now

## 1.9.0

### Minor Changes

- [#244](https://github.com/caravan-bitcoin/caravan/pull/244) [`2fdced3`](https://github.com/caravan-bitcoin/caravan/commit/2fdced3ec1c51ed8df5b5d91f88386cb2302bb94) Thanks [@waldenraines](https://github.com/waldenraines)! - separate public/private and blockchain explorer concerns

### Patch Changes

- Updated dependencies [[`2fdced3`](https://github.com/caravan-bitcoin/caravan/commit/2fdced3ec1c51ed8df5b5d91f88386cb2302bb94), [`f3e9b27`](https://github.com/caravan-bitcoin/caravan/commit/f3e9b2751b3673451fe637b42fc96ac6fea518ab)]:
  - @caravan/clients@0.5.0
  - @caravan/wallets@0.7.0

## 1.8.2

### Patch Changes

- [#291](https://github.com/caravan-bitcoin/caravan/pull/291) [`b54344b`](https://github.com/caravan-bitcoin/caravan/commit/b54344bf47dcf964c4a11e62784c0ecaf6fffb36) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - Changes include new logo, compatibility section, and removing bad practices

## 1.8.1

### Patch Changes

- [#288](https://github.com/caravan-bitcoin/caravan/pull/288) [`fd3ff96`](https://github.com/caravan-bitcoin/caravan/commit/fd3ff96cb6bd1a89f9f0fa46aafd68ea0737d7b1) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - Version bump to fix import error in build script

## 1.8.0

### Minor Changes

- [#142](https://github.com/caravan-bitcoin/caravan/pull/142) [`331f462`](https://github.com/caravan-bitcoin/caravan/commit/331f462713c6ab186a2d50f90e4c4a0609e459a1) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - This brings quick and easy UI changes to make the app more inviting with sleeker design

## 1.7.1

### Patch Changes

- [#237](https://github.com/caravan-bitcoin/caravan/pull/237) [`b690aff`](https://github.com/caravan-bitcoin/caravan/commit/b690afffbe3d7de16d6832f011da664bb5893454) Thanks [@amitx13](https://github.com/amitx13)! - Fixed Bitcoin client bug that blocks users from importing a wallet

## 1.7.0

### Minor Changes

- [#225](https://github.com/caravan-bitcoin/caravan/pull/225) [`049d730`](https://github.com/caravan-bitcoin/caravan/commit/049d730f0dc1bac7ba854f26192ca79afa03afe9) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - Value Column Integration for Transaction Table

### Patch Changes

- Updated dependencies [[`049d730`](https://github.com/caravan-bitcoin/caravan/commit/049d730f0dc1bac7ba854f26192ca79afa03afe9)]:
  - @caravan/clients@0.4.1

## 1.6.0

### Minor Changes

- [#168](https://github.com/caravan-bitcoin/caravan/pull/168) [`accc093`](https://github.com/caravan-bitcoin/caravan/commit/accc0937159691e7be5b0b68c389ee6594423aa4) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - Add a new Transactions tab to the wallet interface that provides users with a detailed view of their transaction history.

### Patch Changes

- [#205](https://github.com/caravan-bitcoin/caravan/pull/205) [`19bff49`](https://github.com/caravan-bitcoin/caravan/commit/19bff491cdcc8ccb9e092c76c75d826dd33e3c87) Thanks [@Legend101Zz](https://github.com/Legend101Zz)! - UI cleanup: Remove redundant header and focus on pending transactions

- Updated dependencies [[`b3d3033`](https://github.com/caravan-bitcoin/caravan/commit/b3d3033f807bf41c270af890ba8459ff31263ac0), [`accc093`](https://github.com/caravan-bitcoin/caravan/commit/accc0937159691e7be5b0b68c389ee6594423aa4)]:
  - @caravan/psbt@1.9.0
  - @caravan/clients@0.3.2

## 1.5.3

### Patch Changes

- [#185](https://github.com/caravan-bitcoin/caravan/pull/185) [`a20a0dc`](https://github.com/caravan-bitcoin/caravan/commit/a20a0dc5d1f0b4cd7edbeb27842a6e9fb4a178bf) Thanks [@robertshuford](https://github.com/robertshuford)! - Add better multi-platform support for coordinator Dockerfile

- Updated dependencies [[`c220696`](https://github.com/caravan-bitcoin/caravan/commit/c220696fa16c9663995835a96a5a56c88977cc8e)]:
  - @caravan/clients@0.3.0

## 1.5.2

### Patch Changes

- [#183](https://github.com/caravan-bitcoin/caravan/pull/183) [`4402ea1`](https://github.com/caravan-bitcoin/caravan/commit/4402ea13c9b2328c21f35f4164c4f207b20e7d1e) Thanks [@bucko13](https://github.com/bucko13)! - bump trezor connect dependency

- Updated dependencies [[`4402ea1`](https://github.com/caravan-bitcoin/caravan/commit/4402ea13c9b2328c21f35f4164c4f207b20e7d1e)]:
  - @caravan/wallets@0.5.1

## 1.5.1

### Patch Changes

- [#174](https://github.com/caravan-bitcoin/caravan/pull/174) [`3689269`](https://github.com/caravan-bitcoin/caravan/commit/3689269ae1d35678cb4257f1f68b5fc6bd161375) Thanks [@bucko13](https://github.com/bucko13)! - fix dependencies for caravan-psbt on caravan-bitcoin

- Updated dependencies [[`3689269`](https://github.com/caravan-bitcoin/caravan/commit/3689269ae1d35678cb4257f1f68b5fc6bd161375)]:
  - @caravan/psbt@1.7.1

## 1.5.0

### Minor Changes

- [#163](https://github.com/caravan-bitcoin/caravan/pull/163) [`205ced7`](https://github.com/caravan-bitcoin/caravan/commit/205ced73dc1dfa1d10f28e18371dbb70d4dcdf5d) Thanks [@kimlwh](https://github.com/kimlwh)! - bump @trezor/connect-web from 9.1.12 to 9.4.7

### Patch Changes

- Updated dependencies [[`205ced7`](https://github.com/caravan-bitcoin/caravan/commit/205ced73dc1dfa1d10f28e18371dbb70d4dcdf5d)]:
  - @caravan/wallets@0.5.0

## 1.4.1

### Patch Changes

- [#147](https://github.com/caravan-bitcoin/caravan/pull/147) [`0a73b09`](https://github.com/caravan-bitcoin/caravan/commit/0a73b094984fd59c7564eda0fa31eb8f05b96927) Thanks [@bucko13](https://github.com/bucko13)! - Adds support for translatePSBT for segwit PSBTs. This enables loading tx data directly from a psbt for ledger and trezor

- Updated dependencies [[`0a73b09`](https://github.com/caravan-bitcoin/caravan/commit/0a73b094984fd59c7564eda0fa31eb8f05b96927)]:
  - @caravan/psbt@1.6.0
  - @caravan/wallets@0.4.0

## 1.4.0

### Minor Changes

- [#117](https://github.com/caravan-bitcoin/caravan/pull/117) [`d0e08e8`](https://github.com/caravan-bitcoin/caravan/commit/d0e08e872a63011d2ed72b6b9a68e54db1649b44) Thanks [@benma](https://github.com/benma)! - Add support for the BitBox02 hardware wallet

### Patch Changes

- Updated dependencies [[`d0e08e8`](https://github.com/caravan-bitcoin/caravan/commit/d0e08e872a63011d2ed72b6b9a68e54db1649b44)]:
  - @caravan/wallets@0.3.0

## 1.3.0

### Minor Changes

- [#138](https://github.com/caravan-bitcoin/caravan/pull/138) [`4ecc56a`](https://github.com/caravan-bitcoin/caravan/commit/4ecc56aefc1ecdde7a2ffa157e0d1e29515a5bc4) Thanks [@bucko13](https://github.com/bucko13)! - Add bip32 package and UI for blinded xpub support in wallet creation

## 1.2.0

### Minor Changes

- [#104](https://github.com/caravan-bitcoin/caravan/pull/104) [`400cb08`](https://github.com/caravan-bitcoin/caravan/commit/400cb084f58d1549a7eee2ce35f3f8683f79f975) Thanks [@bucko13](https://github.com/bucko13)! - \* caravan/psbt has new functions ported from caravan/bitcoin for legacy interactions with upgraded libs
  - caravan/wallets uses the upgraded versions of translatedPsbt to support taproot outputs
  - caravan coordinator now supports S2TR, better regtest support and other QoL improvements

### Patch Changes

- Updated dependencies [[`400cb08`](https://github.com/caravan-bitcoin/caravan/commit/400cb084f58d1549a7eee2ce35f3f8683f79f975)]:
  - @caravan/psbt@1.4.0
  - @caravan/wallets@0.2.3

## 1.1.1

### Patch Changes

- [#105](https://github.com/caravan-bitcoin/caravan/pull/105) [`b495b9a`](https://github.com/caravan-bitcoin/caravan/commit/b495b9aac3e334b4d19f1d17967f5afff13d714b) Thanks [@robertshuford](https://github.com/robertshuford)! - Include @caravan/wallets@0.2.2 and @caravan/psbt@1.3.2

## 1.1.0

### Minor Changes

- [#91](https://github.com/caravan-bitcoin/caravan/pull/91) [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3) Thanks [@bucko13](https://github.com/bucko13)! - upgrade tx processing utils to use new psbt utils for taproot output support

### Patch Changes

- [#91](https://github.com/caravan-bitcoin/caravan/pull/91) [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3) Thanks [@bucko13](https://github.com/bucko13)! - fixes an issue where esbuild was polyfilling process.env which breaks the ability to override trezor connect settings and pass other env vars at run time in dependent applications

- Updated dependencies [[`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3), [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3), [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3), [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3), [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3), [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3)]:
  - @caravan/psbt@1.3.0
  - @caravan/bitcoin@0.2.0
  - @caravan/wallets@0.2.0
  - @caravan/eslint-config@0.0.1

## 1.0.1

### Patch Changes

- [#88](https://github.com/caravan-bitcoin/caravan/pull/88) [`180ced6`](https://github.com/caravan-bitcoin/caravan/commit/180ced667fb3b7e4b32b03e885662e4dde934c75) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - Rescan functionality was not correctly being passed into bitcoindImportDescriptors which it needs to be in order to correctly set timestamp equal to "0" when rescan equals true.

- Updated dependencies [[`180ced6`](https://github.com/caravan-bitcoin/caravan/commit/180ced667fb3b7e4b32b03e885662e4dde934c75)]:
  - @caravan/clients@0.1.1

## 1.0.0

### Major Changes

- [#76](https://github.com/caravan-bitcoin/caravan/pull/76) [`6c04ac4`](https://github.com/caravan-bitcoin/caravan/commit/6c04ac497b9fcd227b821b0d5ccb8b5291a24d18) Thanks [@bucko13](https://github.com/bucko13)! - Caravan Coordinator:
  Adds descriptor import support for caravan coordinator. This is a backwards incompatible
  change for instances that need to interact with bitcoind nodes older than v21 which introduced
  descriptor wallets.

  @caravan/clients

  - named wallet interactions
  - import descriptor support

### Patch Changes

- Updated dependencies [[`6c04ac4`](https://github.com/caravan-bitcoin/caravan/commit/6c04ac497b9fcd227b821b0d5ccb8b5291a24d18)]:
  - @caravan/clients@0.1.0

## 0.3.3

### Patch Changes

- [#81](https://github.com/caravan-bitcoin/caravan/pull/81) [`0e2b045`](https://github.com/caravan-bitcoin/caravan/commit/0e2b0450464699551902e2176bb3e4ea0c9747d1) Thanks [@bucko13](https://github.com/bucko13)! - Fixes incorrect call for interaction messages in address generator

## 0.3.2

### Patch Changes

- [#54](https://github.com/caravan-bitcoin/caravan/pull/54) [`c8a0d72`](https://github.com/caravan-bitcoin/caravan/commit/c8a0d728bb62519e3147195663519aab4fddaa5f) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - This is a bug fix for getting the redux to capture the changed state of the private client information.

## 0.3.1

### Patch Changes

- [#48](https://github.com/caravan-bitcoin/caravan/pull/48) [`56ab23a`](https://github.com/caravan-bitcoin/caravan/commit/56ab23a9f3bd6d6394577ac68912dea2c3fa519a) Thanks [@robertshuford](https://github.com/robertshuford)! - Update coordinator with wallets 0.1.2 and clients 0.0.3

## 0.3.0

### Minor Changes

- [#34](https://github.com/caravan-bitcoin/caravan/pull/34) [`b4e349c`](https://github.com/caravan-bitcoin/caravan/commit/b4e349c170a83d4e0d153bfec62a97170e534fda) Thanks [@bucko13](https://github.com/bucko13)! - Add support for different public client options (mempool or blockstream).

### Patch Changes

- Updated dependencies [[`b4e349c`](https://github.com/caravan-bitcoin/caravan/commit/b4e349c170a83d4e0d153bfec62a97170e534fda)]:
  - @caravan/clients@0.0.2

## 0.2.0

### Minor Changes

- [#24](https://github.com/caravan-bitcoin/caravan/pull/24) [`00a550f`](https://github.com/caravan-bitcoin/caravan/commit/00a550f6675d7d0a90f4e572aeac3d07f8759f36) Thanks [@bucko13](https://github.com/bucko13)! - Implements a UI for using @caravan/descriptors in the coordinator for importing and exporting descriptors. Includes some cleanup to some build processes.

### Patch Changes

- Updated dependencies [[`00a550f`](https://github.com/caravan-bitcoin/caravan/commit/00a550f6675d7d0a90f4e572aeac3d07f8759f36)]:
  - @caravan/clients@0.0.1

## 0.1.0

### Minor Changes

- [#14](https://github.com/caravan-bitcoin/caravan/pull/14) [`d1d1699`](https://github.com/caravan-bitcoin/caravan/commit/d1d1699b6b97b042e4ff232fc7660ed2318cb9ee) Thanks [@bucko13](https://github.com/bucko13)! - Use @caravan/clients for client requests and revert to use blockstream as default. This is to avoid rate limiting issues with mempool.space

### Patch Changes

- [#15](https://github.com/caravan-bitcoin/caravan/pull/15) [`a39dfde`](https://github.com/caravan-bitcoin/caravan/commit/a39dfde2aab9908370bc5eea032960b1939f1e14) Thanks [@bucko13](https://github.com/bucko13)! - maintenance patch to cleanup dependencies

- Updated dependencies [[`a39dfde`](https://github.com/caravan-bitcoin/caravan/commit/a39dfde2aab9908370bc5eea032960b1939f1e14)]:
  - @caravan/bitcoin@0.0.1
  - @caravan/wallets@0.0.1

## 0.0.3

### Patch Changes

- [#11](https://github.com/caravan-bitcoin/caravan/pull/11) [`fa74b6c`](https://github.com/caravan-bitcoin/caravan/commit/fa74b6c8cd527b8b558490f4fe2521986c6223b6) Thanks [@bucko13](https://github.com/bucko13)! - Enable caravan coordinator to be run without the subpath which is primarily just for supporting github pages hosting but causes issues in other environments

## 0.0.2

### Patch Changes

- [#9](https://github.com/caravan-bitcoin/caravan/pull/9) [`1cf609b`](https://github.com/caravan-bitcoin/caravan/commit/1cf609bfda54d9502453581a23c060d1b8dc52b2) Thanks [@bucko13](https://github.com/bucko13)! - Fix deploy and revert back to original base url for github pages compatibility

## 0.0.1

### Patch Changes

- [#7](https://github.com/caravan-bitcoin/caravan/pull/7) [`1a5b408`](https://github.com/caravan-bitcoin/caravan/commit/1a5b408fdf2c8e961609124fa6847642b04ff134) Thanks [@bucko13](https://github.com/bucko13)! - Change the baseUrl for caravan coordinator from /caravan/# to /coordinator/#

## 0.0.0

### Major Changes

- [#1](https://github.com/caravan-bitcoin/caravan/pull/1) [`bba4758`](https://github.com/caravan-bitcoin/caravan/commit/bba47584018891aad88f2665521f2f8e4025beb2) Thanks [@bucko13](https://github.com/bucko13)! - initial publication of new monorepo-based packages and app

### Patch Changes

- Updated dependencies [[`d21ef4a`](https://github.com/caravan-bitcoin/caravan/commit/d21ef4a80486eb8f58f58f8032c15e91239c6515), [`bba4758`](https://github.com/caravan-bitcoin/caravan/commit/bba47584018891aad88f2665521f2f8e4025beb2)]:
  - @caravan/wallets@0.0.0
  - @caravan/bitcoin@0.0.0

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [1.0.2](https://github.com/unchained-capital/caravan/compare/caravan-v1.0.1...caravan-v1.0.2) (2024-01-29)

### Bug Fixes

- **dependencies:** bump uc-wallets for trezor fix ([139e8fd](https://github.com/unchained-capital/caravan/commit/139e8fd1c45ec95570acb66e0258a253f3904b0a))

## [1.0.1](https://github.com/unchained-capital/caravan/compare/caravan-v1.0.0...caravan-v1.0.1) (2024-01-10)

### Bug Fixes

- **build:** pass git sha to build properly ([a93d65b](https://github.com/unchained-capital/caravan/commit/a93d65bcab59855ed1049e776374931c5c0f5c1c))

## [1.0.0](https://github.com/unchained-capital/caravan/compare/caravan-v0.7.0...caravan-v1.0.0) (2024-01-10)

### ⚠ BREAKING CHANGES

- adds typescript and node v20 support ([#350](https://github.com/unchained-capital/caravan/issues/350))

### Features

- adds typescript and node v20 support ([#350](https://github.com/unchained-capital/caravan/issues/350)) ([f5c3e90](https://github.com/unchained-capital/caravan/commit/f5c3e90d839f8ac2cc9378b5ddbadc6cb0f41ddc))
- unblock fee rate limit ([ba5de57](https://github.com/unchained-capital/caravan/commit/ba5de57894bf2db87875235d20fbc18091ef78af))

### Bug Fixes

- **deps:** upgrade uc-bitcoin dep for fixture fix ([67077c2](https://github.com/unchained-capital/caravan/commit/67077c2136bdbb7c6dd3366ab5acdc5f3428e706))
- incorrect fee error check conditional operator ([2b417c6](https://github.com/unchained-capital/caravan/commit/2b417c623990f1de5ef41f7910f81c1fb17a056e))
- max spend button ([0884745](https://github.com/unchained-capital/caravan/commit/0884745b1252c762d5f1f15b071a2189fd0ae240))
- more dependency cleanup ([593c48d](https://github.com/unchained-capital/caravan/commit/593c48d30fc5d4e017cf34a7414bae4ec3938c9f))
- psbt download in coldcard test suite ([cd88354](https://github.com/unchained-capital/caravan/commit/cd883540084764feb378f44adbdbabf32cb84051))
- **test-suite:** key origins sorted by base58 xpub ([444e083](https://github.com/unchained-capital/caravan/commit/444e0838ef723db00974b2f57f2a205b62ac3668))
- upgrade uc-bitcoin and pin broken ledger deps ([64b9613](https://github.com/unchained-capital/caravan/commit/64b961335a4d5c0bc565163dc6e87f1ab750f6e7))
- utility accepts string instead of BN ([607d9b8](https://github.com/unchained-capital/caravan/commit/607d9b8c6461d4762f0f5873c5a7045eba9a9e9f))

## [0.7.0](https://github.com/unchained-capital/caravan/compare/caravan-v0.6.3...caravan-v0.7.0) (2023-10-23)

### Features

- **hermit:** hermit PSBT signing for pre-product key recovery ([#308](https://github.com/unchained-capital/caravan/issues/308)) ([04ca0ce](https://github.com/unchained-capital/caravan/commit/04ca0ce3ffa2589a00104ecd18cf11768212f470))

## [0.6.3](https://github.com/unchained-capital/caravan/compare/caravan-v0.6.2...caravan-v0.6.3) (2023-10-18)

### Bug Fixes

- **deps:** bump @babel/traverse from 7.21.3 to 7.23.2 ([#344](https://github.com/unchained-capital/caravan/issues/344)) ([5f231e0](https://github.com/unchained-capital/caravan/commit/5f231e03042006ecc1f72043f42bb6c7266dbecd))

## [0.6.2](https://github.com/unchained-capital/caravan/compare/caravan-v0.6.1...caravan-v0.6.2) (2023-07-18)

### Bug Fixes

- **sign:** pass wallet uuid for signing ([a748d97](https://github.com/unchained-capital/caravan/commit/a748d97d3bfe796487270ca7a41144b629df17a7))

## [0.6.1](https://github.com/unchained-capital/caravan/compare/caravan-v0.6.0...caravan-v0.6.1) (2023-07-13)

### Bug Fixes

- addressType conflict check not applicable for text xpubs ([185fc01](https://github.com/unchained-capital/caravan/commit/185fc01bcd6c02301fb787229ffcc8f0c4c6cd45))
- **build:** bring back hash routing ([ed83bf4](https://github.com/unchained-capital/caravan/commit/ed83bf4b6765294180ea96b11898cb1a42adfc42))
- **scriptexplorer:** change the error message for spending from new wallet ([1923dad](https://github.com/unchained-capital/caravan/commit/1923dad0d5fdc61fe88d729d6e850cee8a22e0f1)), closes [#172](https://github.com/unchained-capital/caravan/issues/172)
- **scriptexplorer:** show error message trown in fethUTXOs ([158fb61](https://github.com/unchained-capital/caravan/commit/158fb6154856909f4de77a49eaeac24cbd4a42d2)), closes [#172](https://github.com/unchained-capital/caravan/issues/172)
- **scriptexplorer:** when no error is trown check for 0 balance ([cb96364](https://github.com/unchained-capital/caravan/commit/cb96364922f61e922be30b67fc39eda2fd233dce))
- **wallet:** add delay to address and utxo calls ([d9774c1](https://github.com/unchained-capital/caravan/commit/d9774c1c7e28021a48efa30666c6ceb9e75cd1da)), closes [#317](https://github.com/unchained-capital/caravan/issues/317)

### [0.6.1](https://github.com/unchained-capital/caravan/compare/v0.5.0...v0.6.1) (2023-06-29)

### Features

- add support for wallet uuid in configs ([#297](https://github.com/unchained-capital/caravan/issues/297)) ([6675db4](https://github.com/unchained-capital/caravan/commit/6675db41bb14331c2e6de7d377bb8003ee824c28))

### Bug Fixes

- bad import ([#299](https://github.com/unchained-capital/caravan/issues/299)) ([e646ebb](https://github.com/unchained-capital/caravan/commit/e646ebb0b26f2bf5318a19829c1bbf9cb7c8327d))
- **scriptexplorer:** change the error message for spending from new wallet ([1923dad](https://github.com/unchained-capital/caravan/commit/1923dad0d5fdc61fe88d729d6e850cee8a22e0f1)), closes [#172](https://github.com/unchained-capital/caravan/issues/172)
- **scriptexplorer:** show error message trown in fethUTXOs ([158fb61](https://github.com/unchained-capital/caravan/commit/158fb6154856909f4de77a49eaeac24cbd4a42d2)), closes [#172](https://github.com/unchained-capital/caravan/issues/172)
- **scriptexplorer:** when no error is trown check for 0 balance ([cb96364](https://github.com/unchained-capital/caravan/commit/cb96364922f61e922be30b67fc39eda2fd233dce))
- **wallet:** add delay to address and utxo calls ([d9774c1](https://github.com/unchained-capital/caravan/commit/d9774c1c7e28021a48efa30666c6ceb9e75cd1da)), closes [#317](https://github.com/unchained-capital/caravan/issues/317)

## [0.6.0](https://github.com/unchained-capital/caravan/compare/caravan-v0.5.0...caravan-v0.6.0) (2023-04-17)

### Features

- add support for wallet uuid in configs ([#297](https://github.com/unchained-capital/caravan/issues/297)) ([6675db4](https://github.com/unchained-capital/caravan/commit/6675db41bb14331c2e6de7d377bb8003ee824c28))

### Bug Fixes

- bad import ([#299](https://github.com/unchained-capital/caravan/issues/299)) ([e646ebb](https://github.com/unchained-capital/caravan/commit/e646ebb0b26f2bf5318a19829c1bbf9cb7c8327d))

### [0.4.0](https://github.com/unchained-capital/caravan/compare/v0.3.14...v0.4.0) (2023-03-06)

### Features

- ledger v2 backwards compatible support ([4d22cfc](https://github.com/unchained-capital/caravan/commit/4d22cfcb75606dfabbb2c044777904bb1202ebfb))

### [0.3.13](https://github.com/unchained-capital/caravan/compare/v0.3.12...v0.3.13) (2021-12-09)

### [0.3.12](https://github.com/unchained-capital/caravan/compare/v0.3.11...v0.3.12) (2021-12-09)

### [0.3.11](https://github.com/unchained-capital/caravan/compare/v0.3.10...v0.3.11) (2021-09-02)

### Bug Fixes

- **testrunner:** handle coldcard now emitting low-s signatures ([#234](https://github.com/unchained-capital/caravan/issues/234)) ([f865280](https://github.com/unchained-capital/caravan/commit/f865280130c2f8f9d6ace32ae6ef59464466f47e))

### [0.3.10](https://github.com/unchained-capital/caravan/compare/v0.3.9...v0.3.10) (2021-07-29)

### [0.3.9](https://github.com/unchained-capital/caravan/compare/v0.3.8...v0.3.9) (2021-07-28)

### Bug Fixes

- **address:** improve bip32 path editability ([#226](https://github.com/unchained-capital/caravan/issues/226)) ([77ae07f](https://github.com/unchained-capital/caravan/commit/77ae07f50876a3e395d126b21d366cd2e95d4f7a))
- **wallet:** adds utxo selection to manual spend on wallet interface ([#223](https://github.com/unchained-capital/caravan/issues/223)) ([ef4ab05](https://github.com/unchained-capital/caravan/commit/ef4ab05e7a20818422ed278085fb9e6400b35de9))

### [0.3.8](https://github.com/unchained-capital/caravan/compare/v0.3.7...v0.3.8) (2021-06-03)

### Bug Fixes

- **deps:** upgrade unchained-libs to latest version ([#222](https://github.com/unchained-capital/caravan/issues/222)) ([a002348](https://github.com/unchained-capital/caravan/commit/a002348759f06d8a64a4c137d242171e9cb6dbb5))

### [0.3.7](https://github.com/unchained-capital/caravan/compare/v0.3.6...v0.3.7) (2021-06-01)

### Bug Fixes

- **wallet:** basic coin selection on spend ([#221](https://github.com/unchained-capital/caravan/issues/221)) ([3917999](https://github.com/unchained-capital/caravan/commit/391799940d292a4dfccd1ef711cd83ace984c285))
- **wallet:** handle binary psbt properly ([#217](https://github.com/unchained-capital/caravan/issues/217)) ([959f111](https://github.com/unchained-capital/caravan/commit/959f111db0bf5f9e41e3e4c085d0a8bb92695be7))

### [0.3.6](https://github.com/unchained-capital/caravan/compare/v0.3.5...v0.3.6) (2021-05-01)

### Bug Fixes

- **deps:** update unchained libs to latest version ([#215](https://github.com/unchained-capital/caravan/issues/215)) ([1f447ed](https://github.com/unchained-capital/caravan/commit/1f447ed2d9c054a4bba1fd21ee7b0ddebf858585))
- **deps:** update unchained libs to latest version ([#220](https://github.com/unchained-capital/caravan/issues/220)) ([052269a](https://github.com/unchained-capital/caravan/commit/052269acd4d16b3eccf6135bfde10cbc8654ade7))
- **other:** replace corsproxy with nginx reverse proxy ([#210](https://github.com/unchained-capital/caravan/issues/210)) ([87017e8](https://github.com/unchained-capital/caravan/commit/87017e8b911884d714ce3feba96331479e8e99ca))
- **pubkeyimporter:** jS error when using Enter as text with incorrect access type ([#205](https://github.com/unchained-capital/caravan/issues/205)) ([3201aa5](https://github.com/unchained-capital/caravan/commit/3201aa5993c27fdb24ebe112c56273fe9584b1f2))
- **wallet:** fix typo on wallet import page ([#211](https://github.com/unchained-capital/caravan/issues/211)) ([8aea08d](https://github.com/unchained-capital/caravan/commit/8aea08dfac897cef668a583a2b649ad416bb36ef))

### [0.3.5](https://github.com/unchained-capital/caravan/compare/v0.3.4...v0.3.5) (2021-01-12)

### Bug Fixes

- **deps:** upgrade unchained-wallets to 0.1.15 ([fdce789](https://github.com/unchained-capital/caravan/commit/fdce789f087b776f430651b8decc08c110ba59d2))
- **wallet:** direct Edit Details btn to editable pubkey page ([6fc3d84](https://github.com/unchained-capital/caravan/commit/6fc3d84a93dcbc5a688470d2a1328e7aade065b3)), closes [#109](https://github.com/unchained-capital/caravan/issues/109)

### [0.3.4](https://github.com/unchained-capital/caravan/compare/v0.3.3...v0.3.4) (2020-12-21)

### Features

- **wallet:** bugfixes, bump uc libs, adds coldcard support ([ac11da6](https://github.com/unchained-capital/caravan/commit/ac11da676e6eca7044aa9652c0019dcf864e10ec))

### Bug Fixes

- **dependencies:** two deps with breaking changes ([14b4f8d](https://github.com/unchained-capital/caravan/commit/14b4f8df2538eb4403db7c8f4eeb005bc5616175))
- **dependencies:** unchained-wallets to 0.1.14 ([3dc473e](https://github.com/unchained-capital/caravan/commit/3dc473e3e7cf3937a03162954f8ab86baba949f7))
- **dependencies:** update deps with npm audit fix ([df6ff18](https://github.com/unchained-capital/caravan/commit/df6ff185ef4374bfbbb3f789b2e9dd9e7f52cb69))
- **dependencies:** update uc-b to 0.1.2 ([d99d46a](https://github.com/unchained-capital/caravan/commit/d99d46af6d228f1dfb5a2fc2623c10c8f0eb4105))
- **slices:** use unixtime to compare lastUsed dates ([d4983ff](https://github.com/unchained-capital/caravan/commit/d4983ff5a07e22046e51962aeeb8c62a420f0cb2))
- **testrunner:** fix typos on cc test runner ([6be96aa](https://github.com/unchained-capital/caravan/commit/6be96aa2960ca1a46a44122e5506ab1ad3fb1dc0))
- **wallet:** bug with coldcard wallet config p2sh-p2wsh ordering ([f599c03](https://github.com/unchained-capital/caravan/commit/f599c03e104eaa62b227756595f32b1bb7f30e43))
- **wallet:** handle old config files properly, guard against unknown/null ([a70d78d](https://github.com/unchained-capital/caravan/commit/a70d78d65e1a93f795b47427146e8e2315b848cd))
- **wallet:** hermit test suite updates ([5d97ed3](https://github.com/unchained-capital/caravan/commit/5d97ed3fadf0f93c1bf08255cd8100975d83f377))
- **wallet:** show bip32path if signing via redeem_script interface ([19e69a5](https://github.com/unchained-capital/caravan/commit/19e69a56d8c2165a55664204c0903c8ab84662b4))

### [0.3.3](https://github.com/unchained-capital/caravan/compare/v0.3.2...v0.3.3) (2020-08-03)

### Bug Fixes

- **dependencies:** update unchained libraries ([4f77ff5](https://github.com/unchained-capital/caravan/commit/4f77ff5317e5260420e376f2b694cd2f90bb36a1))
- **other:** fix npm packages with low severity vulnerabilities ([#167](https://github.com/unchained-capital/caravan/issues/167)) ([44cedd0](https://github.com/unchained-capital/caravan/commit/44cedd0d732faca4df45260be66e63206115507b)), closes [#134](https://github.com/unchained-capital/caravan/issues/134)

### [0.3.2](https://github.com/unchained-capital/caravan/compare/v0.3.1...v0.3.2) (2020-07-27)

### Features

- **dependencies:** update unchained-wallets to 0.1.6 ([6eb62bc](https://github.com/unchained-capital/caravan/commit/6eb62bc7f46b789a2610af8e51aa846cff25f777))

### [0.3.1](https://github.com/unchained-capital/caravan/compare/v0.2.1...v0.3.1) (2020-07-14)

### Features

- **dependencies:** update unchained-wallets to 0.1.3 ([6abefcc](https://github.com/unchained-capital/caravan/commit/6abefcc49c6c997b827079c0120ce2790c7aaadd))

## [0.3.0](https://github.com/unchained-capital/caravan/compare/v0.2.1...v0.3.0) (2020-07-09)

### SUMMARY

Adds the ability to provide a starting address index with which to load addresses. This is useful if the user started at a higher bip32 suffix than `0/0` (the default).

Also fixes a bug in confirm on device.

### ⚠ BREAKING CHANGES

- **wallet:** None
- **slices:** None

### Features

- **wallet:** starting Address Index loading, picking, exporting ([653132a](https://github.com/unchained-capital/caravan/commit/653132aba3ac1fe19945b79c2f906ee311c9b8aa)), closes [#149](https://github.com/unchained-capital/caravan/issues/149)

### Bug Fixes

- **slices:** confirmAddress can handle unknown method ([fb31758](https://github.com/unchained-capital/caravan/commit/fb31758033df16c2d3545bfc95dd8f7267e416c4))

## [0.2.1](https://github.com/unchained-capital/caravan/compare/v0.2.0...v.0.2.1) (2020-06-29)

### Features

- update unchained-wallets for webusb support and improved ledger interactions ([df66943](https://github.com/unchained-capital/caravan/commit/df6694350f20284d4e892dd232d7807c4403204f))
- update config requirements to allow for unknown signing method and empty client ([bcada9d](https://github.com/unchained-capital/caravan/commit/bcada9d1199dc35d29736270e827bfc536149807))

## [0.2.0](https://github.com/unchained-capital/caravan/compare/v0.1.5...v0.2.0) (2020-05-20)

### Features

- add wallet feature using xpubs ([3514039](https://github.com/unchained-capital/caravan/commit/3514039983984e184e8babb6c61c21a46798fc70))
- add test suite for testing hardware wallets ([3514039](https://github.com/unchained-capital/caravan/commit/3514039983984e184e8babb6c61c21a46798fc70))
- add commitlint and commitzen ([6fff3b7](https://github.com/unchained-capital/caravan/commit/6fff3b7d6360fe178a19f06534803b46247e6306))
- add cypress and example test ([25d7959](https://github.com/unchained-capital/caravan/commit/25d79598f4a8cb401aec78c1559c1d1a44c5e118))
- adds react-testing-library ([fc152d4](https://github.com/unchained-capital/caravan/commit/fc152d4db554c4448a775a5f3e6f540f13b3b466))
- add changelog.md to the project ([5b47948](https://github.com/unchained-capital/caravan/commit/5b479488e50dc89129cd93303a66fbf662eee613))

### Bug Fixes

- fixes inconsistencies in wallet balance update after spend ([fd214eb](https://github.com/unchained-capital/caravan/commit/fd214eb573c7185c01dfa2040aa914e87a0de359))
- update CTAs on landing page ([6a8e443](https://github.com/unchained-capital/caravan/commit/6a8e443cac3af63977904f347802e387ce30daf3))
- update html meta description text ([f7b1443](https://github.com/unchained-capital/caravan/commit/f7b14437e701ba0a454603d014b9354ac4f1096c))
- fix display error in outputs when switching b/w spend modes ([4a803f0](https://github.com/unchained-capital/caravan/commit/4a803f08cdde8f21a71efe3e59108c139da32ec1))
- fix copyright year in footer ([4a0d98c](https://github.com/unchained-capital/caravan/commit/4a0d98c92cdd1475ce65f8d57969b1a8552aa0e6))
- Added a paragraph to the readme about how to use corsproxy. ([4d56afa](https://github.com/unchained-capital/caravan/commit/4d56afa8a3233948b34c5bd03dcd71d72828ded2))

## [0.1.5](https://github.com/unchained-capital/caravan/compare/v0.1.4...v0.1.5) (2019-11-14)

### Bug Fixes

- disable remove signature on broadcast ([94e1a0f](https://github.com/unchained-capital/caravan/commit/94e1a0f47717673f012aac58b1823030034c9019))
- fix output errors being covered up ([4838009](https://github.com/unchained-capital/caravan/commit/483800907b6767a7c458b0884376de17dbb67ec4))
- no estimate rate gathering signatures ([65eef87](https://github.com/unchained-capital/caravan/commit/65eef87ce8acb3091b4859644eb9c5c0cba920e5))
- fix wrapping issues ([92f352d](https://github.com/unchained-capital/caravan/commit/92f352d51c1ab31cf109774a667a48515073b16b))

## [0.1.4](https://github.com/unchained-capital/caravan/compare/v0.1.3...v0.1.4) (2019-11-13)

### Features

- Added configuration to allow travis ci to automatically deploy tagged commits. ([ff7d367](https://github.com/unchained-capital/caravan/commit/ff7d3675498afa1df5b9bcbd3fdcffb6cbbd206d))

## [0.1.3](https://github.com/unchained-capital/caravan/compare/v0.1.2...v0.1.3) (2019-11-13)

### Bug Fixes

- Adding README, fixed broken CORS doc link. ([2c23cc9](https://github.com/unchained-capital/caravan/commit/2c23cc94f667506d1be7ce7e3d9a82f81f48eaa2))

## [0.1.2](https://github.com/unchained-capital/caravan/compare/v0.1.1...v0.1.2) (2019-11-13)

### Features

- Added a string showing the current version to the footer. ([e8cab10](https://github.com/unchained-capital/caravan/commit/e8cab105bca81521b9472f5e4154588144b1e106))

### Bug Fixes

- fix readme links ([a9249d2](https://github.com/unchained-capital/caravan/commit/a9249d2cd6b164d3ac04934ea8de047982beab3e))

# [0.1.1](https://github.com/unchained-capital/caravan/tree/v0.1.1) (2019-11-12)

### Features

- Initial caravan release
