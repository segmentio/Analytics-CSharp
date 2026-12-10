# Analytics-CSharp

C# client library for Segment (`Segment.Analytics.CSharp` on NuGet). The library lives in
`Analytics-CSharp/` and its tests in `Tests/`.

## Commands

Run from the repo root with the .NET SDK (6.0.x and 10.0.x; see `.github/workflows/ci.yml`).
Use the solution filter, since the full `.sln` includes legacy Xamarin and Unity samples that
do not build on Linux:

- Restore: `dotnet restore Analytics-CSharp.slnf --locked-mode`
- Build: `dotnet build Analytics-CSharp.slnf --no-restore`
- Test: `dotnet test Analytics-CSharp.slnf --no-build`

No lint command is configured; style rules are in `.editorconfig`.

## Releasing

See `RELEASING.md`. The version must be updated in both the csproj and `Version.cs`.
