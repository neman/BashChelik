# Releasing

A version reaches nuget.org from GitHub, through `.github/workflows/publish.yml`. Nobody pushes a package from their own computer, and no NuGet key is kept anywhere: the workflow uses NuGet Trusted Publishing, which trades GitHub's token for a NuGet key that is valid for one hour.

## A new version

Raise `<Version>` in `src/BashChelik/BashChelik.csproj`, for example to `3.1.0`, in a pull request, and merge it into `main`. That is the whole release. The workflow runs on every push to `main`:

- when the tag `v<Version>` already exists, the version is out and nothing is published;
- when it does not, the workflow builds, runs the tests, packs, publishes to nuget.org and then creates the tag `v<Version>` on that commit.

nuget.org shows the version after its own checks, usually within 15 minutes. Do not create the tag by hand: an existing tag tells the workflow the version is already out.

To publish a tag that already exists (one created by hand, as `v3.0.0` was), go to Actions → Publish to NuGet → Run workflow and enter the tag. The tag must match the project's version at that commit, and a version that is already on nuget.org is skipped.

## One-time setup

- On nuget.org, under the account name → Trusted Publishing, a policy with Repository Owner `neman`, Repository `BashChelik`, Workflow File `publish.yml` and no environment.
- In the repository, Settings → Secrets and variables → Actions, the secret `NUGET_USER`: the nuget.org account name (not the email address).
