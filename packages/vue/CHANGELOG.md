# @streamerbot/vue

## 2.0.3

### Patch Changes

- Only call GetEvents automatically on websocketServer source
- Updated dependencies
  - @streamerbot/client@2.0.2

## 2.0.2

### Patch Changes

- Updated cjs/mjs exports
- Updated dependencies
  - @streamerbot/client@2.0.1

## 2.0.0

### Major Changes

- ## Breaking change for NodeJS

  This library is now using native node WebSocket (available in Node v24 by default) by default.
  The older "ws" dependency has been fully removed.

  Streamer.bot v1.0.5 (currently in alpha) is also required to use this version with NodeJS clients.
  Please update your streamer.bot installation to v1.0.5 or later before updating to this version of the client.

  **Frontend web/browser clients are unaffected by this change and will continue to work as before.**

### Patch Changes

- Updated dependencies
  - @streamerbot/client@2.0.0

## 1.12.2

### Patch Changes

- Fix .on('\*') subscriptions
- Updated dependencies
  - @streamerbot/client@1.12.2

## 1.12.1

### Patch Changes

- Allow .on style subscription strings in subscribe option
- Updated dependencies
  - @streamerbot/client@1.12.1

## 1.12.0

### Minor Changes

- Support for event subscriptions from any Stremaer.bot version, add Kick support.

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.12.0

## 1.11.0

### Minor Changes

- Add basic logger implementation with custom overrides

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.11.0

## 1.10.0

### Minor Changes

- Add custom event response helpers, fix straggling event listener bug

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.10.0

## 1.9.5

### Patch Changes

- handle partial WebSocket server auth (enforce for all requests = false)
- Updated dependencies
  - @streamerbot/client@1.9.5

## 1.9.4

### Patch Changes

- fix for NodeJS environments
- Updated dependencies
  - @streamerbot/client@1.9.4

## 1.9.3

### Patch Changes

- fix handshake failure on unknown message received in NodeJS environments
- Updated dependencies
  - @streamerbot/client@1.9.3

## 1.9.2

### Patch Changes

- NodeJS fixes
- Updated dependencies
  - @streamerbot/client@1.9.2

## 1.9.1

### Patch Changes

- fix: properly pass modified req object to sendMessage
- Updated dependencies
  - @streamerbot/client@1.9.1

## 1.9.0

### Minor Changes

- add support for getUserPronouns, twitch replies, and specific youtube broadcast'

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.9.0

## 1.8.3

### Patch Changes

- add useGlobalVariable composable, StreamerbotGlobalVariable component

## 1.8.1

### Patch Changes

- fix: remove AbortSignal.any()
- Updated dependencies
  - @streamerbot/client@1.9.0

## 1.8.0

### Minor Changes

- add support for authentication, Streamer.bot v0.2.5

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.8.0

## 1.7.0

### Minor Changes

- add global variable requests

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.7.0

## 1.6.0

### Minor Changes

- Streamer.bot v0.2.5 updates

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.6.0

## 1.5.0

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.5.0

## 1.4.1

### Patch Changes

- fix exports

## 1.3.2

### Minor Changes

- add payload types, general bug fixes

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.4.0

## 1.3.1

### Patch Changes

- 77c305a: add scheme option to vue package
- Updated dependencies [77c305a]
  - @streamerbot/client@1.3.1

## 1.3.0

### Minor Changes

- 76a55f7: add scheme option to support wss://

### Patch Changes

- Updated dependencies [76a55f7]
  - @streamerbot/client@1.3.0

## 1.2.1

### Patch Changes

- Add bufferutil to deps
- Updated dependencies
  - @streamerbot/client@1.2.1

## 1.2.0

### Minor Changes

- dd1f09c: Bring events up to date for Streamer.bot v0.2.3, add new custom trigger requests, update docs

### Patch Changes

- Updated dependencies [dd1f09c]
  - @streamerbot/client@1.2.0

## 1.1.0

### Minor Changes

- Add new Streamer.bot connection source field, bump deps.

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.1.0

## 1.0.0

### Major Changes

- Initial Release

### Patch Changes

- Updated dependencies
  - @streamerbot/client@1.0.0
