# Changelog

All notable changes to this project are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Removed
- Homebrew bottles for Intel Macs. Homebrew no longer builds Intel bottles for
  Rust, LLVM and OpenSSL, so the Intel jobs failed and kept the arm64 bottles
  from being published.

## [0.17.4] — 2026-12-01

### Fixed
- `publish-signing-public-keys` re-signs every APT `Release`/`InRelease` with
  the current key, so a signing-key rotation no longer leaves the indexes
  signed by the old key after the no-op publish gate.
- The exported keyring keeps the previously published public key alongside the
  new one, so a rotation publishes a transition keyring instead of dropping
  the old key immediately. The workflow now checks that both keys are in the
  published `openrtmp.asc`/`openrtmp.gpg`.
- A rotation deploys the keyring first and waits for that upload, then
  publishes the re-signed metadata (`publish-sftp.yml -f target=keys`), so no
  client sees a K1-signed `InRelease` while the site still serves K0 only.

### Changed
- The package website has a new layout: a hero with a platform index, tabbed
  install snippets for every supported ecosystem (each with copy button), and
  a verification section that states the signing-key fingerprint. The generated
  directory indexes reuse the same theme, and the platform choice is remembered
  in `localStorage`. Both still build from plain static files, so the SFTP
  publisher is unchanged.
- APT setup uses the deb822 `.sources` format (default since Ubuntu 24.04)
  instead of one-line `.list` files, and the site serves the same
  `favicon.svg` as openrtmp.org.
- The website ships an `.htaccess` cache policy: HTML is revalidated on every
  request, CSS/JS/SVG may be reused for five minutes, and package files keep
  their default caching.

### Fixed
- Repository placeholder files (`.gitkeep`) are no longer published or linked:
  they are gone from the package trees, the directory indexes skip dotfiles,
  the SFTP mirror excludes them, and the site publish removes the copies that
  were already uploaded.
- The Alpine and RPM completeness checks require the runtime to share one
  revision with its siblings: runtime/development/static for Alpine and
  runtime/development for RPM. The development packages pin the runtime
  exactly, so a mixed `-rN`/`-N.<dist>` set is not installable even though it
  was reported as a complete release.
- The APT publish job publishes the architectures that built successfully when
  another matrix leg fails, so one emulated i386 DNS failure no longer
  discards every other package. A retry that adds no packages skips the
  metadata/signing/commit, and a failed Pages dispatch can be retried without
  rewriting metadata or advancing `main`.
- The package-version validation checks each APT publish step's own no-op gate
  instead of matching the condition anywhere in the workflow.
- The Debian i386 APT build runs its container with moby's pinned
  seccomp/v0.2.3 profile, which allows `socketcall(2)`. Docker 29.4.2 on the
  ubuntu-26.04 runner image denied that syscall, so Debian i386 glibc had no
  network and the job failed before compiling; other architectures use direct
  socket syscalls and were unaffected.
