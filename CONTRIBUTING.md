# Contribute and release

## Local verification

Run all checks from the repository root before you open a pull request.

```sh
bin/check-local
```

`bin/check-local` checks license metadata, escape hatches, types at 100% coverage, lint, formatting, tests, dependency audit, registry signatures, VSIX packaging, and reproducibility.

## Release with GitHub Actions

Before you enable GitHub Actions for releases, create the `marketplace` environment. Set `kriptoburak` as its only required reviewer. Turn off the option that lets administrators bypass review. Allow deployments only from tags that match `v*`.

Add `VSCE_PAT` for the Visual Studio Marketplace publisher `xquik` and `OVSX_PAT` for the Open VSX namespace `xquik` as secrets in `marketplace`. The workflow uploads the same VSIX to both registries.

Update the version in `package.json` and `package-lock.json`. Merge the change to `main` and push the matching `vMAJOR.MINOR.PATCH` tag. The tag starts the build. Publishing waits for approval in `marketplace`.

For a manual run, select the version tag in `workflow_dispatch`. Leave `dry_run` on to check the build without publishing. To publish from that tag, clear `dry_run` and approve the deployment.

## Release locally

Run a dry run before publishing locally to Open VSX:

```sh
XQUIK_EDITOR_KEYCHAIN_SERVICE=<service> bin/release-local --dry-run
```

Run `bin/release-local` on a clean `main` commit that passed `bin/check-local` to package, verify in the editor, publish to Open VSX, push the annotated tag, and create the GitHub release.
