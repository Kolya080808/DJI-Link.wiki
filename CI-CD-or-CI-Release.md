The automated build and release pipeline is implemented with GitHub Actions.

## Workflows

| Workflow | Purpose |
| --- | --- |
| `ci.yml` | compile and test supported platforms |
| `lint.yml` | clang-format checks |
| `release.yml` | build, package and publish releases |

The CI matrix intentionally mirrors the release matrix so release platforms are built before a tag is created.

## When CI runs

CI and lint run on pushes/PRs when the relevant C++/CMake files change.

The release workflow is tag-driven.

## Creating a release

A release requires `UPDATE.md`.

The version in the file must match the git tag.

Example:

```bash
git tag v1.2.0
git push origin v1.2.0
```

For a release candidate:

```bash
git tag v1.2.0-rc1
git push origin v1.2.0-rc1
```

The `prerelease` field in `UPDATE.md` controls whether GitHub marks the release as a pre-release.

## Release artifacts

The workflow packages:

- Windows MSI installers and portable ZIPs;
- macOS DMGs and tarballs;
- Linux DEB, RPM and tarball packages;
- the Raspberry Pi bundle and installer;
- SHA-256 checksums.

The packaged desktop application includes the appropriate ffmpeg runtime for live video.

## Version contract

`CMakeLists.txt` accepts:

```text
-DJI_LINK_VERSION=<version>
```

and falls back to:

```text
0.0.0
```

for local configuration.

The application also has a repository identifier used by the updater:

```text
Kolya080808/DJI-Link
```

## More detail

The source-of-truth CI document remains:

```text
docs/CI_CD.md
```

Keep the Wiki page high-level and update the repository document when workflow details change.
