# Development

Building, running and packing the plugin. [AGENTS.md](../AGENTS.md) is the full rule set the plugin is
written against (lifecycle, async/concurrency, localization, logging, comment style, verification
steps). Read it before making a non-trivial change, human or AI.

## Build and test

Requirements: the .NET SDK 10.0, and a running Macro Deck desktop app only if you want to
[debug interactively](#run-and-debug-against-macro-deck). The plugin builds for Windows (win-x64),
macOS on Apple silicon (osx-arm64) and Linux on x86-64 (linux-x64).

```bash
dotnet build
```

```bash
dotnet test
```

Build and tests need no Macro Deck installation.

The [Makefile](../Makefile) wraps the everyday commands (`make` lists them): `make run` / `make watch`
launch the plugin against the running Macro Deck through `macrodeck-plugin run` (pairing once, the
credential kept in `src/SystemHotkeys/.macrodeck-dev-state/`), `make stub` against a stub host,
`make cli` keeps the CLI at the SDK's version, `make pack` builds and inspects the artifact for this
machine's platform (`win-x64` on Windows, `linux-x64` on Linux, `osx-arm64` on a Mac; the release
workflow builds all three), and
`make release` tests and packs, then tags the version in `manifest.json` and pushes - the tag starts the
release workflow. `make release VERSION=x.y.z` does the same for another version, bumping and committing
`manifest.json` first. Either refuses a version that is not newer than the latest release tag. On
Windows it needs GNU make and Git Bash's `sh` on `PATH`.

## Project layout

```
src/SystemHotkeys/
  Program.cs             the host builder - a few lines and a RunAsync
  manifest.json           identity, icon and the win-x64, osx-arm64 and linux-x64 entrypoints
  macrodeck-build.json    how `macrodeck-plugin build` publishes it
  PluginIntegration.cs    the integration: the hotkey-pressed event, its combo and suppress-toggle
                          parameters, reading them back through IEventPublisher.GetBindings, and the
                          integration issues for a missing OS permission
  Hotkeys/                the keyboard hook itself
    KeyboardHook.cs         the platform-neutral half: detects a completed combo, decides what a
                            suppressed combo swallows, picks the backend for this OS
    Windows/                the WH_KEYBOARD_LL hook and its message loop
    MacOS/                  the Quartz event tap and its run loop
    Linux/                  the evdev keyboards and the poll loop that reads them, and the desktop's
                            global shortcuts portal that swallows a suppressed combo
    HotkeyCombo.cs          held keys into the { modifiers, key } shape the combo editor stores
    BoundHotkeyCombos.cs    turns GetBindings() into the set of combos currently opted into suppression
  Localization/Strings.resx   the default-culture strings, one file per language
  Assets/icon.svg         the icon the manifest declares
  Properties/launchSettings.json   the shared real-host debug profile
tests/SystemHotkeys.Tests/
  PluginIntegrationTests.cs   the event's shape, through the harness
  Hotkeys/                     unit tests for the combo/key-name/binding logic above -
                                the actual OS hook is not something a test harness can drive
```

## Run and debug against Macro Deck

The project contains exactly one interactive launch profile: **Macro Deck - Real Host**. It launches
the plugin project directly, so Rider and Visual Studio attach the debugger to plugin code without a
wrapper or child-process attach. The profile connects in self-registering mode to the installed Macro
Deck desktop app at `http://127.0.0.1:8193`.

For the first run:

1. Start Macro Deck.
2. Open **Developer Tools → Plugin tokens**, create a token and copy it. It is shown only once.
3. Store the token in the source project's **.NET User Secrets** using one of the methods below. The
   project is already initialized; do not run `dotnet user-secrets init`.
4. Select **Macro Deck - Real Host** and start it with **Debug**.
5. Once enrollment succeeds, remove the token from User Secrets.

### Set the token in Rider or Visual Studio

In Rider, right-click `SystemHotkeys` in the Solution Explorer and select
**Tools → .NET User Secrets**. In Visual Studio, right-click the same source project and select
**Manage User Secrets**. Do not select the `.Tests` project.

The IDE opens a `secrets.json` file stored in your user profile, outside this repository. Replace its
contents with:

```json
{
  "MacroDeck:Plugin:EnrollmentToken": "<paste the one-time token here>"
}
```

Save the file, then start **Macro Deck - Real Host**. After enrollment, reopen `secrets.json` and
remove the `MacroDeck:Plugin:EnrollmentToken` entry.

### Set the token from a terminal

From the repository root on macOS or Linux, use the following form. It reads the token without echoing
it and does not put the value in shell history or process arguments:

```bash
project="src/SystemHotkeys/SystemHotkeys.csproj"
printf "Enrollment token: "
read -rs md_enrollment_token
printf '\n'
printf '{"MacroDeck:Plugin:EnrollmentToken":"%s"}\n' "$md_enrollment_token" |
  dotnet user-secrets set --project "$project"
unset md_enrollment_token
```

After the first successful profile launch, remove the one-time token:

```bash
dotnet user-secrets remove "MacroDeck:Plugin:EnrollmentToken" --project "$project"
```

With PowerShell 7, use the equivalent masked-input form:

```powershell
$project = "src/SystemHotkeys/SystemHotkeys.csproj"
$token = Read-Host "Enrollment token" -MaskInput
@{ "MacroDeck:Plugin:EnrollmentToken" = $token } |
  ConvertTo-Json -Compress |
  dotnet user-secrets set --project $project
Remove-Variable token
```

Then remove it after enrollment:

```powershell
dotnet user-secrets remove "MacroDeck:Plugin:EnrollmentToken" --project $project
```

The profile persists the exchanged plugin credential under
`src/SystemHotkeys/.macrodeck-dev-state/`, which is ignored by Git and excluded from the packed
artifact. Later profile launches reuse that credential.

User Secrets are local-only but not encrypted. Never put the enrollment token in `launchSettings.json`,
a shared IDE configuration, a literal command argument or a commit. If you intentionally clear the
local state, create a fresh token and repeat the User Secrets step. Self-registration only works
against a host on the same machine. See the official
[Rider User Secrets guide](https://www.jetbrains.com/help/rider/Manage_NET_user_secrets.html) and
[.NET Secret Manager guide](https://learn.microsoft.com/aspnet/core/security/app-secrets?view=aspnetcore-10.0)
for more background.

## The developer CLI

`macrodeck-plugin` validates, inspects, packs and conformance-tests the plugin. Interactive starts use
the launch profile above.

```bash
dotnet tool install --global MacroDeck.Plugin.Cli --version <SDK version>
```

`make cli` does the same with the version from `Directory.Packages.props`. Never install with
`--prerelease`: it picks the newest preview, which can be far ahead of the SDK this plugin builds against.

The tool needs the **ASP.NET Core shared framework**, not just the .NET runtime - its stub host is a
real Kestrel server.

| Command | What it does |
| --- | --- |
| `build` | Publishes every runtime identifier in `macrodeck-build.json` (win-x64, osx-arm64, linux-x64), or one with `--rid`, then packs the result. |
| `validate` | Checks a manifest, version directory or artifact against the real manifest reader, the JSON Schema, the permission vocabulary and declared file digests. |
| `inspect` | Reports what installing an artifact would find - entrypoints, permissions, dependencies, conflicts, compatibility, signature shape, size. |
| `pack` | Builds a `.macroDeckPlugin` artifact, validating the manifest first and recomputing `files[]` digests. |
| `run` | Launches the plugin against a real host or a disposable stub one, streaming its output. |
| `test` | Runs the conformance suite and writes a text, JSON or Markdown report. |
| `sign`, `verify`, `keygen` | Creator signing for a packed artifact. |

### Running without a host

```bash
macrodeck-plugin run --project src/SystemHotkeys --stub-host
```

`--stub-host` starts a disposable in-process host, so this needs no Macro Deck installation: the plugin
registers, negotiates the protocol and initializes, and its log output is streamed until you interrupt
it. `--artifact <file>` does the same for a packed artifact, which is what proves an entrypoint path in
the manifest matches what `build` actually wrote. Drop `--stub-host` to attach to the running desktop
app instead; for debugging with breakpoints, use the launch profile above rather than this.

### Packing a release

`build` is the whole path: it reads `macrodeck-build.json`, publishes each runtime identifier into its
`runtimes/<rid>/` slot and packs the artifact. All are framework-dependent IL, so any OS builds all of
them.

```bash
macrodeck-plugin build --source src/SystemHotkeys --output ./artifacts
```

```bash
macrodeck-plugin inspect --artifact ./artifacts/<id>-<version>.macroDeckPlugin
```

Packing validates before it writes, so a bad manifest never becomes an artifact. It discards whatever
`files[]` the source manifest declared and recomputes every digest from disk, and fills in `languages`
from `Localization/`. It cannot sign anything: sign *after* packing, against the packed manifest, or the
digest will not match.

A plain `dotnet build -c Release` does not produce a packable layout - the manifest points at
`runtimes/<rid>/`, which only `build` assembles. Use `validate` against a built artifact or a version
directory rather than against `bin/Release/net10.0`.

### Conformance

```bash
macrodeck-plugin test --project src/SystemHotkeys --report markdown --output conformance.md
```

The suite drives a real session against the plugin: capability contracts, invocation and cancellation
semantics, reconnect and resume behaviour, the reserved `/_macrodeck/*` endpoints, and logging limits.
Checks are Required or Recommended, each with a stable id (`MDC0401`, …) you can select with `--check`
or `--category`. A check can report `SKIP` with a reason when the plugin gives it nothing to observe.

Exit codes make it usable as a CI gate - `0` conformant, `1` the plugin is wrong, `2` usage error, `3`
input unreadable, `4` cancelled. `1` and `3` are deliberately distinct: a missing file is an
environment problem, not a verdict about the plugin.

## Testing

The test project references `MacroDeck.Plugin.Testing`, which provides a loopback test host, fakes and
assertions for testing a plugin without a running Macro Deck. `PluginTestHarness.Create` builds the
plugin from the same `Action<PluginHostBuilder>` `Program.cs` uses - no socket, no host, no built
executable:

```csharp
await using var harness = PluginTestHarness.Create(builder => builder.RegisterIntegration<PluginIntegration>());
await harness.InitializeIntegrationsAsync();
```

Drive capabilities through the typed clients it exposes (`harness.Events`, …) rather than calling a
handler directly, so parameter binding is under test too. The `Hotkeys/` unit tests cover the
combo/key-name/binding logic in isolation, since the actual OS hook is not something a test harness can
drive.

The conformance suite above covers the protocol contract; these tests are for the plugin's own
behaviour.

## Building against a local SDK build

The Macro Deck packages are pinned to an exact published version in `Directory.Packages.props`. While a
change to the SDK is still unreleased, pack it from a Macro Deck 3 checkout into this repository's
`local-feed/`:

```bash
dotnet pack MacroDeck.slnx -c Release -p:Version=3.1.1-local.1 -o <path-to-this-repo>/local-feed
```

Then set every `MacroDeck.*` version in `Directory.Packages.props` to that version and build.
`NuGet.config` already lists `local-feed/` as a package source. Never commit the local version or
release against it.

Pick a version that cannot collide with a real release - `<next version>-local.N` rather than reusing a
published one, which would put a hand-built package into the global NuGet cache under the name of a
published one.

## Localization

Every user-facing string is a key in `Localization/Strings.resx`, reached through the generated
`Strings` class - never a literal. Add a `<data>` entry, build, and use the generated `Strings.*`
member; see [AGENTS.md](../AGENTS.md#localization) for the full rules (placeholders, plurals, adding a
language). The [localization guide](https://docs.macro-deck.app/sdk/localization/) is the upstream
reference.

`.resx` was chosen because [JetBrains Rider's Localization
Manager](https://www.jetbrains.com/help/rider/Localizing_Applications.html) reads it - every key as a
row, every culture as a column, missing translations highlighted - but nothing requires Rider; these
are plain `.resx` files, and any translator can work from a CSV export.

## Further reading

- [Plugin development docs](https://github.com/Macro-Deck-App/Macro-Deck-3/tree/main/docs/plugin-development)
- [Sample plugins](https://github.com/Macro-Deck-App/Macro-Deck-Sample-Plugins) - a worked example per capability
- [`plugin-hosting.md`](https://github.com/Macro-Deck-App/Macro-Deck-3/blob/main/docs/plugin-development/plugin-hosting.md) - the builder API, registration modes, the artifact format and every `MACRO_DECK_PLUGIN_*` variable
- [`sdk-reference.md`](https://github.com/Macro-Deck-App/Macro-Deck-3/blob/main/docs/plugin-development/sdk-reference.md) - every interface and record the plugin builds against
- [`cli.md`](https://github.com/Macro-Deck-App/Macro-Deck-3/blob/main/docs/plugin-development/cli.md) - every CLI command and option
- [`testing-plugins.md`](https://github.com/Macro-Deck-App/Macro-Deck-3/blob/main/docs/plugin-development/testing-plugins.md) - the test harness, the fakes and the manual clock
- [`conformance.md`](https://github.com/Macro-Deck-App/Macro-Deck-3/blob/main/docs/plugin-development/conformance.md) - the conformance suite and its check ids
- [`analyzers.md`](https://github.com/Macro-Deck-App/Macro-Deck-3/blob/main/docs/plugin-development/analyzers.md) - the compile-time diagnostics

Macro Deck itself is licensed under Apache 2.0. On Linux the plugin talks to the desktop's portal with
[Tmds.DBus.Protocol](https://github.com/tmds/Tmds.DBus) (MIT).
