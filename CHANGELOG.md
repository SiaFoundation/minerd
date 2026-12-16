## 0.5.8 (2026-12-16)

### Features

- Update go.sia.tech/web/walletd from v0.36.2 to v0.37.1.

### Fixes

- Update walletd from v2.16.1 to v2.16.2.

## 0.5.7 (2026-11-30)

### Fixes

- Update go.sia.tech/walletd/v2 from v2.16.0 to v2.16.1.

## 0.5.6 (2026-11-09)

### Features

- Update walletd dependency to v2.16.0.

### Fixes

- Update coreutils to v0.25.2

## 0.5.5 (2026-07-13)

### Fixes

- Update go.sia.tech/core to v0.21.6.
- Update go.sia.tech/coreutils to v0.23.5.
- Update go.sia.tech/walletd/v2 to v2.15.2.

## 0.5.3 (2026-07-06)

### Fixes

- Updated coreutils to v0.23.3

## 0.5.2 (2026-07-05)

### Fixes

- Update coreutils to v0.23.2 and core to v0.21.4

## 0.4.0 (2026-07-03)

### Breaking Changes

- Update core to v0.21.2 and coreutils to v0.23.0

## 0.3.4 (2026-04-27)

### Features

- Update Go to 1.26.0.
- Update walletd dependency from 2.11.0 to 2.12.0.

### Fixes

- Update core from v0.19.1 to v0.20.0.
- Update coreutils dependency from 0.19.0 to 0.20.0.
- Update coreutils dependency from 0.21.0 to 0.21.1.
- Update coreutils from 0.21.2 to 0.21.3.
- Update walletd UI dependency from 0.34.5 to 0.35.0.

## 0.3.3 (2025-11-19)

### Fixes

- Fixed missing build info.
- Update core dependency from 0.17.5 to 0.18.0.

## 0.3.2 (2025-10-06)

### Features

- Update walletd dependency from v2.10.5 to v2.11.0.

#### Add support for V2 Final Cut Hardfork

Includes minor improvements to the consensus state and accumulator in preparation for instant syncing and light node support.

### Fixes

- Fix empty target being returned after final cut activation.

## 0.3.1 (2025-09-18)

### Features

- Update core to v0.17.5 and coreutils to v0.18.4

## 0.3.0 (2025-08-26)

### Breaking Changes

- Remove support for Zen testnet.
- Update core and coreutils dependencies to support difficulty adjustment - hardfork.

## 0.2.13 (2025-08-11)

### Fixes

- Update UI from v0.34.1 to v0.34.2.

## 0.2.12 (2025-07-01)

### Fixes

- Update coreutils from 0.16.3 to 0.16.4
- Update walletd from 2.10.3 to 2.10.4

## 0.2.11 (2025-06-25)

### Fixes

- Update walletd dependency from 2.10.2 to 2.10.3

## 0.2.10 (2025-06-19)

### Fixes

- Update coreutils to v0.16.3 and core to v0.14.0

## 0.2.9 (2025-06-17)

### Fixes

- Update coreutils to v0.16.2 core to v0.13.2 and walletd to v2.10.2

## 0.2.8 (2025-06-16)

### Fixes

- Update `go.sia.tech/web/walletd` dependency from 0.29.3 to 0.30.0

## 0.2.7 (2025-06-16)

### Features

- Added [GET] /syncer/peers and [POST] /syncer/connect

## 0.2.6 (2025-06-14)

### Fixes

- Update core to v0.13.2 and coreutils to v0.16.1

## 0.2.5 (2025-06-10)

### Features

#### Add MaxTemplateAge as a config option to config file and CLI.

This allows for limiting the age of templates. When the max age is set to a
value > 0, templates will be invalidated once they reach the specified age.

### Fixes

- Update coreutils from 0.15.2 to 0.16.0.

## 0.2.2 (2025-06-02)

### Features

- Add 'commitment' field to `/getblocktemplate` endpoint.

## 0.2.1 (2025-05-27)

### Fixes

- Add migration code for consensus db.
