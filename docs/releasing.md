# Releasing

This project uses Commitizen as the version and changelog authority. Nox exposes the same validation, build, and publication commands to local developers and CI providers. An annotated `v*` tag at a merged `main` commit is the only production release trigger.

The release process does not try to make Git, PyPI, and the repository provider atomic. If one publication succeeds and a later operation fails, recover from the same immutable tag.

## Local interfaces

Use these commands on every repository provider:

```console
uv run --locked nox -s prepare-release -- <major|minor|patch|version>
uv run --locked nox -s validate-release
uv run --locked nox -s build-release -- --kind <wheel|sdist|all> [--target <supported-target>]
uv run --locked nox -s smoke-test-release -- <wheel>
uv run --locked nox -s validate-release-sdist -- <sdist>
uv run --locked nox -s release-notes -- <version-or-tag> <output-file>
uv run --locked nox -s validate-release-tag -- <tag>
```

Commitizen uses SemVer 2 source syntax. Stable versions have the familiar `1.2.3` form. Prereleases use forms such as `1.2.3-rc.1`. Python build metadata normalizes that value to its PEP 440 form when required.

## Repository setup

Complete the applicable setup before the first release.

1. Protect `main` and `develop`.
   - Require a pull request or merge request.
   - Require the release validation checks.
2. Protect `v*` tags against update and deletion.
3. Require the native runners needed for the complete wheel matrix.
4. Keep registry credentials out of pull-request and merge-request pipelines.
5. Require the `main` to `develop` backmerge before the next release starts.


### GitHub setup

Create protected `pypi` environments. Configure PyPI to trust the tag publication jobs in `finalize-release.yml`. The jobs use GitHub OpenID Connect tokens and do not need long-lived registry tokens.

The native matrix uses GitHub-hosted Linux, macOS, and Windows runners. Confirm runner availability and private-repository billing before you make every matrix cell a required check.


## Prepare the release

Start from an up-to-date `develop` branch:

```console
git switch develop
git pull --ff-only
git switch -c release/<version>
uv run --locked nox -s prepare-release -- <major|minor|patch|version>
uv run --locked nox -s validate-release
```

`prepare-release` asks Commitizen to update the version and `CHANGELOG.md`. It refreshes the applicable lockfiles. It does not create a branch, commit, tag, or remote state.

Build release artifacts into an empty output directory. `build-release` stops when that directory already contains a wheel or source distribution, so files from another version cannot enter the release bundle.

Review the generated version and changelog. Commit the release-owned files, push the branch, and open a pull request or merge request into `main`.

Commitizen-generated changelog text is authoritative. Do not manually change a generated release section unless the Commitizen configuration can reproduce that change. The native repository Release uses freshly generated Commitizen output.

## Validate the release request

The release request runs the same Nox interfaces that developers can run locally. It validates version consistency, lockfiles, Python artifacts, Cargo packaging, and the configured Rust API compatibility check. It builds and smoke-tests every available native wheel and validates the sdist as a consumer input.

The request pipeline has read-only repository access. It does not receive registry credentials and cannot publish or create tags.

GitLab and Bitbucket must not treat a Linux-only native build as a complete publication rehearsal. Configure the missing runners or keep publication disabled.

## Create the release tag

After the release request merges, update the local `main` branch and create an annotated tag:

```console
git switch main
git pull --ff-only
git tag -a v<version> -m "Release v<version>"
uv run --locked nox -s validate-release-tag -- v<version>
git push origin v<version>
```

`validate-release-tag` requires an annotated tag and requires its version to match `cz version --project`. Do not move or replace a published release tag. Correct a tag before you push it. Use a new version after publication starts.

The validation also requires the tagged commit to be contained in `origin/main`. Fetch `main` and its history before using this command in a shallow or single-branch clone.

## Publish the release


The tag starts the GitHub release workflow. It validates the tag, builds the complete artifact matrix, smoke-tests the artifacts, publishes the configured Rust crate, publishes the Python artifacts, and creates the GitHub Release from Commitizen output. The GitHub Release is created last.


With `abi3`, each platform produces one wheel by using Python's limited API. With `cpython`, each platform produces one wheel for every configured Python version. Smoke-test each native wheel on a compatible runner.

Linux release wheels use Maturin's locked Zig integration and the `manylinux2014` policy. This gives the wheels a glibc 2.17 compatibility floor and keeps the same build command available on every CI provider and developer workstation. The Zig tool package is large, so cache it where possible. Maturin's audit remains enabled and stops the release if a future native dependency is incompatible with that policy. The template does not build `musllinux` wheels.

Maturin wheel builds require an explicit supported target. This prevents an unqualified local build from producing a host-specific Linux wheel and prevents a musl or Android target from receiving an invalid manylinux label.

## Optional TestPyPI rehearsal

TestPyPI is not a release gate. Use it only when you need to inspect index behavior before a production release. Prefer a real prerelease on PyPI when you must test the production resolver, metadata, or installation path.

TestPyPI has a separate package namespace and immutable filenames. A rehearsal can consume a version that you cannot reuse on TestPyPI.

## Recover a partial release

Registry publication is permanent for a version. Do not rebuild a different artifact under an existing version.

- If validation or a build fails before publication, correct the release branch and prepare a new tag after merge.
- If the tag pipeline fails before a registry accepts a file, correct the environment or runner and rerun the tag pipeline.
- If one registry succeeds and another fails, keep the tag and complete the missing publication from the same commit.
- If an existing registry version conflicts with the intended artifact, stop and release a new version.
- If native artifacts are incomplete, do not publish only the available platforms.
- If native Release creation fails, create it after every configured registry publication succeeds.

The simplified process does not automatically inspect registries or reconcile partial uploads. A maintainer must confirm external state before recovery.

## Backmerge the release

After publication, open a pull request or merge request from `main` into `develop`. Resolve conflicts in that request. Do not force-push or replace existing branch work.

The next release must not start until `develop` contains the release commit and tag in its ancestry. Commitizen uses the latest release tag as the baseline for the next version and changelog.
