# @press/cli

## 0.5.4

### Patch Changes

- Server: upgrade the web framework to One 2.24.0 with React 19.3.1, React Native 0.88.1, Tamagui 3.3.3 and Vite 8.4.0, which is outside the GHSA-p4f5-76q4-ffq7 ranges. The CLI itself is unchanged.

## 0.5.3

### Patch Changes

- Harden CLI keychain storage (atomic 0600 file writes, fail-closed reads, rooted macOS Keychain FFI buffers), request timeouts, strict unknown-flag rejection across all subcommands, atomic `press page set` password updates, Linux `xdg-open` fallback, and seam-free release binary builds by default.
- Server and web hardening in the same release: enforce active-ban checks and `PRESS_ADMIN_EMAILS`-derived roles across `/api/whoami` and CLI auth flows, rate-limit `POST` and `GET` Basic password attempts on `/p/*`, block control-char and dot-segment open redirects in `/login`, make blob overwrites and DB boot migrations atomic/serialized, emit `Connection: close` on `413` responses, and enforce `oxlint --deny-warnings` + `knip`.

## 0.5.2

### Patch Changes

- Build and release with Bun 1.4.3 only; nub is removed from the toolchain.

## 0.5.1

### Patch Changes

- 1568db2: Fix the macOS arm64 release binary signature. Release builds use Bun 1.4.3, and the release workflow fails the tag unless the packaged artifact passes `codesign --verify --strict` and `press --version`.

## 0.5.0

### Minor Changes

- Add `press login --device`, an RFC 8628-shaped second front door for
  headless/remote CLIs (user code + `/cli/activate` consent, PKCE poll).
  Loopback remains the default. Tokens persist via macOS Keychain, then a
  last-resort 0600 XDG file store (`$XDG_CONFIG_HOME/press/tokens.json`),
  then `PRESS_TOKEN`. The minted token is never printed.
- Audit follow-up on the same release: banned sessions no longer read
  protected pages; `/p/` opens blobs with `O_NOFOLLOW` (documented ABA-swap
  residual); device activate GETs share the per-user rate budget; expired
  `cli:*` verification rows are swept (additive index `0003`); move/patch
  JSON is capped by `PRESS_MAX_METADATA_BYTES`. Operators must apply
  migration `0003` (`verification_expires_at_idx`) on existing instances.

## 0.4.0

### Minor Changes

- Standalone binaries are rebuilt from the security ultra-audit follow-up: the
  CLI authorize flow gains a same-origin consent step (server-owned pending
  record, approval page, loopback code minted only after a CSRF-protected POST),
  admin authority moves to config, the Better Auth admin plugin is dropped, and
  publish/ACL/input hardening lands (F-12..F-20, M-1..M-3). The CLI loopback
  contract itself is unchanged; the release carries the hardened server + CLI
  build for the mirrored web image.

## 0.3.1

### Patch Changes

- Make standalone release builds resolve workspace source directly so native CI builders do not
  depend on nondeterministic install-time workspace links.

## 0.3.0

### Minor Changes

- 8c7e55d: Ship standalone macOS arm64 and Linux x64 executables with exact version output,
  checksummed release archives, and compiled-binary acceptance coverage.

## 0.2.0

### Minor Changes

- 8f580d0: Add `press move` with permanent old-path redirects, explicit no-redirect moves,
  cross-collection ACL preservation, shared redirect-mode constants, and
  machine-readable source/destination output.

### Patch Changes

- Updated dependencies [8f580d0]
  - @press/core@0.2.0

## 0.1.1

### Patch Changes

- d60cced: Fix macOS keychain token storage so `press login` writes tokens without argv or TTY access and fails closed on read-back mismatch.
