# TaskApp 1.0.2+3

Built manually (`.github/workflows/release.yml` is currently not functional) from
[Mercilith/TaskApp](https://github.com/Mercilith/TaskApp) commit
`0be9666462f27d3c8fe19b992a2f240d9d85512a`.

- Android: `app-release.apk` — signed with the checked-in debug keystore, installs
  cleanly as an update over any existing debug or previous release build.
  SHA-256: `17c664273933776088d8e085f01c3db1d3577eb9910e4de926a5085f2afa163a`
- Windows: not built this release — no Windows build environment was available
  in the session that produced this build.

Verified before build: `flutter analyze` clean, `flutter test --exclude-tags=flaky-ci`
(211 tests) passing.

## Changes since v1.0.1+2

```
0be9666 fix: cleanup-artifacts workflow never matched any artifacts
309d25e fix: delete expired artifacts too in cleanup workflow
bfe8778 chore: bump version to 1.0.2+3 for next public release
44c0db9 Modernize UI with card-based layouts and subtle animations (#85)
e27aacf feat: add resync-on-reconnect, topic rotation, and Ed25519 signing to sync (#84)
30a7725 fix: replay retained MQTT state so offline devices catch up on sync (#83)
5db77c6 feat: add nightly workflow to clean up old build artifacts (#81) (#82)
a2755d8 feat: add optional time-of-day tag to tasks (#77) (#80)
482bc1b fix: log a completion when checking off a zero-count checkbox task (#78) (#79)
```
