# Changelog

## 2.0.0

### Major Changes

- [#553](https://github.com/caravan-bitcoin/caravan/pull/553) [`178b520`](https://github.com/caravan-bitcoin/caravan/commit/178b5203a9346074148cd09d1b32d02bf8701820) Thanks [@jpcummins](https://github.com/jpcummins)! - Upgrade `@trezor/connect-web` from 9.6 to 10.0.1. Trezor stops supporting Connect 9 on December 31, 2026 (https://connect.trezor.io/9/changelog/).

  Connect 10 routes every Trezor call through Trezor Suite: the Suite desktop app (26.7.2+) over a localhost WebSocket, or Trezor Suite Web in a popup on Chromium-based browsers. The Trezor Connect popup and the standalone Trezor Bridge are gone, so Firefox and Safari users need Suite desktop.

  Breaking changes for apps that use `@caravan/wallets`:

  - If you set a Content Security Policy, allow `ws://127.0.0.1:21335` in `connect-src` (for Suite desktop) and `https://suite.trezor.io` in `frame-src` (for Suite Web's bootstrap iframe). A `Cross-Origin-Opener-Policy` of `same-origin` breaks the Suite Web popup; use `same-origin-allow-popups` instead.
  - `TREZOR_CONNECT_URL` (and its `REACT_APP_`/`VITE_` variants) is no longer read. Connect 10 has no `connectSrc` setting.
  - TrezorConnect is now initialized on the first Trezor interaction instead of at import time, so the browser's local network access prompt only appears for users who use a Trezor. If the user blocks that prompt, Trezor interactions use Trezor Suite Web instead of failing.

  Errors thrown by Trezor interactions now carry the TrezorConnect error `code` (e.g. `Browser_LocalNetworkPermissionMissing`), and interaction messages now refer to Trezor Suite instead of the Trezor Connect window.

## 1.0.3

### Patch Changes

- [#549](https://github.com/caravan-bitcoin/caravan/pull/549) [`6a8d9fb`](https://github.com/caravan-bitcoin/caravan/commit/6a8d9fbda4c48a0058d9fd28808b08272350f3d6) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - Fix Jade signing when the signed PSBT comes back in more than one chunk. Jade stayed on "Processing" or failed with `Expected chunk 2, got undefined`. `JadeSignMultisigTransaction` now requests every chunk itself instead of relying on jadets.

  This is #545 again without `Buffer.concat`. Apps that bundle the buffer@4 polyfill rejected the plain `Uint8Array` chunks with `"list" argument must be an Array of Buffers`, which broke every Jade signature in those apps.

- [#547](https://github.com/caravan-bitcoin/caravan/pull/547) [`9d98024`](https://github.com/caravan-bitcoin/caravan/commit/9d980240044e9518134758bc0961375fcc5ccaf1) Thanks [@Shadouts](https://github.com/Shadouts)! - Revert a51322 to restore Jade Plus functionality.

## 1.0.2

### Patch Changes

- [#545](https://github.com/caravan-bitcoin/caravan/pull/545) [`47f6cb4`](https://github.com/caravan-bitcoin/caravan/commit/47f6cb46fa65d3846a0ad4761c7df9fb38870649) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - Fix Jade signing when the signed PSBT comes back in more than one chunk. Jade stayed on "Processing" or failed with `Expected chunk 2, got undefined`. `JadeSignMultisigTransaction` now requests every chunk itself instead of relying on jadets.

## 1.0.1

### Patch Changes

- [#540](https://github.com/caravan-bitcoin/caravan/pull/540) [`c4c4a4d`](https://github.com/caravan-bitcoin/caravan/commit/c4c4a4d8139bb2d8fde48a41856962d74b0bb62e) Thanks [@jbrauck-unchained](https://github.com/jbrauck-unchained)! - Stop Jade address confirmation from timing out. jadets sends `get_receive_address` with a 5 second timeout, but the Jade holds the reply until the user confirms the address on the device. `JadeConfirmMultisigAddress` now sends the call without a timeout.

## 1.0.0

### Major Changes

- [#511](https://github.com/caravan-bitcoin/caravan/pull/511) [`9e10c2b`](https://github.com/caravan-bitcoin/caravan/commit/9e10c2ba17400ee800565358fe78c3e496309be3) Thanks [@bucko13](https://github.com/bucko13)! - Per-cosigner message signing across Ledger, Trezor, Jade, and Coldcard. `SignMessage` normalizes each SDK's native output into `SignMessageResult = {bip32Path, signature, pubkey}` and surfaces SDK errors as `MessageSigningError`. Each `.run()` verifies the returned signature against the cosigner `pubkey` before yielding a result. Breaking: `SignMessage` requires `pubkey` and `.run()` now returns `SignMessageResult`; the verifier, the result type, and the error taxonomy live in the new internal `@caravan/messages` package. BitBox is not supported — its firmware refuses `sign_message` at multisig-purpose cosigner paths (BIP-45/48); only BIP-49/84 are accepted.

### Patch Changes

- Updated dependencies [[`2303478`](https://github.com/caravan-bitcoin/caravan/commit/2303478cbf7e15d85326e2d1d5eaa528e43bebec)]:
  - @caravan/bitcoin@0.4.7
  - @caravan/psbt@2.1.2

## 0.11.0

### Minor Changes

- [#530](https://github.com/caravan-bitcoin/caravan/pull/530) [`d3ca0b1`](https://github.com/caravan-bitcoin/caravan/commit/d3ca0b196a0e28065bcfe2d29debf95fb6b34bd7) Thanks [@Rob-Ferguson](https://github.com/Rob-Ferguson)! - Fix Trezor Connect coin params for Suite 26.8+ by returning shortcuts (`btc`, `test`, `regtest`) from `trezorCoin()` instead of names (`Bitcoin`, `Testnet`, `Regtest`).

## 0.10.1

### Patch Changes

- [#502](https://github.com/caravan-bitcoin/caravan/pull/502) [`9b139f3`](https://github.com/caravan-bitcoin/caravan/commit/9b139f3c2b8b6a9f8fa2e77b425883d773fb46db) Thanks [@bucko13](https://github.com/bucko13)! - Update the Ledger Bitcoin app package.

- [#502](https://github.com/caravan-bitcoin/caravan/pull/502) [`f529483`](https://github.com/caravan-bitcoin/caravan/commit/f529483c859b3068f2f676d9bbf0d6d0f2ed7af1) Thanks [@bucko13](https://github.com/bucko13)! - Update direct dependency versions and remove unused axios declarations.

## 0.10.0

### Minor Changes

- [#468](https://github.com/caravan-bitcoin/caravan/pull/468) [`f7077e8`](https://github.com/caravan-bitcoin/caravan/commit/f7077e893ce1dc4ad14f43fa61726ea90137577e) Thanks [@cc-unchained](https://github.com/cc-unchained)! - BCUR2 support for wallet registration and address confirmation.

## 0.9.5

### Patch Changes

- [#445](https://github.com/caravan-bitcoin/caravan/pull/445) [`7c97bdc`](https://github.com/caravan-bitcoin/caravan/commit/7c97bdcb9b8d47e6a70b9755eb518b6108aae653) Thanks [@Shadouts](https://github.com/Shadouts)! - update some packages

- Updated dependencies [[`7c97bdc`](https://github.com/caravan-bitcoin/caravan/commit/7c97bdcb9b8d47e6a70b9755eb518b6108aae653), [`7c97bdc`](https://github.com/caravan-bitcoin/caravan/commit/7c97bdcb9b8d47e6a70b9755eb518b6108aae653)]:
  - @caravan/bitcoin@0.4.5
  - @caravan/psbt@2.1.0

## 0.9.4

### Patch Changes

- [#446](https://github.com/caravan-bitcoin/caravan/pull/446) [`8af88d7`](https://github.com/caravan-bitcoin/caravan/commit/8af88d78f628b2730ee9201a210a9bca1e837974) Thanks [@cc-unchained](https://github.com/cc-unchained)! - Singular Trezor xpub export with model one fallback and BIP380 fingerprint extraction

- Updated dependencies [[`8af88d7`](https://github.com/caravan-bitcoin/caravan/commit/8af88d78f628b2730ee9201a210a9bca1e837974)]:
  - @caravan/bitcoin@0.4.4
  - @caravan/psbt@2.0.5

## 0.9.3

### Patch Changes

- [#439](https://github.com/caravan-bitcoin/caravan/pull/439) [`8b666ec`](https://github.com/caravan-bitcoin/caravan/commit/8b666ecd201f1e6987cba017f6dd99705454da8e) Thanks [@cc-unchained](https://github.com/cc-unchained)! - Added `deriveXpubToPath` function for BIP32 key derivation and enhanced BCUR2 decoder with progress tracking and refactoring.

## 0.9.2

### Patch Changes

- [#432](https://github.com/caravan-bitcoin/caravan/pull/432) [`815aa3a`](https://github.com/caravan-bitcoin/caravan/commit/815aa3a550612a97785922461d5e255a525d320c) Thanks [@cc-unchained](https://github.com/cc-unchained)! - Generalize BCUR2 encoder. Add support for `bytes` registry item.

## 0.9.1

### Patch Changes

- [#412](https://github.com/caravan-bitcoin/caravan/pull/412) [`ee9e1dd`](https://github.com/caravan-bitcoin/caravan/commit/ee9e1dd3c5b99545b9007fc59239227fefe9a8a4) Thanks [@Shadouts](https://github.com/Shadouts)! - update some packages

- Updated dependencies [[`ee9e1dd`](https://github.com/caravan-bitcoin/caravan/commit/ee9e1dd3c5b99545b9007fc59239227fefe9a8a4)]:
  - @caravan/bitcoin@0.4.2
  - @caravan/psbt@2.0.3

## 0.9.0

### Minor Changes

- [#324](https://github.com/caravan-bitcoin/caravan/pull/324) [`531186a`](https://github.com/caravan-bitcoin/caravan/commit/531186a7031961103752f612566a497557a5678f) Thanks [@Austin-Fulbright](https://github.com/Austin-Fulbright)! - Add support for the jade hardware wallet

## 0.8.2

### Patch Changes

- [#370](https://github.com/caravan-bitcoin/caravan/pull/370) [`944d1e0`](https://github.com/caravan-bitcoin/caravan/commit/944d1e0d6118b6df838125c6045ba6cf1da8ab3b) Thanks [@sambradbury](https://github.com/sambradbury)! - Updated @ledgerhq/hw-app-btc from ^5.34.1 to 10.10.0, updated @ledgerhq/hw-transport-webusb from 6.27.12 to 6.29.8

## 0.8.1

### Patch Changes

- [#345](https://github.com/caravan-bitcoin/caravan/pull/345) [`a3b674e`](https://github.com/caravan-bitcoin/caravan/commit/a3b674ef0de85188856ddb97fb145e83c6061679) Thanks [@benma](https://github.com/benma)! - bump bitbox dependency to support bitbox02 nova devices

## 0.8.0

### Minor Changes

- [#353](https://github.com/caravan-bitcoin/caravan/pull/353) [`cab05cb`](https://github.com/caravan-bitcoin/caravan/commit/cab05cb229fc871d6991fb48f49aa2f3b889d1f8) Thanks [@krrish-sehgal](https://github.com/krrish-sehgal)! - Added BCUR2 encoders in caravan-wallets for supporting psbt-signing.

## 0.7.1

### Patch Changes

- [#355](https://github.com/caravan-bitcoin/caravan/pull/355) [`ed62d7c`](https://github.com/caravan-bitcoin/caravan/commit/ed62d7cc7e2e731a590429c9e092b86a21d5ea1e) Thanks [@bucko13](https://github.com/bucko13)! - add input sequence support for caravan coordinator, psbt transformations, and trezor. Coordinator also gets some cleanup of old patterns that can be circumvented with better psbt tooling

- Updated dependencies [[`ed62d7c`](https://github.com/caravan-bitcoin/caravan/commit/ed62d7cc7e2e731a590429c9e092b86a21d5ea1e), [`ed62d7c`](https://github.com/caravan-bitcoin/caravan/commit/ed62d7cc7e2e731a590429c9e092b86a21d5ea1e)]:
  - @caravan/psbt@2.0.2

## 0.7.0

### Minor Changes

- [#299](https://github.com/caravan-bitcoin/caravan/pull/299) [`f3e9b27`](https://github.com/caravan-bitcoin/caravan/commit/f3e9b2751b3673451fe637b42fc96ac6fea518ab) Thanks [@krrish-sehgal](https://github.com/krrish-sehgal)! - This introduces a support for exporting xpubs in caravan through BCUR2 Qr codes making wallets like seedsigner, jade etc compatible for the mentioned purpose.

## 0.6.2

### Patch Changes

- [#302](https://github.com/caravan-bitcoin/caravan/pull/302) [`69f580a`](https://github.com/caravan-bitcoin/caravan/commit/69f580a8311ef00de521fffa2b40b0d7e2417d76) Thanks [@cc-unchained](https://github.com/cc-unchained)! - bump trezor connect dependency to 9.6.0

## 0.6.1

### Patch Changes

- [#259](https://github.com/caravan-bitcoin/caravan/pull/259) [`e713be4`](https://github.com/caravan-bitcoin/caravan/commit/e713be4583123a53e835dc2e60d673e27c376846) Thanks [@bucko13](https://github.com/bucko13)! - update build dependencies to newer versions and fix polyfills

- Updated dependencies [[`e713be4`](https://github.com/caravan-bitcoin/caravan/commit/e713be4583123a53e835dc2e60d673e27c376846)]:
  - @caravan/bitcoin@0.3.2
  - @caravan/psbt@1.9.4

## 0.6.0

### Minor Changes

- [#253](https://github.com/caravan-bitcoin/caravan/pull/253) [`dbe4f41`](https://github.com/caravan-bitcoin/caravan/commit/dbe4f41f8fdca63b352f334e55c6997b5694905b) Thanks [@bucko13](https://github.com/bucko13)! - Added from string policy conversion for KeyOrigins

## 0.5.1

### Patch Changes

- [#183](https://github.com/caravan-bitcoin/caravan/pull/183) [`4402ea1`](https://github.com/caravan-bitcoin/caravan/commit/4402ea13c9b2328c21f35f4164c4f207b20e7d1e) Thanks [@bucko13](https://github.com/bucko13)! - bump trezor connect dependency

## 0.5.0

### Minor Changes

- [#163](https://github.com/caravan-bitcoin/caravan/pull/163) [`205ced7`](https://github.com/caravan-bitcoin/caravan/commit/205ced73dc1dfa1d10f28e18371dbb70d4dcdf5d) Thanks [@kimlwh](https://github.com/kimlwh)! - bump @trezor/connect-web from 9.1.12 to 9.4.7

## 0.4.5

### Patch Changes

- [#159](https://github.com/caravan-bitcoin/caravan/pull/159) [`3e4b783`](https://github.com/caravan-bitcoin/caravan/commit/3e4b7837242a3f01a023b7d01fdec83af3d47df6) Thanks [@chadchapnick](https://github.com/chadchapnick)! - include addressType for accurate PSBT translation in SignMultisigTransaction

## 0.4.4

### Patch Changes

- [#156](https://github.com/caravan-bitcoin/caravan/pull/156) [`a35893d`](https://github.com/caravan-bitcoin/caravan/commit/a35893d3f2733b8ba6661bc955713813daa3a75d) Thanks [@chadchapnick](https://github.com/chadchapnick)! - support regtest network in coldcard and custom interactions

## 0.4.3

### Patch Changes

- [#153](https://github.com/caravan-bitcoin/caravan/pull/153) [`480761b`](https://github.com/caravan-bitcoin/caravan/commit/480761b3c7c8a8708978a22bacf11442dd6d4868) Thanks [@bucko13](https://github.com/bucko13)! - fix an issue where caravan/bitcoin couldn't be pre-bundled

## 0.4.2

### Patch Changes

- [#151](https://github.com/caravan-bitcoin/caravan/pull/151) [`5c3c456`](https://github.com/caravan-bitcoin/caravan/commit/5c3c456d78e8ab017cb960027d316cff98dc3ca2) Thanks [@bucko13](https://github.com/bucko13)! - fix bundling of internal dependencies

## 0.4.1

### Patch Changes

- [#149](https://github.com/caravan-bitcoin/caravan/pull/149) [`baee2cd`](https://github.com/caravan-bitcoin/caravan/commit/baee2cd3c95db7ead90ff672ad1ce506cf2c6a57) Thanks [@bucko13](https://github.com/bucko13)! - move bitbox to normal dependency

## 0.4.0

### Minor Changes

- [#147](https://github.com/caravan-bitcoin/caravan/pull/147) [`0a73b09`](https://github.com/caravan-bitcoin/caravan/commit/0a73b094984fd59c7564eda0fa31eb8f05b96927) Thanks [@bucko13](https://github.com/bucko13)! - Adds support for translatePSBT for segwit PSBTs. This enables loading tx data directly from a psbt for ledger and trezor

### Patch Changes

- Updated dependencies [[`0a73b09`](https://github.com/caravan-bitcoin/caravan/commit/0a73b094984fd59c7564eda0fa31eb8f05b96927)]:
  - @caravan/psbt@1.6.0

## 0.3.0

### Minor Changes

- [#117](https://github.com/caravan-bitcoin/caravan/pull/117) [`d0e08e8`](https://github.com/caravan-bitcoin/caravan/commit/d0e08e872a63011d2ed72b6b9a68e54db1649b44) Thanks [@benma](https://github.com/benma)! - Add support for the BitBox02 hardware wallet

## 0.2.4

### Patch Changes

- [#108](https://github.com/caravan-bitcoin/caravan/pull/108) [`2a8f502`](https://github.com/caravan-bitcoin/caravan/commit/2a8f5022119dea9ce04903a2f1866de66fc39940) Thanks [@bucko13](https://github.com/bucko13)! - fixes an import issue when used in as an external dep

- Updated dependencies [[`2a8f502`](https://github.com/caravan-bitcoin/caravan/commit/2a8f5022119dea9ce04903a2f1866de66fc39940)]:
  - @caravan/psbt@1.4.1

## 0.2.3

### Patch Changes

- [#104](https://github.com/caravan-bitcoin/caravan/pull/104) [`400cb08`](https://github.com/caravan-bitcoin/caravan/commit/400cb084f58d1549a7eee2ce35f3f8683f79f975) Thanks [@bucko13](https://github.com/bucko13)! - \* caravan/psbt has new functions ported from caravan/bitcoin for legacy interactions with upgraded libs
  - caravan/wallets uses the upgraded versions of translatedPsbt to support taproot outputs
  - caravan coordinator now supports S2TR, better regtest support and other QoL improvements
- Updated dependencies [[`400cb08`](https://github.com/caravan-bitcoin/caravan/commit/400cb084f58d1549a7eee2ce35f3f8683f79f975)]:
  - @caravan/psbt@1.4.0

## 0.2.2

### Patch Changes

- [#102](https://github.com/caravan-bitcoin/caravan/pull/102) [`7e34665`](https://github.com/caravan-bitcoin/caravan/commit/7e34665ec9c220407cb1713eaaea5c41bed26b1f) Thanks [@bucko13](https://github.com/bucko13)! - move internal deps to devDependencies

- Updated dependencies [[`7e34665`](https://github.com/caravan-bitcoin/caravan/commit/7e34665ec9c220407cb1713eaaea5c41bed26b1f)]:
  - @caravan/psbt@1.3.2

## 0.2.1

### Patch Changes

- [#98](https://github.com/caravan-bitcoin/caravan/pull/98) [`24cfb7b`](https://github.com/caravan-bitcoin/caravan/commit/24cfb7bd41c6f767c195f40044d0377edcd6dff4) Thanks [@bucko13](https://github.com/bucko13)! - update caravan/multisig dependency to remove a "real" version

- Updated dependencies [[`24cfb7b`](https://github.com/caravan-bitcoin/caravan/commit/24cfb7bd41c6f767c195f40044d0377edcd6dff4)]:
  - @caravan/psbt@1.3.1

## 0.2.0

### Minor Changes

- [#91](https://github.com/caravan-bitcoin/caravan/pull/91) [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3) Thanks [@bucko13](https://github.com/bucko13)! - upgrading psbt generation to support taproot outputs and new caravan/psbt utils

### Patch Changes

- [#91](https://github.com/caravan-bitcoin/caravan/pull/91) [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3) Thanks [@bucko13](https://github.com/bucko13)! - fixes an issue where esbuild was polyfilling process.env which breaks the ability to override trezor connect settings and pass other env vars at run time in dependent applications

- Updated dependencies [[`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3), [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3), [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3), [`0d81717`](https://github.com/caravan-bitcoin/caravan/commit/0d81717fade918ec337093e3dc4c3862662d20c3)]:
  - @caravan/psbt@1.3.0
  - @caravan/bitcoin@0.2.0
  - @caravan/multisig@2.0.0

## 0.1.2

### Patch Changes

- [#41](https://github.com/caravan-bitcoin/caravan/pull/41) [`7e055cd`](https://github.com/caravan-bitcoin/caravan/commit/7e055cd93acaaeeb74fd7fb7d31bc7e26f7c9820) Thanks [@bucko13](https://github.com/bucko13)! - Fix TrezorConnect default import for some build systems

## 0.1.1

### Patch Changes

- [#30](https://github.com/caravan-bitcoin/caravan/pull/30) [`baf9a7d`](https://github.com/caravan-bitcoin/caravan/commit/baf9a7d262d22752bb7fa723e1b681b1e86fe89c) Thanks [@bucko13](https://github.com/bucko13)! - Future-proof legacy version checking for Ledger bitcoin app

## 0.1.0

### Minor Changes

- [#18](https://github.com/caravan-bitcoin/caravan/pull/18) [`df50672`](https://github.com/caravan-bitcoin/caravan/commit/df506724b82c65ac47012e8da8a962e34611790e) Thanks [@bucko13](https://github.com/bucko13)! - - Makes package.jsons more explicit for wallets and bitcoin.
  - caravan/bitcoin now exports its types explicitly

### Patch Changes

- Updated dependencies [[`df50672`](https://github.com/caravan-bitcoin/caravan/commit/df506724b82c65ac47012e8da8a962e34611790e)]:
  - @caravan/bitcoin@0.0.2

## 0.0.1

### Patch Changes

- [#15](https://github.com/caravan-bitcoin/caravan/pull/15) [`a39dfde`](https://github.com/caravan-bitcoin/caravan/commit/a39dfde2aab9908370bc5eea032960b1939f1e14) Thanks [@bucko13](https://github.com/bucko13)! - maintenance patch to cleanup dependencies

- Updated dependencies [[`a39dfde`](https://github.com/caravan-bitcoin/caravan/commit/a39dfde2aab9908370bc5eea032960b1939f1e14)]:
  - @caravan/bitcoin@0.0.1

## 0.0.0

### Major Changes

- [#1](https://github.com/caravan-bitcoin/caravan/pull/1) [`bba4758`](https://github.com/caravan-bitcoin/caravan/commit/bba47584018891aad88f2665521f2f8e4025beb2) Thanks [@bucko13](https://github.com/bucko13)! - initial publication of new monorepo-based packages and app

### Patch Changes

- [#3](https://github.com/caravan-bitcoin/caravan/pull/3) [`d21ef4a`](https://github.com/caravan-bitcoin/caravan/commit/d21ef4a80486eb8f58f58f8032c15e91239c6515) Thanks [@bucko13](https://github.com/bucko13)! - resolves some linting errors with fix to lint rules and command

## [1.0.4](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v1.0.3...unchained-wallets-v1.0.4) (2024-01-29)

### Bug Fixes

- **trezor:** pin connect url to stable version ([5b256bf](https://github.com/unchained-capital/unchained-wallets/commit/5b256bf6ffcd259a74251442f06038e7ce2570bf))

## [1.0.3](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v1.0.2...unchained-wallets-v1.0.3) (2023-11-17)

### Bug Fixes

- lock ledger dependencies to avoid js errors ([f115e68](https://github.com/unchained-capital/unchained-wallets/commit/f115e686d90669bceb13c056eac29f12109e6764))

## [1.0.2](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v1.0.1...unchained-wallets-v1.0.2) (2023-11-06)

### Bug Fixes

- actions yaml bugs ([c7e05cf](https://github.com/unchained-capital/unchained-wallets/commit/c7e05cf417e6fce958fc94bf1b910a646ad6e42a))

## [1.0.1](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v1.0.0...unchained-wallets-v1.0.1) (2023-11-06)

### Bug Fixes

- random commit to bump publish task ([ab74787](https://github.com/unchained-capital/unchained-wallets/commit/ab7478711b7e499f04aef455bb7e62456df56beb))

## [1.0.0](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v0.6.2...unchained-wallets-v1.0.0) (2023-11-06)

### ⚠ BREAKING CHANGES

- jsdoc removal, typescript, and v1.0.0

### Features

- bumps complexity value to allow committing of typescript refactor ([6faa816](https://github.com/unchained-capital/unchained-wallets/commit/6faa816a719f97132f4fa679c49894cf007eea15))
- jsdoc removal, typescript, and v1.0.0 ([59eeb94](https://github.com/unchained-capital/unchained-wallets/commit/59eeb94511ce1e3dd7fc1fe2e73a098e3781b282))
- refactors bcur and coldcard to typescript ([2816238](https://github.com/unchained-capital/unchained-wallets/commit/281623823293a47f10d244766c6a44f7eaf855a4))
- refactors custom.js and tests to ts ([6b9be3b](https://github.com/unchained-capital/unchained-wallets/commit/6b9be3b315ddf06e4f9fca59cc8fd0baea6912ce))
- refactors hermit.js and tests to ts ([a9cc4c4](https://github.com/unchained-capital/unchained-wallets/commit/a9cc4c426de41143536fc17550b39ad75404073e))
- refactors trezor.js and tests to ts ([e5a431b](https://github.com/unchained-capital/unchained-wallets/commit/e5a431b92c1700d79b987c82d2251f66614b7334))
- removes redundant docstrings ([67c19f2](https://github.com/unchained-capital/unchained-wallets/commit/67c19f217c10444e8f300b2e8ac47c744cb213bb))

### Bug Fixes

- vite env vars for trezor ([85762ee](https://github.com/unchained-capital/unchained-wallets/commit/85762ee683299e34d391bd1eb1997389d0afa22e))

## [0.6.2](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v0.6.1...unchained-wallets-v0.6.2) (2023-10-26)

### Bug Fixes

- remove unused dependency which causes some downstream issues ([2aaa241](https://github.com/unchained-capital/unchained-wallets/commit/2aaa2416f8296022dd82c05eda0d443c5f0eddff))

## [0.6.1](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v0.6.0...unchained-wallets-v0.6.1) (2023-10-20)

### Bug Fixes

- bump @trezor/connect-web patch to fix downstream bug ([cc0beb1](https://github.com/unchained-capital/unchained-wallets/commit/cc0beb14e19bb6689182566ca8a434edc0a27196))

## [0.6.0](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v0.5.3...unchained-wallets-v0.6.0) (2023-09-14)

### Features

- trezor service dev URLs default to browser host. dont assume local ([3d7ffb3](https://github.com/unchained-capital/unchained-wallets/commit/3d7ffb36d5eba3577856b8ca1f071eac8be6b5ed))

## [0.5.3](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v0.5.2...unchained-wallets-v0.5.3) (2023-09-08)

### Bug Fixes

- update packages audit and uc-bitcoin ([3ba84c8](https://github.com/unchained-capital/unchained-wallets/commit/3ba84c87366921ec769fff7a3daee03208eeefbb))

## [0.5.2](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v0.5.1...unchained-wallets-v0.5.2) (2023-04-11)

### Bug Fixes

- change old cjs require to esm imports ([4361e47](https://github.com/unchained-capital/unchained-wallets/commit/4361e47887e5dc807a8e881fcb9b7d437ea4fe5b))

## [0.5.1](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v0.5.0...unchained-wallets-v0.5.1) (2023-03-31)

### Bug Fixes

- **dependencies:** bump uc-bitocin dependency ([cfa65ba](https://github.com/unchained-capital/unchained-wallets/commit/cfa65ba5443f711eb925bdf2779a78235b5e84e5))

## [0.5.0](https://github.com/unchained-capital/unchained-wallets/compare/unchained-wallets-v0.4.1...unchained-wallets-v0.5.0) (2023-03-31)

### Features

- **policy:** order key origins when instantiating wallet policy ([80afda2](https://github.com/unchained-capital/unchained-wallets/commit/80afda2e8f9f89994e399386f5c89cb5aaab3727))
- **policy:** prefer uuid over name from wallet config ([95a9fd5](https://github.com/unchained-capital/unchained-wallets/commit/95a9fd55633cd7bac49c498c999bbb12ebda005f))

### Bug Fixes

- update readme with instructions on how to develop and use locally ([9098e67](https://github.com/unchained-capital/unchained-wallets/commit/9098e671d4d62a63e8bb16680792fda4df93b1dc))

## Changelog

## Version 0.1.0

## Changed

- Using webusb for ledger interactions rather than u2f
- not requiring verification for public key export
- updating ledger dependencies

## Version 0.0.11

### Changed

- (Minor) bumped dependency versions

## Version 0.0.10

### Added

- `ExportExtendedPublicKey` API works for Ledger devices now.

## Version 0.0.9

### Changed

- Major refactoring of API, interaction class hierarchy, and documentation.

## Version 0.0.8

### Added

- `CHANGELOG.md` file
- Implemented `GetMetadata` for Trezor & Ledger devices

### Changed

- API is unified, instead of calling `HardwareWalletExportPublicKey`
  and `HermitExportPubliicKey` you can now call `ExportPublicKey` and
  you will get back an instance of the correct class. This is a
  breaking change, as `HardwareWalletExportPublicKey` is no longer
  defined.
- Refactored Ledger API classes to no longer pass around an unneeded
  `network` parameter.
- Refactored Hermit API classes with properties & methods to make it
  easier to understand whether they read vs. display AND read QR codes
  as well as to more easily extract their encoded data. This is a
  breaking change, as encoded data was previously returned in the
  `messages` object; it is now available directly on the interaction
  via the `request()` method.
- Input & output amounts are forced to BigNumber.
- Updated dependency on `unchained-bitcoin` to `^0.0.6`
