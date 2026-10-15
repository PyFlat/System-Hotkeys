# User guide

Everything System Hotkeys can do, in detail. For a quick start, see the [README](../README.md).

- [Setting up a hotkey](#setting-up-a-hotkey)
- [Keeping a hotkey from reaching other apps](#keeping-a-hotkey-from-reaching-other-apps)
- [Scoping a hotkey to a device, profile or folder](#scoping-a-hotkey-to-a-device-profile-or-folder)
- [macOS](#macos)
- [Linux](#linux)
- [Privacy](#privacy)

The plugin installs a global keyboard hook and publishes a **Hotkey pressed** event whenever a
modifier+key combination is pressed anywhere on the machine. This is what Macro Deck 2's per-button
hotkey assignment turns into in Macro Deck 3: bind any Automation or widget flow to **Hotkey pressed** as
an event trigger, and it runs whenever the combo you picked fires.

## Setting up a hotkey

1. Install the plugin. It has no configuration of its own; every setting lives on the trigger itself.
2. In Macro Deck, open the **Automations** page (or a widget's own flow editor) and add a trigger of type
   **Event**, bound to the plugin's **Hotkey pressed** event.
3. Set the trigger's **Hotkey** field. It is Macro Deck's keyboard-combo editor: click **Record** and
   press the combo. That works for letters, digits, `F1`-`F24`, the navigation and editing block, the
   punctuation keys, every numpad key (digits, `+`, `-`, `*`, `/` and `.`, which Macro Deck records as
   distinct from the main-row keys) and the media keys. Picking a key from the list in **Select** mode
   stores the same values.
4. Build whatever the Automation or flow should do when that hotkey fires.

A key with no modifier is allowed. A bare non-typing key (a function or media key) is a fine global
hotkey; a bare letter or digit fires the trigger on **every** press of it anywhere on the machine, so
reach for one only when that is what you want.

A key your keyboard's own software rewrites (an `Fn` layer that turns `Fn+F4` into numpad `+`, for
instance) reaches the plugin only as whatever it was rewritten to. `Fn` itself is never visible to the
operating system.

Right-hand modifiers count as the normal ones: Right Ctrl fires a combo recorded with Ctrl.

## Keeping a hotkey from reaching other apps

The hook is passive by default: every key you press still reaches whatever application is focused,
exactly as if the plugin were not running. That is a problem for a combo whose trailing key also means
something to that application, such as `Ctrl+Shift+F3` toggling a game's debug overlay every time it is
used to mute.

1. On the same **Event** trigger you set the **Hotkey** field on, enable **Also stop this key from
   reaching other apps**.
2. Save the Automation or flow. There is no separate settings screen. The plugin reads which triggers
   are bound to **Hotkey pressed** (and which of them opted in) from Macro Deck itself, and stays current
   whenever a trigger's combo or this toggle is edited, added or removed.

A suppressed combo still fires the trigger as usual; the toggle only decides what the rest of the
system sees. Only the trailing key is intercepted (its key-down, the operating system's repeats of it
while held, and its key-up). A modifier held as part of the combo, such as Ctrl or Shift, is never
touched and keeps doing whatever it normally does elsewhere, which is why `Ctrl+Shift+F3` above only
needs `F3` swallowed to stop leaking into the game. A bind that uses a bare Ctrl or Shift therefore still
triggers a game's crouch or sprint.

Every time the bound triggers change, the plugin logs `Suppressing N bound hotkey combo(s).` at
Information level. Check the log viewer first if suppression seems to have no effect: it says how many
combos the plugin currently intercepts.

On macOS this needs the Accessibility permission, see [macOS](#macos). On Linux your desktop swallows
the key for the plugin, after asking you once, see
[Keeping a hotkey from reaching other apps on Linux](#keeping-a-hotkey-from-reaching-other-apps-on-linux).

This works for the large majority of applications, games included, but a keyboard hook is not
guaranteed to reach every input path: a title using exclusive DirectInput or kernel-level anti-cheat
may still see the raw keystroke. Only testing the specific application tells.

## Scoping a hotkey to a device, profile or folder

By default a hotkey is global: it fires (and, if enabled, suppresses) everywhere, all the time. Three
more fields on the same trigger, **Device**, **Profile** and **Folder**, each narrow that. This is the
closest the plugin gets to Macro Deck 2's per-profile hotkey assignment, and it solves the duplicated
button problem: the same "Next" button, on the same combo, bound once in every folder, so whichever copy
is open is the one that reacts.

1. On the trigger, set any combination of **Device** (one paired device, by the name you gave it in
   Macro Deck), **Profile** and **Folder**. Leave a field on its **Any** default to not filter on it.
2. Save. The trigger now only fires, and only suppresses, while some connected client matches every
   field you set at once. Setting both Device and Folder means that folder *on that device*, not either
   one on its own.

For example: bind the same combo in Folder A, B and C, each trigger's **Folder** field set to its own
folder. Whichever folder is open when the combo fires is the only one whose trigger runs.

Want two devices to react independently rather than together? Give each its own combo, with **Device**
set to that device. A shared combo scoped only by folder reacts on every device that has that folder
open.

**Device** only lists paired devices. A client with none behind it (a plain browser tab or the desktop
app's own window) can never match a Device filter, only Profile and Folder.

## macOS

macOS only lets an app see keys pressed in other apps once you allow it. The plugin runs inside Macro
Deck, so the permission goes to **Macro Deck**, under **System Settings > Privacy & Security**:

- **Input Monitoring** is enough for hotkeys to fire. Without it nothing fires; the integration shows
  a problem saying so in Macro Deck's Integrations page, and asks macOS to list Macro Deck there.
- **Accessibility** is needed as well for
  [Also stop this key from reaching other apps](#keeping-a-hotkey-from-reaching-other-apps). Without it
  hotkeys still fire, but the focused app sees the key too. The integration shows a warning about it
  only once a trigger actually asks for suppression.

The plugin checks again every few seconds, so a newly granted permission takes effect without a
restart, and taking Accessibility away drops it back to watching only. If it does not, restart Macro
Deck.

Differences from Windows:

- Command is `Meta` and Option is `Alt` in the combo editor, so record a combo rather than picking its
  modifiers by hand if in doubt.
- While a password field or another secure text field has focus, macOS hides every key from every app
  that watches the keyboard, so no hotkey fires there.
- Caps Lock, Fn, `F21`-`F24` and the media keys can never be a combo's key.
- Only Apple silicon Macs are supported.

## Linux

Wayland gives an app no way to watch keys pressed in other apps, so on Linux the plugin reads the
keyboards directly from `/dev/input` (evdev). That works the same under Wayland and X11, but needs the
user running Macro Deck to be in the `input` group:

```bash
sudo usermod -aG input $USER
```

then log out and back in. Without it nothing fires, and the integration shows a problem saying so in
Macro Deck's Integrations page; **Check again** there confirms the fix. The plugin looks for keyboards every few seconds, so a keyboard plugged in later is picked up without a
restart.

### Keeping a hotkey from reaching other apps on Linux

Reading evdev never takes a key away from anyone, so for
[Also stop this key from reaching other apps](#keeping-a-hotkey-from-reaching-other-apps) the plugin
hands the combo to your desktop through its global shortcuts portal, the same kind of permission
dialog Macro Deck shows when it sends keys. Turn the toggle on and save, and the desktop asks once
whether Macro Deck may use that combo. Allow it, and from then on the desktop swallows the key and
tells the plugin, so the trigger fires and the focused app never sees it. The desktop remembers the
answer, so it only asks again for a combo it has not seen before. This needs no `input` group: such a
hotkey fires through the desktop even while Macro Deck cannot read the keyboard.

KDE Plasma (5.27 or newer), GNOME (48 or newer) and Hyprland offer this. If you decline, or your
desktop does not offer it (Sway and other wlroots desktops, X11 window managers), the hotkey still fires
but the focused app sees the key too, and the integration shows a warning in Macro Deck's Integrations
page. **Open shortcut settings** there opens your desktop's settings for Macro Deck's shortcuts, where a
declined one can be given its key after all. On a desktop without the portal, bind the combo to a
command that does nothing in the desktop's own shortcut settings instead - the desktop then swallows
it, and the plugin still sees it, because it reads the keyboard below the desktop:

- **Sway:** `bindsym Ctrl+F3 exec true`
- **Other desktops:** a custom shortcut running the command `true`

Two things differ from Windows and macOS:

- The desktop swallows the combo everywhere: a trigger scoped to a device, profile or folder still only
  fires there, but the key is kept from other apps in every folder.
- The desktop has the last word on the key. If you change the combo in its dialog or settings, the
  trigger fires on the key you picked there.

A fullscreen game or virtual machine that asks the desktop to pass every shortcut through to it
(Wayland's "inhibit shortcuts") still receives the key while it has focus.

Other differences from Windows:

- Letters are recorded by their position on a US keyboard, not by what your layout prints there: on a
  German keyboard the key labelled `Z` fires as `Y`. Record the combo rather than picking it by hand if
  in doubt.
- Only x86-64 (linux-x64) is supported.

## Privacy

A global keyboard hook sees every key pressed on the machine, so here is exactly what the plugin does
with them. Each keystroke is compared in memory against the combos your triggers are bound to and then
forgotten. Nothing is recorded, written to disk or logged; the only hotkey-related log line is the count
of suppressed combos described above. The plugin opens no network connection of its own: the only thing
it sends anywhere is the **Hotkey pressed** event itself, to your local Macro Deck, and only when a combo
completes. It uses no AI.

On Linux, membership in the `input` group (see [Linux](#linux)) lets every program you run read the
keyboard, not only Macro Deck. That is how evdev access works and not something the plugin can narrow
down. For a hotkey that keeps its key from other apps, the plugin also talks to your desktop's portal
over the local D-Bus session bus: it registers the combo and is told when it is pressed. Nothing leaves
the machine.
