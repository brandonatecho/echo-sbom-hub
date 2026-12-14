# Command line and CI

## The commands

Flags may come before or after the path.

```sh
echo-sbom-hub generate ./my-java-app -o bom.json            # SBOM for a source tree (type auto-detected)
echo-sbom-hub generate --type dotnet ./MyApp -o bom.json    # force a generator: maven, dotnet or syft
echo-sbom-hub generate --type syft 'C:\inetpub\mysite' -o bom.json   # a deployed folder (or a .war/.jar/.zip file)
echo-sbom-hub generate --image ghcr.io/org/app:1.2 -o bom.json       # a container image from a registry
echo-sbom-hub convert github-export.spdx.json -o bom.json   # GitHub's SPDX export -> CycloneDX

echo-sbom-hub upload --name payments-web --version 1.4 --parent "Retail" \
  --tag team:payments --tag appid:APP-1042 --tag risk:high bom.json

echo-sbom-hub docs                 # list the built-in guides; `echo-sbom-hub docs install` prints one
```

`generate` and `convert` need no Dependency-Track. `upload` needs the two `SBOMHUB_DTRACK_*` variables
(see [Configuration](07-configuration.md)). `echo-sbom-hub help` lists everything.

## In CI

The usual pattern is one pipeline step per repository that generates the SBOM where the code is built and uploads it.
A GitHub Actions sketch for a .NET repo (adapt the names):

```yaml
jobs:
  sbom:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v5
      - run: dotnet tool install --global CycloneDX
      - name: Get SBOM Hub
        run: gh release download v0.7.0 --repo brandonatecho/echo-sbom-hub --pattern '*windows_amd64.zip' && 7z x echo-sbom-hub_*_windows_amd64.zip
        env: { GH_TOKEN: "${{ secrets.GITHUB_TOKEN }}" }
      - run: ./echo-sbom-hub.exe generate --type dotnet . -o bom.json
      - run: >
          ./echo-sbom-hub.exe upload --name ${{ github.event.repository.name }} --version ${{ github.ref_name }}
          --parent "Retail" --tag team:payments --tag appid:APP-1042 bom.json
        env:
          SBOMHUB_DTRACK_URL: ${{ secrets.DTRACK_URL }}
          SBOMHUB_DTRACK_API_KEY: ${{ secrets.DTRACK_API_KEY }}
```

The same two commands work in any CI system: generate, then upload. Do not name a CI variable `VERSION`: MSBuild turns
environment variables into build properties and a `VERSION` variable breaks .NET restores
(see [Troubleshooting](08-troubleshooting.md)).

For many repositories without touching their pipelines, use the `github` source type, which reads GitHub's own
dependency-graph export for each repo ([Source types](04-sources.md)).
