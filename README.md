# BrainForge community plugins

This repository holds the plugin list that BrainForge shows under
**Settings > Plugins > Community plugins**: [`plugins.toml`](plugins.toml).

## How the list works

Each `[[plugins]]` entry names a plugin, its latest version, and where to download
its `plugin.toml` and WebAssembly component (`plugin.wasm`). BrainForge downloads
both over HTTPS. Before installing, it checks that:

- the downloaded `plugin.toml` has the entry's `id` and `version`, and
- the component's SHA-256 matches the entry's `sha256`.

Installed plugins start switched off. The user turns them on and grants the
permissions they ask for.

## Adding or updating a plugin

1. Build your plugin (see the
   [plugin guide](https://github.com/Grubester2001/brainforge/blob/main/examples/plugins/README.md)).
2. Publish `plugin.toml` and `plugin.wasm` at stable HTTPS addresses, such as a
   GitHub release of your plugin, or `plugins/<id>/<version>/` in this repository.
3. Open a pull request that adds or updates your entry in `plugins.toml`:

   ```toml
   [[plugins]]
   id = "my-plugin"                  # same as in plugin.toml
   name = "My plugin"
   version = "1.0.0"                 # same as in plugin.toml
   author = "You"
   description = "One line about what it does."
   homepage = "https://github.com/you/my-plugin"
   manifest = "https://.../plugin.toml"
   wasm = "https://.../plugin.wasm"
   sha256 = "..."                    # sha256sum plugin.wasm
   ```

Reviewers check the source behind the homepage and that the plugin asks only for the
permissions it needs.

## License

The list and the example plugins are dual licensed under MIT or Apache-2.0, at your
option.
