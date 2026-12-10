# Pole Native Rust Plugin Guide (`rust-example-plugin`)

Official template and developer guide for building **native Rust** plugins with GTK4 + Libadwaita UI, Unix-socket IPC control, and custom keybindings for the **Pole** educational IDE.

Related repositories:
- **Pole IDE & Rust SDK (`crates/pole-plugin-api`)**: https://github.com/NeooMir/Pole
- **Official Python SDK (`neoomir-pypole`)**: https://github.com/NeooMir/PyPole
- **Official Python Example Plugin**: https://github.com/NeooMir/example-plugin

---

## 1. Project Structure

```text
rust-example-plugin/
├── Cargo.toml         # Depends on pole-plugin-api, gtk4, libadwaita
├── build-cargo.sh     # Cargo helper invoked by Meson
├── meson.build        # Builds binary and packages rust-example.plug
├── plugin.json        # Plugin manifest & declarative keybindings
└── src/
    └── main.rs        # GTK4/Libadwaita UI + PoleClient IPC & keybinding events
```

---

## 2. Adding the Rust SDK (`pole-plugin-api`)

Reference `pole-plugin-api` directly from the official Pole repository in `Cargo.toml`:

```toml
[dependencies]
pole-plugin-api = { git = "https://github.com/NeooMir/Pole", package = "pole-plugin-api" }
```

### Connecting to Pole IDE

```rust
use pole_plugin_api::{PluginKeybindingRequest, PoleClient};

let client = PoleClient::new()?; // Auto-discovers NEOMIR_SOCKET / POLE_SOCKET
let state = client.robot_get_state()?;
client.robot_right()?;
client.console_print("Hello from Rust plugin!\n")?;
```

---

## 3. Creating & Handling Keybindings

### Option A: Declarative Keybindings in `plugin.json`

Declare shortcuts in `plugin.json` so Pole registers them automatically as soon as the plugin is enabled:

```json
{
  "id": "rust-example",
  "name": "Rust Native Plugin",
  "version": "1.1.0",
  "author": "NeoMir Team",
  "description": "Native Rust plugin for Pole with GTK4/Libadwaita UI and custom keybindings.",
  "enabled": false,
  "entry": "rust-example-plugin",
  "keybindings": [
    {
      "id": "rust_snippet_loop",
      "title": "Rust Plugin: Paint Row",
      "shortcut": "Ctrl+Shift+R",
      "snippet": "нц пока справа свободно\n  закрасить\n  вправо\nкц\nзакрасить\n$CURSOR",
      "python_snippet": "while robot.free_right():\n    robot.paint()\n    robot.right()\nrobot.paint()\n$CURSOR",
      "emit_event": true
    }
  ]
}
```

### Option B: Dynamic Keybindings at Runtime

```rust
let req = PluginKeybindingRequest::new("rust_dynamic_square", "Ctrl+Shift+E")
    .with_plugin_id("rust-example")
    .with_title("Rust Plugin: Square Template")
    .with_snippet("нц 4 раз\n  вперед 50\n  вправо 90\nкц\n$CURSOR")
    .with_python_snippet("for _ in range(4):\n    forward(50)\n    turn_right(90)\n$CURSOR")
    .with_emit_event(true);

client.register_keybinding(&req)?;

for ev in client.poll_keybinding_events(Some("rust-example"))? {
    println!("Triggered {} ({})", ev.id, ev.shortcut);
}
```

Users can customize any plugin shortcut in **Settings → Shortcuts** or trigger it from the editor's **Insert** menu.

---

## 4. Building & Packaging `.plug`

Requirements: `rustc`, `cargo`, `meson`, `ninja`, `gtk4-devel`, `libadwaita-devel`.

```bash
meson setup _build --buildtype=release
ninja -C _build
```

This outputs:
- `_build/rust-example-plugin` — native plugin executable
- `_build/rust-example.plug` — single-file `.plug` archive ready to import via **Settings → Extensions → Select .plug...**

To install system-wide:
```bash
sudo ninja -C _build install
```
