# Release the VS Code extension

Before you enable GitHub Actions for releases, create the `marketplace` environment. Set `kriptoburak` as its only required reviewer. Turn off the option that lets administrators bypass review. Allow deployments only from tags that match `v*`.

Add `VSCE_PAT` for the Visual Studio Marketplace publisher `xquik` and `OVSX_PAT` for the Open VSX namespace `xquik` as secrets in `marketplace`. The workflow uploads the same VSIX to both registries.

Update the version in `package.json` and `package-lock.json`. Merge the change to `main` and push the matching `vMAJOR.MINOR.PATCH` tag. The tag starts the build. Publishing waits for approval in `marketplace`.

For a manual run, select the version tag in `workflow_dispatch`. Leave `dry_run` on to check the build without publishing. To publish from that tag, clear `dry_run` and approve the deployment.
