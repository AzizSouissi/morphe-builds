# morphe-builds

Personal Morphe-patched APKs, built by GitHub Actions and installed/updated on my phone by Obtainium. Not an official distribution; patch your own apps with [Morphe](https://morphe.software/).

- Builder: [j-hc/revanced-magisk-module](https://github.com/j-hc/revanced-magisk-module) (template copy, see `CONFIG.md`).
- Apps and patch exclusions: `config.toml` (mirrors the Morphe Manager selections exported 2026-12-15).
  - YouTube, Reddit: `MorpheApp/morphe-patches`
  - Facebook: `SysAdminDoc/Hushfacebook`
  - Instagram, X: `crimera/piko`
- Schedule: `ci.yml` checks twice a day and builds only when a patch source publishes a new release.
- Signing: patching uses the builder's throwaway key. A separate step then re-signs with the personal
  Morphe Manager key (secrets `MORPHE_KEYSTORE_B64`, `MORPHE_KEYSTORE_PASSWORD`, `MORPHE_KEY_ALIAS`), using
  Google's `apksigner`, and fails the build unless the only signer is `vars.EXPECTED_CERT_SHA256`.
  So third-party patch code never runs while the personal key is present.
- Releases: one per app, tagged `<app>-<build>`; the 3 newest per app are kept for rollback.

Rebuild manually: Actions → Build APKs → Run workflow.
Rollback: install an older release's APK (same key, so it installs over the current one only if the
version is not lower; otherwise uninstall first).
