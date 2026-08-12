# TaskApp 1.0.2+4

Built manually (`.github/workflows/release.yml` is currently not functional — the
Android and Windows builds themselves succeed, but the `actions/upload-artifact@v4`
step fails, which skips the `publish-release` job) from
[Mercilith/TaskApp](https://github.com/Mercilith/TaskApp) commit
`860a927d6e46f4b927f93784807c36a9c1c8b6c3`.

- Android: `TaskApp-v1.0.2+4.apk` — signed with the checked-in debug keystore,
  installs cleanly as an update over any existing debug or previous release build.
  SHA-256: `c8d181bd2c53b61371b3c4dce5c960ff053e9fd41e35b236ac1446a71607cdb4`
- Windows: not built this release — no Windows build environment was available
  in the session that produced this build.

Verified before build: `flutter analyze` clean, `flutter test --exclude-tags=flaky-ci`
(211 tests) passing, plus a full CI run of the same analyze/test/build steps on
[workflow run 31560350913](https://github.com/Mercilith/TaskApp/actions/runs/31560350913)
(both platform jobs completed their build/analyze/test steps successfully; only the
artifact-upload step failed).

## Changes since v1.0.2+3

```
860a927 feat: animate Today-screen category/project section collapse
```

Today screen category/project sections now smoothly grow/shrink when expanded or
collapsed (via a new shared `AnimatedCollapse` widget in `mercilith_app_template`)
instead of the task list disappearing/appearing instantly — the header's chevron
was already animated, this brings the content in line with it.
