# System Hotkeys

<a href="https://macro-deck.app/store/com.pyflat.system-hotkeys">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png">
    <img alt="Open in the Macro Deck Store" src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Light.png" height="56">
  </picture>
</a>

Run any [Macro Deck 3](https://macro-deck.app/) automation with a keyboard shortcut, from anywhere on
your computer. Press Alt+F1 while a game or the browser has focus, and Macro Deck still sees it.

- **Global hotkeys** as an event trigger: bind an Automation or a widget flow to **Hotkey pressed** and
  pick the combo.
- **Keep a key from reaching other apps**, per hotkey, when it would also do something in the focused
  app.
- **Scope a hotkey** to one device, profile or folder, so the same combo can do something different in
  each folder.
- Runs on **Windows** and **macOS** (Apple silicon).

## Getting started

1. Install **System Hotkeys** from the Macro Deck Store. There is nothing to set up.
2. In Macro Deck, open **Automations** (or a widget's flow editor) and add an **Event** trigger for
   **Hotkey pressed**.
3. In the trigger's **Hotkey** field, click **Record** and press the combo.
4. Add what should happen when the hotkey fires.

On macOS, allow Macro Deck to read the keyboard first, see [macOS](#macos).

## Trigger options

Every setting lives on the trigger itself:

| Option                                          | What it does                                                                                           |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Hotkey**                                      | The combo. A key without a modifier works too, but a bare letter then fires on every press of it.      |
| **Also stop this key from reaching other apps** | The focused app no longer sees the combo's last key. Modifiers like Ctrl or Shift are never held back. |
| **Device**, **Profile**, **Folder**             | Only fire while a connected device matches all of them. Leave them on **Any** for a global hotkey.     |

Bind the same combo once per folder, each trigger set to its own **Folder**, and only the folder that
is open reacts.

## macOS

macOS asks before an app may see keys pressed in other apps. Allow **Macro Deck** under **System
Settings > Privacy & Security**:

- **Input Monitoring**, so that hotkeys fire at all.
- **Accessibility** as well, if a trigger uses **Also stop this key from reaching other apps**.

The plugin shows a notification when one is missing and picks up the permission a few seconds after
you grant it.

## Privacy

The plugin sees every key you press, so to be clear: each key is compared in memory with the combos of
your triggers and then forgotten. Nothing is recorded, saved or logged, and the plugin opens no network
connection. The only thing it sends is the **Hotkey pressed** event, to your own Macro Deck. It uses no
AI.

## Problems?

- **Nothing fires on macOS.** Turn on Macro Deck under **Input Monitoring**, see [macOS](#macos). If it
  still does not work after a few seconds, restart Macro Deck.
- **The key still reaches the app.** On macOS, Macro Deck also needs **Accessibility**. Some games with
  anti-cheat or exclusive keyboard input see the key anyway.
- **A hotkey with Fn does not work.** The keyboard handles Fn itself, so the computer only sees the key
  Fn turns it into (for example numpad `+`). Record the combo to see what arrives.
- **No hotkey fires in a password field on macOS.** macOS hides all keys from other apps there.
- **A trigger with a Device never fires.** A browser tab or the desktop app's own window is not a paired
  device. Use **Profile** or **Folder** for those.

Still stuck? [Open an issue](https://github.com/PyFlat/System-Hotkeys/issues) with your operating system
and the combo.

## More

- [User guide](https://github.com/PyFlat/System-Hotkeys/blob/main/docs/guide.md): every option in
  detail, which keys work, and the differences on macOS
- [Development](https://github.com/PyFlat/System-Hotkeys/blob/main/docs/development.md): building,
  running and packing the plugin

MIT licensed, see [LICENSE](https://github.com/PyFlat/System-Hotkeys/blob/main/LICENSE).
