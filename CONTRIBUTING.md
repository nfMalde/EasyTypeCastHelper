# Contributing

## Build and test

```bash
dotnet build EasyTypeCastHelper.slnx -c Release
dotnet test EasyTypeCastHelper.slnx -c Release
```

Requires the .NET 11 SDK. The library targets `net8.0`, `net10.0` and `net11.0` and the tests run on each of
them, so the .NET 8 and .NET 10 runtimes are needed too to run the whole suite. Pushes to `main` and pull
requests run build + test automatically (`.github/workflows/pr.yml`).

Shared build settings and package metadata live in `Directory.Build.props`; the project files carry no
version.

## Changelog

Every change that matters to users gets an entry under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md)
([Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format).

## Releasing (maintainers)

Releasing is a **deliberate maintainer action** — merging a PR never publishes anything. Only someone with
write access can run the release workflow, and the NuGet push waits on an approval gate.

1. Roll the `## [Unreleased]` entries in `CHANGELOG.md` into `## [X.Y.Z] - <date>` and merge that to `main`.
   A release without a matching changelog section is blocked.
2. **Actions** tab → **Release Package** → **Run workflow**:
   - **bump** — `patch` (default) | `minor` | `major`. The workflow reads the latest `vX.Y.Z` tag and computes
     the next version.
   - **version** *(optional)* — an explicit SemVer that overrides `bump`.
   - **prerelease** *(optional)* — publishes `‹version›-preview.‹run›` and marks the GitHub Release as a
     prerelease.
3. The **prepare** job builds, tests and shows the version and release notes in its summary. Check them,
   then approve the `release` environment to publish.
4. The **publish** job packs with that version, pushes to nuget.org and creates the tag `vX.Y.Z` with a
   GitHub Release whose body is the changelog section.

### One-time setup

- **Environment:** Settings → Environments → create `release` and add required reviewers.
- **Trusted publishing:** nuget.org → Account → Trusted Publishing → add a policy for repository
  `nfMalde/EasyTypeCastHelper`, workflow file `release.yml`, environment `release`.
- **Repository variable:** Settings → Secrets and variables → Actions → Variables → `NUGET_USER` = your
  nuget.org user name.

If trusted publishing is ever unavailable, `release.yml` contains a commented fallback that pushes with the
`NUGET_KEY` secret.
