Instructions assume a correctly configured development environment.

# Preparation

1. Determine the new version number (for subsequent steps).
1. Update `CHANGELOG.md` (review the commit history).
1. Push all commits on `main` and check all builds pass.

# Releasing

1. Change to the `src\Draftable.CompareAPI.Client` directory.
1. Compile the project: `dotnet build -c Release -p:Version=X.Y.Z`
1. Build the NuGet package: `dotnet pack -c Release -p:Version=X.Y.Z`
1. Test the package locally: set up a Nuget repository in a local directory: `nuget add C:\newly\built\package.nupkg -Source C:\local-nuget-feed`
1. [Upload the new release](https://www.nuget.org/packages/manage/upload).

Consult the [internal documentation](https://draftable.atlassian.net/wiki/spaces/Products/pages/1068498945/Client+Libraries) (Draftable employees only) for credentials suitable for publishing.

# Post-release

1. Add a new Git tag corresponding to the release.
1. Fast-forward the `stable` branch to match `main`.
1. Update any internal repositories to use the new version.