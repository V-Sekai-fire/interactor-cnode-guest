# interactor-guest-cnode

An Erlang C node that runs a godot-sandbox guest ELF inside libgodot and shows it on a GPU console window.

## What it is for

One host serves any guest to Erlang and Elixir with one message shape, so a guest needs no node of its own. [docs/message-shape.md](docs/message-shape.md) has the shape, and `service/asyncapi.yaml` describes it for tools.

## Build and run

```sh
nix build .#guest-cnode .#libgodot .#sandbox-addon
```

`libgodot` is a full Godot compile. [docs/resume.md](docs/resume.md) has the run command.

## Status

The node answers `ping`, `info`, `load`, `vmcall` and `cancel`. Loading a real guest is not tested yet, and a Windows build is not started. It hosts guests, so it releases no ELF.

## Licence

Apache-2.0 OR MIT, at your option; see [LICENSE-APACHE](LICENSE-APACHE) and [LICENSE-MIT](LICENSE-MIT).
