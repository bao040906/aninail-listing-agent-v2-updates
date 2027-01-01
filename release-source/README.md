# AniNail Listing Agent 2.1.0 source

The reviewed application source is stored in `aninail-2.1.0.zip.b64`. The 2.1.0 release also includes a normal ZIP download. Dependencies and private connection credentials are excluded from this source archive.

Decode with PowerShell:

```powershell
[IO.File]::WriteAllBytes('AniNail-2.1.0-source.zip', [Convert]::FromBase64String((Get-Content 'aninail-2.1.0.zip.b64' -Raw)))
Expand-Archive 'AniNail-2.1.0-source.zip' -DestinationPath './app-source'
```

Source ZIP SHA-256: `1178C931EA9BFD10BF0598AC5BA3976E81DC40D729E71F75356609C66E4A6988`.

The build workflow restores the existing 2.0.2 Electron runtime and production dependencies, overlays this source, and builds an NSIS installer. Publication is restricted to the reviewed build; installer metadata and SHA-512 are checked before publication. Published assets must not be replaced; future changes need a new version.

2.1.0 adds source links beyond Etsy, selection of a Google Sheets tab and individual rows, reversible removal of failed agent entries, and content editing in the app. Unsupported source websites require manual product details.

## 2.1.1 packaging patch

`aninail-2.1.1.zip.b64` contains the same 43 application files as 2.1.0. Only `package.json` version and build output directory change to 2.1.1. Source ZIP SHA-256: `F7ED8459AE03B97BD4F98DB31E0FFD8DF18769EE45E02E1E5201B6053329FB87`.

The 2.1.1 workflow extracts the outer NSIS archive separately from the Electron runtime, rejects installers larger than 150 MB, and checks that the nested `app-64.7z` payload is absent from the packaged application. Remote installer SHA-512 is verified against `latest.yml` before publication.
