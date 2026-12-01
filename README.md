# Tabularis + inline comments

Upstream [TabularisDB/tabularis](https://github.com/TabularisDB/tabularis), rebuilt for macOS (Apple Silicon) with `patches/` applied: table comments next to table names in the sidebar, column comments under column names in the data grid.

- `.github/workflows/patched-release.yml` checks upstream daily, applies the patches to the latest release, builds, and publishes `<tag>-comments` here.
- The built app's updater points at this repo's releases (`updater.key.pub`), so the built-in updater keeps the patch.
- First install: download the `.dmg` from Releases, then run `xattr -cr /Applications/tabularis.app` (ad-hoc signed, not notarized).
- Patch source: branch `comments-inline`. If a patch stops applying, rebase that branch on the new tag and regenerate `patches/comments-inline.patch`.
