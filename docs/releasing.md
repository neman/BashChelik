# Releasing

A version reaches nuget.org from GitHub, through `.github/workflows/publish.yml`. Nobody pushes a package from their own computer, and no NuGet key is kept anywhere: the workflow uses NuGet Trusted Publishing, which trades GitHub's token for a NuGet key that is valid for one hour.

## A new version

1. Set `<Version>` in `src/BashChelik/BashChelik.csproj` and merge that change into `main`.
2. Tag the merge commit `v<version>`, for example `v3.1.0`, and push the tag.
3. The workflow checks that the tag matches the project version, builds, runs the tests, packs and publishes. nuget.org shows the version after its own checks, usually within 15 minutes.

To publish a tag that already exists (a run that failed, or a tag pushed before the workflow existed), go to Actions → Publish to NuGet → Run workflow and enter the tag. A version that is already on nuget.org is skipped.

## One-time setup

- On nuget.org, under the account name → Trusted Publishing, a policy with Repository Owner `neman`, Repository `BashChelik`, Workflow File `publish.yml` and no environment.
- In the repository, Settings → Secrets and variables → Actions, the secret `NUGET_USER`: the nuget.org account name (not the email address).
