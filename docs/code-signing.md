# Code signing of the players' binaries

The shim (`bin\wsock32.dll`), the mods (`mods\<name>\mod.dll`) and `SAdK-ServerConfig.exe` are unsigned. Windows
Defender removes some of them on players' machines as `Trojan:Win32/Ravartar!rfn`: on the maintainer's game PC the
installed `mods\gamebridge\mod.dll` and `mods\billboards\mod.dll` (2026-11-25), and the ModLoader ZIPs of 2026-11-09
and 2026-11-22 when they were read (2026-12-06). The builds of 2026-12-06 scan clean with the same definitions
(1.463.631.0; `MpCmdRun -Scan -ScanType 3 -File … -DisableRemediation` on each binary), so the verdict sticks to
particular files, not to the code. Signed binaries carry a publisher and build up reputation across versions.

The route is the **SignPath Foundation**: free code signing for open-source projects
(<https://signpath.org/terms>). Its certificate is issued to "SignPath Foundation", which then appears as the
publisher; no personal name goes into the binaries.

## What SignPath requires, and where the project meets it

| Requirement (signpath.org/terms) | Where |
|---|---|
| OSI license for every component, no proprietary code | MIT; MinHook (BSD 2-clause), miniz (MIT) |
| Already released in the form to be signed; functionality described on the download page | ModDB downloads (ModLoader, mods) |
| Built from source in a verifiable way, on GitHub-hosted runners | `.github/workflows/build.yml` in sadkmod and sadklobby (below) |
| Product name = the project's name, product version the same in every file of a build | version resources: `SADK_PRODUCT` / `SADK_VERSION` (sadkmod `README.md`, "Version resource") |
| A "Code signing policy" on the home page and the download pages: the SignPath sentence, roles, privacy | the READMEs of sadkmod and sadklobby; the ModDB pages still need it |
| Uninstall instructions next to install instructions | sadklobby `setup/README.md`, the release's `mods/INSTALL.txt`, the ModLoader README |
| No undisclosed system changes, no hacking tools | the tool writes only into the game folder, after asking for administrator rights; nothing circumvents the game's protection (the shim stays inactive on any other `SADK.exe` than the DRM-free build) |
| Every team member uses MFA on GitHub and SignPath; every signing request approved by hand | the maintainer's settings; the S2-modders organisation does not require 2FA yet |

A SignPath project names one repository URL, so there are two projects: `sadkmod` and `sadklobby`.

## The pipelines

| Repository | Artifacts (workflow `build`) | Signing requests (manual run or tag `v*`) |
|---|---|---|
| S2-modders/sadkmod | `mod-loader`: `bin/wsock32.dll`, licenses | project `sadkmod`, policy `release-signing`, configuration `mod-loader` → `mod-loader-signed` |
| S2-modders/sadklobby | `release-unsigned` (the release folder), `dlls` (`bin/wsock32.dll`, `mods/*/mod.dll`), `setup`, `release` | project `sadklobby`, policy `release-signing`: first `dlls` → `dlls-signed`; then `SAdK-ServerConfig.exe` built around those (`make -C setup SIGNED=…`) → `setup` → `setup-signed`; `release` is the release folder with the signed binaries |

Builds run on `ubuntu-24.04` in a `debian:trixie` container: the mingw-w64 GCC 14 the project is developed with. The
signing jobs run only when the repository (or organisation) variable `SIGNPATH_ORGANIZATION_ID` and the secret
`SIGNPATH_API_TOKEN` are set; each waits up to an hour for the approval.

SAdK-ServerConfig embeds the shim and the three mods and installs them from there, so the lobby's pipeline signs
twice: what the tool installs must be signed too, and a signature cannot be added to a file inside an executable's
resources.

### Artifact configurations (to enter in SignPath)

`sadkmod` / `mod-loader`:

```xml
<artifact-configuration xmlns="http://signpath.io/artifact-configuration/v1">
  <zip-file>
    <pe-file path="bin/wsock32.dll" product-name="sadkmod">
      <authenticode-sign/>
    </pe-file>
  </zip-file>
</artifact-configuration>
```

`sadklobby` / `dlls`:

```xml
<artifact-configuration xmlns="http://signpath.io/artifact-configuration/v1">
  <zip-file>
    <pe-file path="bin/wsock32.dll" product-name="sadklobby">
      <authenticode-sign/>
    </pe-file>
    <pe-file path="mods/*/mod.dll" max-matches="unbounded" product-name="sadklobby">
      <authenticode-sign/>
    </pe-file>
  </zip-file>
</artifact-configuration>
```

`sadklobby` / `setup`:

```xml
<artifact-configuration xmlns="http://signpath.io/artifact-configuration/v1">
  <zip-file>
    <pe-file path="SAdK-ServerConfig.exe" product-name="sadklobby">
      <authenticode-sign/>
    </pe-file>
  </zip-file>
</artifact-configuration>
```

Built from the documented forms (docs.signpath.io, "Artifact configuration": the namespace, `zip-file`, `pe-file`,
`authenticode-sign`, `*` within one path segment, `max-matches`, the `product-name` restriction); SignPath's editor
validates them on entry.

## After the application is granted

1. SignPath: the organisation SignPath sets up; the projects `sadkmod` (repository URL
   `https://github.com/S2-modders/sadkmod`) and `sadklobby` (`https://github.com/S2-modders/sadklobby`), each linked
   to the trusted build system GitHub.com, with the signing policy `release-signing` (the Foundation's certificate,
   approver J4n1X) and the artifact configurations above.
2. GitHub, organisation S2-modders: the variable `SIGNPATH_ORGANIZATION_ID` and the secret `SIGNPATH_API_TOKEN` (a
   SignPath API token with submitter rights in both projects); "Require two-factor authentication" switched on.
3. The READMEs' "Status: applied for" line removed; the ModDB pages link the code signing policy.
4. A release: Actions > build > Run workflow, approve the request(s) in SignPath, download the artifact
   (`mod-loader-signed`, `release`). The ModDB ModLoader download is `release`'s `SAdK-ServerConfig.exe` and
   `bin/wsock32.dll` with its README and licenses.

[TODO] This repository's own mods (borderless, oscursor, nopreview, foresterfix, navalcombatfix, mpsave,
nilfloodfix, distantlands, debugwindow) are on ModDB too and are built here, not in an S2-modders repository: a third
SignPath project with its own workflow, or the mods moved into an S2-modders repository. Not decided.

## The application (signpath.org/apply)

The form's fields are not visible without a browser; these answers cover what the terms ask for.

- **Projects:** sadkmod (<https://github.com/S2-modders/sadkmod>) and sadklobby
  (<https://github.com/S2-modders/sadklobby>), both of the GitHub organisation S2-modders, MIT-licensed.
- **What they are:** a revival of the online play of "Die Siedler - Aufbruch der Kulturen" (The Settlers: Rise of
  Cultures, Ubisoft/Funatics 2008), whose official servers were shut down. sadklobby is the replacement lobby server
  (Python) and the players' setup tool SAdK-ServerConfig.exe, which points an installed game at a lobby server and
  installs the mod loader and three mods every player needs (hosting through the server, sharing maps between the
  players of a match, plain pictures on the lobby's dead advertising screens). sadkmod is the mod loader: a proxy
  `wsock32.dll` in the game's folder that loads mods (DLLs and data files) from the game's `mods` folder, and a crash
  report that names the mod that caused a crash. The mods hook and patch the game's own code in memory, which is
  what a mod loader does; they act only inside the game's own process.
- **What they do not do:** they do not circumvent copy protection (the loader only runs on the publisher's DRM-free
  build and stays a pass-through on any other), the game has no anti-cheat system that they could evade, and nothing is
  sent anywhere except to the lobby server the user enters and to the other players of a match the user joins.
- **Why signing:** Windows Defender's heuristics remove the unsigned loader and mods from players' installs as
  `Trojan:Win32/Ravartar!rfn`; rebuilt from the same source they scan clean, so the players are hit at random.
- **Releases:** ModDB (<https://www.moddb.com/games/the-settlers-rise-of-cultures>, downloads "SAdK Mod Loader" and
  the mods) and the source repositories.
- **Build:** GitHub Actions on GitHub-hosted runners (`.github/workflows/build.yml` in each repository), mingw-w64
  cross-compilation from source; the binaries to sign are the workflow artifacts listed above.
- **Team:** J4n1X (development, approver), zocker-160 (organisation owner, committer); both with MFA on GitHub
  and SignPath, as the terms require (to be confirmed by each before submitting).
- **Code signing policy:** the "Code signing policy" section of each README.
