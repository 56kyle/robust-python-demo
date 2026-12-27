# Releasing

This project uses Commitizen as the version and changelog authority. Nox exposes the same validation, build, bundling, and publication commands locally and in CI. An annotated `v*` tag on a merged `main` commit triggers automated release publication across GitHub, GitLab, and Bitbucket.

Stable tags (`vX.Y.Z`) publish to PyPI. Release candidate tags (`vX.Y.Z-rc.N`) run the full build, smoke-test, and bundle pipeline without publishing to immutable registries.

## Local interfaces

Run these commands through the locked automation launcher on every provider:

```console
uv run --locked --only-group automation nox -s release-preview
uv run --locked --only-group automation nox -s release-prepare -- <major|minor|patch|version> [--prerelease rc]
uv run --locked --only-group automation nox -s release-check
uv run --locked --only-group automation nox -s release-tag
uv run --locked --only-group automation nox -s release-check-tag -- <tag>
uv run --locked --only-group automation nox -s release-notes -- <version-or-tag> release-notes.md
uv run --locked --only-group automation nox -s build-python-sdist -- --out-dir dist/sdist
uv run --locked --only-group automation nox -s build-python-wheel -- --out-dir dist/wheels/<case> [--python <version>] [--target <triple>]
uv run --locked --only-group automation nox -s check-python-artifact -- <wheel-or-sdist> --python <version>
uv run --locked --only-group automation nox -s release-bundle -- --sdist-dir dist/sdist --wheels-dir dist/wheels --out-dir release-bundle --expected-case <case>
uv run --locked --only-group automation nox -s publish-python -- --index <pypi|testpypi> release-bundle/python/*  # pass explicit file paths in Windows PowerShell
```

Commitizen uses SemVer 2 source syntax (`1.2.3` or `1.2.3-rc.1`). Python distribution filenames normalize prereleases to PEP 440 (`1.2.3rc1`).

## Repository setup

Complete these steps before pushing the first release tag:

1. Protect `main` and `develop` (require PR/MR review, require CI checks, block force pushes and deletion).
2. Protect `v*` tags against update and deletion.
3. Keep registry credentials out of pull-request and merge-request pipelines.
4. Require a `main` to `develop` backmerge after every release or hotfix before starting the next release.


### GitHub setup

Create a protected `pypi` environment. Configure PyPI to trust `.github/workflows/release-publish.yml` with the matching environment name. The workflow uses GitHub OIDC Trusted Publishing and requires no long-lived registry tokens.

All five runner platforms (`ubuntu-24.04`, `ubuntu-24.04-arm`, `macos-15`, `macos-15-intel`, `windows-2022`) are enabled by default for public repositories. Review private-repository runner billing before making every matrix row mandatory on a private repo.




## Prepare a release or hotfix

For a planned release from `develop` (or a hotfix from `main`):

```console
git switch develop        # or: git switch main
git pull --ff-only
git switch -c release/<version>   # or: hotfix/<version>
uv run --locked --only-group automation nox -s release-prepare -- <major|minor|patch|version>
uv run --locked --only-group automation nox -s release-check
```

`release-prepare` calculates the next version once through `scripts.release_tools prepare` and updates `pyproject.toml`, `uv.lock`, `CHANGELOG.md` in a single pass (`release-prepare-python` remain available individually). It does not commit, tag, or push.

Review the diff, commit the release files, push the branch, and open a PR/MR into `main`. Review CI validates metadata, builds and smoke-tests all active distributions, renders `release-notes.md`, and assembles `release-bundle` without registry credentials. Maintainers can also trigger the same read-only review pipeline manually (`workflow_dispatch` on `Release Check`).

## Tag and publish

After the PR/MR merges into `main` and ordinary checks pass on `main`:

```console
git switch main
git pull --ff-only
uv run --locked --only-group automation nox -s release-tag
uv run --locked --only-group automation nox -s release-check-tag -- v<version>
git push origin v<version>
```

Pushing the annotated tag starts automated publication:

- **Stable (`vX.Y.Z`):** Validates the tag and commit, builds and smoke-tests every active distribution, assembles `release-bundle/python/` and `release-bundle/SHA256SUMS`, publishes to PyPI, and creates the provider Release page.
- **Release candidate (`vX.Y.Z-rc.N`):** Runs the same build, smoke-test, and bundle pipeline, skips PyPI, and creates a GitHub Prerelease with the verified wheels and notes attached.

## Optional TestPyPI rehearsal

TestPyPI is not a mandatory CI gate. To rehearse an upload manually against TestPyPI:

```console
uv run --locked --only-group automation nox -s publish-python -- --index testpypi release-bundle/python/*
```

On Windows PowerShell (which does not expand `*` for native commands), pass explicit artifact paths such as `(Get-ChildItem release-bundle/python/*).FullName`.

## Recover a partial release

Registry versions are immutable. Never rebuild different bytes under an already published version.

- **Failed before upload:** Fix on a branch, merge, and cut a new version if the tag was pushed.
- **Partial PyPI upload:** Download `release-bundle` and compare uploaded filenames and SHA-256 digests against `release-bundle/SHA256SUMS`. Upload only missing files from the identical bundle; stop on any digest mismatch and cut a new version. Never apply unconditional `--skip-existing`.
- **One registry succeeded and another failed:** Keep the tag and complete only the missing publisher (`publish-python` from the retained bundle or `publish-rust` from the tagged commit).
- **Release page failed after publication:** Create the release page manually for the existing tag using `release-notes.md` and `release-bundle/python/*` without republishing.

## Backmerge to `develop`

After every release or hotfix merges into `main`, open a `main` → `develop` pull request or merge request. Do not start the next release until the release tag is reachable from `develop`.
