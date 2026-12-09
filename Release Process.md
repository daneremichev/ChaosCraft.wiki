# Release Process

Releases are automated with GitHub Actions.

## CI

On every push to `main` (and PRs): `ruff check .`, `mypy src/chaoscraft/domain`, `pytest`.

## Release

Pushing a `v*` tag builds the exe with PyInstaller, copies the affix data, zips
`dist/ChaosCraft`, and publishes a GitHub release with the zip as an asset. The release body
is a curated `Changes / Assets / Requirements` block.

### Manual release steps

1. Bump `version` in `pyproject.toml`.
2. Commit, tag `vX.Y.Z`, push `main` + the tag.

### Gotchas

- The workflow **must** declare `permissions: contents: write` — otherwise the
  `softprops/action-gh-release` step fails with 403 while the build/zip steps still succeed.
- Re-running the workflow (after editing it) only updates **assets**, not the release body,
  because `softprops/action-gh-release@v2` does not overwrite an existing release's body. To
  change the body, patch the release via the REST API.
