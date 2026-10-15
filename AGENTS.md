# Agent guidance

This file must be kept up to date. When a rule here stops matching reality, or a new rule emerges from
work in this repository, update this file as part of that change rather than leaving it to drift.

This folder is **System Hotkeys** (`manifest.json` `name`), a Macro Deck 3 out-of-process plugin
(Windows, macOS and Linux) that installs a global keyboard hook (`WH_KEYBOARD_LL` on Windows, a Quartz
event tap on macOS, evdev on Linux) and publishes a `hotkey-pressed`
event whenever a modifier+key combination is pressed anywhere on the machine, so any Automation or
widget flow can bind to a system-wide hotkey. The hook is passive by default; a trigger can opt in to
also swallowing its combo's trailing key, and can scope itself to one device, profile and/or folder.

[README.md](README.md) is the short page for users (it is also the plugin's Macro Deck Store page, so
keep it short and use absolute GitHub links there), [docs/guide.md](docs/guide.md) the full user guide,
and [docs/development.md](docs/development.md) how to build, run against a real host and pack. This file is the rule set for writing the plugin. Read it before changing code. The template
package itself is covered by
[packaging/README.md](https://github.com/Macro-Deck-App/Macro-Deck-Plugin-Template/blob/main/packaging/README.md).

## Orientation

```
src/SystemHotkeys/
  Program.cs               builder chain - a few lines and a RunAsync
  manifest.json             identity, icon, win-x64, osx-arm64 and linux-x64 entrypoints
  macrodeck-build.json      one publish target per entrypoint (framework-dependent)
  PluginIntegration.cs      IPluginIntegration + IEventProvider + IDynamicEventOptionsProvider +
                             IIntegrationIssueProvider: the hotkey-pressed event, its combo/suppress/scope
                             parameters, reading bound triggers back through IEventPublisher.GetBindings,
                             and an integration issue for each OS permission the hook lacks
  Hotkeys/                  the keyboard hook itself
    KeyboardHook.cs           the platform-neutral half: held keys, combo detection, which key events a
                               suppressed combo swallows, the access level, and the per-OS factory
    Windows/                  WindowsKeyboardHook (WH_KEYBOARD_LL plus its message loop) and its P/Invoke
    MacOS/                    MacKeyboardHook (Quartz event tap on a CFRunLoop thread) and its P/Invoke
    Linux/                    LinuxKeyboardHook (poll loop over evdev keyboards, plus the portal worker),
                               EvdevKeyboard and its libc P/Invoke, GlobalShortcutsPortal (the D-Bus
                               client) and XdgShortcutTrigger (KeyCode to xkbcommon trigger strings)
    HotkeyCombo.cs            held keys into the { modifiers, key } shape the combo editor stores
    BoundHotkeyCombos.cs      turns GetBindings() into the set of combos currently opted into
                               suppression
    HotkeyPressedPayloads.cs  builds the payload(s) a single press publishes
  Localization/Strings.resx  default-culture strings; Strings.<culture>.resx per language
  Assets/icon.svg           the icon the manifest declares
  Properties/launchSettings.json   the single real-host debug profile
tests/SystemHotkeys.Tests/
  PluginIntegrationTests.cs   the event's shape through the harness; LocalizationTests guards the
                               catalog wiring
  Hotkeys/                    unit tests for the combo/key-name/binding logic above - the actual OS
                               hook is not something a test harness can drive
```

Design knowledge that is not obvious from the code alone:

- **The hook only ever observes unless a bound trigger opted into suppression.** `KeyboardHook.OnKeyDown`
  and `OnKeyUp` return `true` only for a key-down/repeat/key-up that matches a combo currently in
  `BoundHotkeyCombos`; every backend passes everything else on untouched. Only the combo's trailing key is swallowed -
  never its modifiers - so a bind that uses a bare Ctrl or Shift never also eats whatever else that
  modifier does elsewhere. `BoundHotkeyCombos.FromBindings` is the single place that decides "currently
  bound and suppressed", rebuilt from scratch on every `Events.BindingsChanged`.
- **`BoundHotkeyCombos` is recomputed on two different signals, not one.** `Events.BindingsChanged`
  covers a trigger's combo or suppress toggle being added, edited or removed. A client's position
  (which folder/profile it currently has open) never raises that event, so `PluginIntegration` also
  watches `Deck.ClientChanged` - otherwise a Device/Profile/Folder-scoped suppression would go stale the
  moment someone changes folder.
- **A press fans out to one occurrence per connected client only when scoping could actually change
  which trigger reacts.** `_anyBindingIsScoped` (from `BoundHotkeyCombos.AnyBindingIsScoped`) gates this:
  with nothing scoped, one publish already reaches every trigger, so fanning out would only fire each of
  them once per client for no reason. With at least one scoped binding, `HotkeyPressedPayloads.ForCombo`
  emits one payload per connected client, carrying that client's own device/profile/folder, so the host's
  trigger matching can tell apart a shared combo bound once per folder.
- **`DevicesOptionsSourceId = "macrodeck.devices"` is host-owned, not part of the public SDK.** It is the
  same id the built-in Client Connected/Disconnected triggers use for their own device picker, backed by
  Macro Deck's device registry - the one place a device has the name its owner actually gave it, rather
  than an id nobody recognises. Undocumented and unverified against a real host from here, so it could
  stop resolving without notice on a future host; check the picker still offers real device names after
  any host update.
- **Key names come from the SDK, never from a table of our own** (the one exception is
  `XdgShortcutTrigger`, below, which speaks the portal's xkbcommon format rather than naming keys). A backend translates its native code with
  `MacroDeck.Sdk.Input.NativeKeys` (`FromWindows(vk, scanCode, isExtended)`, `FromMacOs`, `FromLinux`
  with the evdev code) and hands
  `KeyboardHook` a `KeyCode`; `KeyNames.ToName` and `ToModifierNames` produce exactly what the combo editor
  stores (Macro Deck ADR 0104: letters by layout label, digits and punctuation by position, `Minus`,
  `IntlBackslash`, `NumpadEnter`). A key the SDK returns `KeyCode.None` for is ignored.
- **Right-hand modifiers publish the generic name.** The editor only stores `RightCtrl` and friends for the
  host's own keyboard actions, never for event triggers, so `HotkeyCombo.Create` folds every right-hand
  modifier into `Ctrl`/`Shift`/`Alt`/`Meta` before naming it.
- **Combo matching follows the host's trigger matching.** `BoundHotkeyCombos.NormalizedKey` resolves key and
  modifier names through `KeyNames.TryParse`/`TryParseModifier`, because `GetBindings()` returns whatever
  spelling the editor stored (`-`, `Esc`, `Cmd`, ...). Unknown names compare case-insensitively as text.
- **No config flow.** Every setting lives on the `hotkey-pressed` trigger itself (Device/Profile/Folder
  scope, the suppress toggle), so the integration starts enabled immediately rather than waiting on setup.
- **A new platform is an event source plus an SDK lookup.** A backend file is marked
  `[SupportedOSPlatform]` and only `KeyboardHook.Create` picks one, behind an `OperatingSystem.Is*` guard.
  An OS with no backend gets a hook that only logs a warning; it must never throw, because the
  integration is constructed during `Build()`.
- **A failed hook never takes the plugin down.** The conformance suite runs each declared platform on a CI
  runner with no keyboard access at all (no macOS permission granted), and it still has to pass. A
  backend logs and reports its `KeyboardHookAccess`; it never throws out of `Start`.
- **macOS permissions decide what the tap can do, and can change under a running tap.**
  `MacKeyboardHook` tries an active tap first (needs Accessibility, can swallow), falls back to listen-only
  (needs Input Monitoring, cannot swallow), and with neither reports `Denied` and retries every 5 seconds.
  Every half-second slice it probes whether an active tap can still be created and reinstalls the tap when
  that answer changes: a grant upgrades without a restart, and a revocation must be noticed because an
  active tap whose Accessibility was taken away freezes all keyboard and mouse input. The probe is a
  throwaway active tap listening only to `kCGEventNull`, because `AXIsProcessTrusted` kept reporting
  false in a running process after a grant.
- **TCC attributes macOS permissions to the responsible process.** That is Macro Deck for an installed
  plugin, not the plugin's `dotnet`, but the terminal app (VS Code, Terminal) for one started with
  `make run`/`make watch`, so test a permission change by toggling that app. `PluginIntegration` turns the access level into an
  integration issue: `Denied` always (an Error with a "Check again" action), `ObserveOnly` while some
  binding asks for suppression (a Warning: Accessibility on macOS, `shortcuts-not-taken` with an "Open
  shortcut settings" action on Linux). The host lists issues live and polls them every 15
  seconds, so the plugin never calls `CatalogChanged(CapabilityKinds.Issues)`: a `CatalogChanged` that
  arrives while the host is still registering the plugin can swap in a stale snapshot without its events.
  The host only lets the user resolve an issue the plugin currently reports.
- **macOS modifiers come from the event flags, not from key presses.** Every key event resyncs the held
  modifiers from the device-dependent `CGEventFlags` bits (the only part that tells left from right), so a
  modifier released while the tap was blind (Secure Event Input) cannot stick. A non-repeat key-down of a
  key still marked held clears that stale state first, for the same reason. Command is `Meta`, Option is
  `Alt`.
- **`NativeKeys.FromMacOs` reads the active input source from the event tap thread.** Apple documents the
  Text Input Sources API for the main thread and the SDK only tested it from a thread-pool thread, so check
  letters on a non-US layout (German `Z`/`Y`) after any change to the tap or an SDK update.
- **Linux reads evdev, because Wayland offers no global key observation.** `LinuxKeyboardHook` opens every
  `/dev/input/event*` with a key below `BTN_MISC`, rescans every 2 seconds for hotplug, and polls them on
  one thread. Access is `Denied` with no readable keyboard (user not in `input`), otherwise `Full` once
  the desktop delivers every combo a trigger asks to suppress and `ObserveOnly` until then. Letters are positional: evdev has no layout, and `FromLinux` maps by US position. The
  struct layouts and open flags in `Linux/NativeMethods.cs` are x86-64 values, which is why
  `KeyboardHook.Create` only picks the backend on X64.
- **Linux swallows a key through the desktop's GlobalShortcuts portal, never through evdev.** Evdev
  can only drop a key by grabbing the whole keyboard and re-emitting every other key through uinput,
  which puts the plugin in the path of every keystroke and freezes that keyboard if the process hangs.
  So `LinuxKeyboardHook` hands every combo a trigger asks to suppress to
  `org.freedesktop.portal.GlobalShortcuts` (`GlobalShortcutsPortal`, over Tmds.DBus.Protocol): the
  desktop asks the user once, then swallows the key and reports it as `Activated`, which publishes the
  combo. Evdev skips a combo the desktop delivers (`IsDeliveredElsewhere`), or it would fire twice; a
  combo the desktop declined (empty `trigger_description`) or a desktop without the portal falls back to
  evdev, firing but not swallowing, and the hook reports `ObserveOnly` so the integration raises the
  `shortcuts-not-taken` warning. D-Bus is only touched once some trigger asks for suppression.
- **The portal's rules shape the code.** A session binds only once, so a changed set closes it and
  opens a new one (`BindAsync`), after a one-second delay that folds a burst of binding changes into one
  bind. KDE prompts only for shortcut ids it has not seen and names an unidentified app's shortcuts
  after the session token, so both the ids (`system-hotkeys.` + trigger) and the token are fixed.
  Because rebinding can prompt, the set handed to the portal is `BoundHotkeyCombos.RequestedAnywhere`,
  which ignores Device/Profile/Folder scope: following the open folder would rebind on every folder
  change. Subscribe to a request's `Response` before making the call, or a fast reply is lost. Triggers
  are xkbcommon names from `XdgShortcutTrigger`, the one key table in this plugin, because the SDK has no
  keysym names. A unit test cannot reach a desktop, so after any change to the portal code check the
  dialog, a press, a decline and "Open shortcut settings" by hand on KDE and GNOME.
- **Framework-dependent on every platform.** Each entrypoint names `runtimes/<rid>/SystemHotkeys.dll`
  with `"runtime": { "kind": "FrameworkDependent", "dotnetVersion":
  "10.0" }`, and `macrodeck-build.json` publishes with `--self-contained false -p:UseAppHost=false` to
  match - Macro Deck ships the .NET 10 runtime with the host, so the artifact carries only this plugin's
  own assemblies. The DLL is plain IL, so one machine builds every platform, which is why
  `release.yml` leaves `build-per-platform` off. Keep the manifest and
  `macrodeck-build.json` on the same pairing, with one target per entrypoint; mixing them fails
  validation.

Authoritative upstream documentation, in the
[Macro Deck 3 repository](https://github.com/Macro-Deck-App/Macro-Deck-3/tree/main/docs/plugin-development):
`sdk-reference.md` (every contract type), `plugin-hosting.md` (builder, registration modes, manifest,
artifact, environment variables), `capability-parity.md` (what behaves differently out of process),
`analyzers.md`, `conformance.md`, `testing-plugins.md`, `cli.md`. When a question is about SDK behaviour
rather than this template's own code, look there rather than guessing.

## Store gate

This plugin is published through the Macro Deck Store, and the Creator Portal refuses a build that
breaks its policy. The policy changes over time, so never rely on a copy, on memory or on an earlier
fetch in the same session. **Fetch every document below again before you start a change and again before
you call it done.** If one cannot be fetched, say so and stop rather than assuming it still says what it
said last time.

| What                                                       | Where                                                                         |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Creator Guidelines (Markdown)                              | <https://api.macro-deck.app/api/v1/public/creator-guidelines>                 |
| Blocked packages (JSON)                                    | <https://api.macro-deck.app/api/v1/public/dependency-policy/blocked-packages> |
| Minimum SDK version and allowed Macro Deck packages (JSON) | <https://api.macro-deck.app/api/v1/public/dependency-policy/sdk>              |

A change is not done until all six hold:

1. **The plugin follows the Creator Guidelines.** Read the whole document, not just the part that seems
   relevant, and check the change against every rule in it. Where a rule here and the guidelines
   disagree, the guidelines win. Point out the conflict so this file can be corrected.
2. **No blocked package is used.** Check every entry in `blockedPackages` against the full dependency
   graph (`dotnet list package --include-transitive`), not only the packages referenced directly. An
   entry matches by `packagePattern`. A `versionPattern` of `null` blocks every version. Otherwise only
   the matching versions are blocked. `reason` says why. Replace the package or restructure the code
   that needs it. Never work around a block by vendoring, renaming or loading the package some other
   way.
3. **The Macro Deck SDK is at least `minimumSdkVersion`, and the CLI at least `minimumCliVersion`.** The
   Macro Deck packages use the exact version in `Directory.Packages.props`. Bump all of them together
   by editing that file: `dotnet package update` fails there with NU1109, because transitive pinning
   sees the packages it has not moved yet as a downgrade. Keep `manifest.json` `compatibility.macroDeck`
   and the `cli-version` pin in `.github/workflows/release.yml` in step (never drop that pin, it would
   float to the newest prerelease). Never build a release against an SDK older than the minimum or
   against `local-feed/`.
4. **Only allowed Macro Deck packages are used.** Every package in the graph whose id starts with
   `MacroDeck.` must match an entry in `allowedMacroDeckPackages`. Anything else under that prefix is
   refused on upload, including packages from another Macro Deck repository that were never published
   for plugins.
5. **The manifest names its author, licence and repository.** `publisher.name` in `manifest.json` must
   be the owner the plugin is published under in the Creator Portal: the Organization's name, or for a
   personal Project the creator's username (compared ignoring case). The Store always shows that owner,
   and an upload whose manifest names anyone else is refused. `license` must be set, at most 64
   characters, as an SPDX identifier such as `MIT`; the Store shows it as the plugin's licence.
   `repository` must be the GitHub repository the plugin is built and released from, written
   `https://github.com/<owner>/<name>`; an upload from any other repository is refused. `ai` must be
   present and accurate (guidelines section 9): omitting it shows as "not declared" on the listing, and
   every flag `false` with an empty `services` is what states "uses no AI". The icon must visibly say
   "keyboard / hotkey" at small sizes, and any third-party icon keeps its licence credit in README.md.
6. **The plugin passes the conformance suite on every platform it declares.** The Store refuses a build
   that does not come with a conformance report for each platform in `entrypoints`, or whose report shows
   a failed Required check, never reached the plugin (`MDC0201`, the handshake, did not pass), or is for
   another plugin id or version. The `publish` job in [release.yml](.github/workflows/release.yml) runs
   the suite on a stub host per platform and sends the reports, so never turn that off. Before calling a
   change done, run `macrodeck-plugin test` (see "Verifying a change") and fix every Required failure; a
   failed Recommended check is allowed but worth fixing.

Report the result of this gate with every change: which version of the guidelines was checked (the
`X-Creator-Guidelines-Version` response header), and whether each of the six points holds.

## The rules that make a plugin clean

### Identity

- A plugin's identity is `manifest.json` and nothing else. `IPluginIntegration` carries no `Id`, `Name`,
  `Version` or `IsInitialized`, and it never implements `IIntegrationIconProvider` - both of those are
  the in-process `IIntegration`'s surface. The builder's old `WithId`/`WithName`/`WithVersion`/
  `WithDescription`/`WithIcon` are gone; do not reintroduce them.
- Ids you write in source are **local ids** - `^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$`, max 64 chars, never
  containing `::`. The host derives the qualified `integrationId::localId` form from your authenticated
  registration. Never build or submit a qualified id yourself.
- **Action ids must be unique across the whole plugin**, not just per integration. In process the key is
  (integration id, action id); over the wire the owner is the plugin. A collision fails `Build()`.
- Event definition ids and variable `DefinitionId`s are persisted in user data. Treat them as a public
  API: renaming one breaks every widget already bound to it.

### The builder and the process

- Leave `Program.cs` shaped as it is: `CreatePlugin(args)` → `.UseMacroDeckLogging()` →
  `.UseLocalization(Strings.LocalizationCatalog)` → `.RegisterIntegration<T>()` → `Build()` →
  `RunAsync()`. It is a real `WebApplication` builder, so
  `IHttpClientFactory`, options binding, hosted services and DI are all available and preferred over
  hand-rolled equivalents. Extra registrations go on `builder.Services` before `Build()`.
- `RegisterIntegration<T>()` is the one door: it also registers the capability handler for every SDK
  interface the integration implements, so you never write a handler for a built-in capability kind. A
  genuinely new kind uses `ICapabilityHandler` + `RegisterCapabilityHandler<T>()`.
- `services.AddMacroDeckIntegration<T>()` is internal to the hosting package now and cannot be called
  from a plugin project. Registering the integration with `services.AddSingleton<T>()` is an analyzer
  warning, not a workaround.
- `Build()` constructs every integration and handler as part of validation, so a constructor must be
  side-effect-free and cheap.
- **Never set your own listener URL.** No `UseUrls`, no `Configuration["urls"]`, no `ASPNETCORE_URLS` in
  `launchSettings.json` or `appsettings.json`. The supervisor binds a port and starts probing
  `GET /_macrodeck/health` before your process starts; overriding it makes the health check fail silently
  and permanently, with nothing surfaced to explain why.
- `/_macrodeck/*` is reserved. Mapping a route under it fails `Build()`.
- The only writable location to rely on is `MACRO_DECK_PLUGIN_DATA_DIRECTORY`. Anything written next to
  the executable lives in an immutable version directory and disappears on the next update or rollback.
- `Build()` reports **every** local problem at once in one `PluginConfigurationException`. Read the whole
  message before fixing anything; do not iterate one error per run.

### Lifecycle

`InitializeAsync` does not run at process start. It is gated on the connection being established, and it
runs again after a non-resume reconnect and whenever the host reports a configuration change. Make it
idempotent and safe to run repeatedly against an already-initialized process.

### Actions

- `ActionResult` must be truthful. `Success()` claims the operation completed. Could not reach the
  provider, refused a permission, handed an unusable value → `Failed(code, message)` with the closest
  `ActionErrorCodes` value. A press that did nothing must never report success.
- A legitimate no-op *is* success: an optional parameter left blank, a repeat count of zero, a setting
  already in the requested state.
- `Accepted` is only for work the provider took but cannot confirm. Where the API *can* confirm, poll
  until it does rather than returning `Accepted`.
- Throwing works (the flow engine records a failure) but the caller only ever sees a generic code - an
  exception message is never sent to a client. Prefer an explicit `Failed`.
- A synchronous executor returns the cached `ActionResult.SucceededTask` rather than allocating.
- **Forward `context.CancellationToken`** into everything you await. Dropping it is MDP3001.
- Parameter visibility (`OnlyWhen`) is presentation only. The host still sends hidden parameters, so
  validate the combination in the executor - never infer anything from a field being hidden.

### Async and concurrency

- No `.Result`, `.Wait()`, `.GetAwaiter().GetResult()` or `Thread.Sleep` anywhere in a type implementing
  `ICapabilityHandler`, `IActionExecutor` or `IConfigFlow` - the rule is whole-type, not just the
  interface methods, because the dispatcher has 32 concurrent invocation slots and a block anywhere
  reachable starves the rest (MDP3002).
- No `async void` on an SDK contract type; an exception there kills the process instead of failing one
  call. The `(object? sender, EventArgs e)` handler shape is the one exception (MDP3003).
- Invocations dispatch **concurrently**, each in its own DI scope. Instance state touched from more than
  one invocation needs its own synchronization - the same discipline as any concurrently invoked ASP.NET
  Core endpoint.
- `ICapabilityInvocationContext` only resolves inside an invocation scope. A singleton must not depend on
  it (MDP4001).

### Fire-and-forget contracts

`IEventPublisher.Publish`, `IUserNotifier.Notify`/`Dismiss` and `IPluginCatalogNotifier.CatalogChanged`
never throw and are safe to call with no live session. Mirror that in your own wrappers: they are called
from websocket callbacks and poll loops where a throw would take the integration's own work down.

The round-trip host callbacks - `context.Variables`, `context.Config`, `context.UserVariables`,
`context.Deck`'s mutating members, `context.Scripts.RunAsync`, `context.Widgets.ApplyAsync` - are the
opposite: real network calls that can throw `HostInvocationException` on rate limiting, timeout or no
connection. Handle them like any networked call. `Deck.GetFolders()`, `Scripts.GetScripts()` and
`Widgets.GetWidgets()` read a host-pushed cache instead and return empty in the short window before the
first push.

### Catalogues go stale - say so

Every synchronous catalog-shaped member (`GetInstances`, `EventDefinitions`, `DeclaredVariables`,
`GetProfiles`, …) is served to the host from a cached `describe`, not a live call. When something outside
a host-initiated invocation changes what a later `describe` would answer - a config value
`InitializeAsync` just read, a device that appeared or vanished - inject `IPluginCatalogNotifier` and call
`CatalogChanged(kind, reason)`. Skipping it leaves the UI disagreeing with the plugin until the next
reconnect. The host describes capabilities concurrently with `InitializeAsync`, so a first describe can
capture a default before the config read finishes.

### Configuration and secrets

- A config flow produces the entries; `InitializeAsync` reads them back through
  `IIntegrationContext.Config`. Keep that division - the flow validates and persists, the integration
  consumes.
- Persist credentials as `ConfigFlowValue.Secret` so they land in the host's encrypted secret store.
  Never write a token to a plain string field, a log line, or a file of your own. Rotating credentials go
  back through `SetSecretAsync`.
- Never run your own OAuth redirect server. Return `ConfigFlowResult.External(url, resumeStepId)` and let
  the host own the redirect and the callback correlation.
- An integration that provides a config flow starts **disabled** until the user completes it. Everything
  else starts enabled.

### Localization

- **No user-facing literal.** Every string a user reads is a key in `Localization/Strings.resx`, reached
  through the generated `Strings` class: action names and descriptions, parameter labels, descriptions
  and placeholders, `ActionStateDefinition` labels, config flow step titles and field labels, event and
  variable metadata, issue text, and the message on `ActionResult.Failed`/`Accepted`. A plain `string`
  converts to `LocalizedText` too, so nothing stops you - which is exactly why this is a rule.
- `ConfigFlowResult.Complete(title, …)` is the one deliberate exception: it takes a plain `string`
  because the host stores it as the configured entry's name and the user renames it from there. Write it
  in the default language and leave it.
- Log messages and exception messages are diagnostics, not UI. They stay English literals; never
  localize a log template.
- Check `MacroDeckStrings` before adding a key - `Common.*`, `Validation.*`, `Connection.*`,
  `Settings.*` are already translated everywhere Macro Deck ships. A duplicated `Save` is one more string
  every translator keeps in sync for text the reader already sees. Compose instead:
  `MacroDeckStrings.Validation.Required(Strings.Actions.LogMessage.Message.Label())`.
- **Keys are dotted, not underscored.** A dotted key becomes a nested class, so
  `Actions.LogMessage.Message.Label` is `Strings.Actions.LogMessage.Message.Label()`. Name a key after
  where it is used, not after the English wording. A key that is also a group other keys nest under is
  MDLOC008.
- Placeholders are named (`{host}`) and become method parameters, so a missing one is a compile error.
  Positional `{0}` gives no such safety. A placeholder is a `string` unless a bracketed prefix on the
  entry's `<comment>` narrows it to `int`, `long`, `double` or `bool`.
- A count-dependent sentence is one key: `[plural]` on **every** form, keys suffixed `.One` and `.Other`,
  `Other` required. The rule is `count == 1` for every language and deliberately not CLDR, so phrase
  `Other` to stay grammatical where that rule does not hold.
- A translation is `Localization/Strings.<culture>.resx` with a well-formed BCP-47 name (`de`, `pt-BR`,
  `zh-Hant-TW`, never a truncated `zh`, never an underscore). It needs only the keys it translates; the
  chain falls back requested culture → neutral → catalog default → `en`. Nothing is registered per
  language.
- `Strings.resx` itself is required even for a single-language plugin: it is what every translation is
  checked against and the last resource the chain tries.
- The manifest's `languages` array is derived by `macrodeck-plugin build` and `pack` from this folder.
  Hand-maintaining it is the same mistake as hand-maintaining `files[]`.
- The generator's own diagnostics are MDLOC001-MDLOC008 (key only in a translation, placeholder
  mismatch, duplicate key, bad parameter type, malformed culture suffix, removed `MacroDeckStrings` key,
  broken plural family, key/group collision). Fix them; do not suppress them.
- Dropping `UseLocalization(Strings.LocalizationCatalog)` from `Program.cs` does not fail the build. It
  fails at runtime, quietly, with every label rendering as `[[plugin:<id>:Key]]`.
- The full reference is <https://docs.macro-deck.app/sdk/localization/>.

### Logging

- Log through **Serilog**, not `Microsoft.Extensions.Logging`. Inject Serilog's `ILogger` (and
  `.ForContext<T>()`), or use `IntegrationLog`. `UseMacroDeckLogging()` forwards everything to the host's
  log viewer.
- The host stamps integration identity from the authenticated session - a plugin cannot set its own
  attribution, so do not try.
- Logging is rate-limited and a flood is dropped. For a poll loop that fails repeatedly, use
  `FailureEpisodeTracker` rather than a line per tick or a silent Debug-only degrade.
- Structured properties reach the live viewer but are not persisted to the log file - put anything that
  must survive into the message template.

### Comments and style

- `Directory.Build.props` sets `Nullable`, `ImplicitUsings`, `latest-recommended` analysis,
  `EnforceCodeStyleInBuild` and `CS8602` as an error. Build warning-free; do not relax these to make a
  build pass.
- C# in `src/` is tab-indented. Match the surrounding file rather than reformatting it.
- Suppress a diagnostic with the narrowest scope that fits and **always with a reason** on the
  `#pragma` or the `NoWarn` entry.
- Comments explain non-obvious constraints - a race, a protocol rule, why a shape was chosen - not what
  the code already says.
- Write comments in English, regardless of the language used in chat or commit discussion.
- No decorative comment formatting - no ASCII dividers, banners, box-drawing, or emoji. A comment is a
  plain sentence, not a header.
- Keep comments as short as the constraint allows, and prefer no comment at all. Only write one for
  genuinely non-obvious or complex logic (a race, a workaround, a protocol quirk) - never to restate what
  a well-named method or property already says.
- Method and property names must be self-explanatory. If a name needs a comment to be understood, rename
  it instead of documenting it.
- No em dashes in code, comments, commit messages or documentation - use a period, comma or parenthesis
  instead.

### Code quality

- Follow DRY: extract shared logic instead of duplicating it across actions, providers or config flow
  steps. Do not extract on the first occurrence of similar code; do so once a real duplication pattern
  emerges.
- Keep a clean architecture: respect the separation between the integration, actions, config flow and
  provider-specific code. Don't reach across those boundaries or leak provider-specific types into
  shared SDK-facing surfaces.
- Consider performance: avoid unnecessary allocations, synchronous blocking, or repeated expensive work
  in hot paths (invocation handlers, poll loops).
- Dispose everything that owns unmanaged or long-lived resources (`HttpClient` handlers, subscriptions,
  timers, cancellation token registrations, websocket connections). Prefer `IAsyncDisposable`/`IDisposable`
  and DI-managed lifetimes over manual lifecycle management. Watch for event-handler subscriptions that
  outlive their subscriber - a common source of memory leaks in long-running plugin processes.

## Verifying a change

Run the ones that apply, in this order, before calling a change done:

```bash
dotnet build
```

```bash
dotnet test
```

For an interactive verification, start the installed Macro Deck desktop app and debug the plugin with
the **Macro Deck - Real Host** `.NET` launch profile. Keep the profile secret-free; supply a first-run
enrollment token only through the project's local .NET User Secrets and remove it after registration.
Do not add a second run configuration or a CLI/executable startup path.

```bash
macrodeck-plugin test --project src/SystemHotkeys --report markdown --output conformance.md
```

The conformance suite drives a real session: capability contracts, invocation and cancellation semantics,
reconnect and resume, the reserved endpoints, logging limits. Exit `0` conformant, `1` the plugin is
wrong, `2` usage error, `3` input unreadable, `4` cancelled - `1` and `3` are deliberately distinct. Run
it after any change to capability shape, cancellation handling or the manifest, and treat a Required
check going from pass to fail as a blocking regression. Most checks `SKIP` until the plugin declares
capabilities.

The Macro Deck packages are pinned to an exact version in `Directory.Packages.props` rather than
floated, so the commands above need no version argument. Only to test against SDK surface that is not
published yet, pack it into `local-feed/` - see "Building against a local SDK build" in
[docs/development.md](docs/development.md).

## Packing a plugin release

```bash
macrodeck-plugin build --source src/SystemHotkeys --output ./artifacts
macrodeck-plugin inspect --artifact ./artifacts/<id>-<version>.macroDeckPlugin
```

`build` reads `macrodeck-build.json`, publishes each runtime identifier (win-x64, osx-arm64, linux-x64) into its
`runtimes/<rid>/` slot and packs the result.

A `dotnet build -c Release` output is *not* packable: the manifest points at `runtimes/<rid>/`, which
only `build` assembles, so `validate`/`pack` against `bin/Release/net10.0` fails on a missing entrypoint.

This plugin is **framework-dependent**: each entrypoint names `runtimes/<rid>/SystemHotkeys.dll` with
`"runtime": { "kind": "FrameworkDependent", "dotnetVersion": "10.0" }`, and `macrodeck-build.json`
publishes with `--self-contained false -p:UseAppHost=false`. Macro Deck ships a .NET 10 runtime (ASP.NET
Core included) with the host and runs the plugin on it, which is also why it appears as `dotnet` in
process lists. Going self-contained would mean removing the `runtime` block, pointing `executable` at
the apphost (`SystemHotkeys.exe` on Windows, `SystemHotkeys` on macOS) and publishing with `--self-contained true` - keep the
manifest and `macrodeck-build.json` on the same pairing, since mixing them fails validation.

Packing validates first, recomputes every `files[]` digest from disk and fills in `languages` from
`Localization/`, discarding whatever the source manifest declared - so never hand-maintain either.
Signing happens *after* packing, against the packed manifest; sign earlier and the digest will not
match.

## Workflow

- Work on a branch, not directly on `main`. Use `feature/`, `fix/`, `refactor/`, `chore/`, `docs/` or
  `ci/` with a short kebab-case description, and an issue number where one exists.
- Keep changes focused; no unrelated reformatting.
- Do not push or open a pull request unless asked.
- Do not add AI attribution or co-author trailers.
- Update `README.md`, `docs/guide.md` or `docs/development.md` when the capability, build, run or
  packaging story changes. Update this file when a
  rule here stops being true.
