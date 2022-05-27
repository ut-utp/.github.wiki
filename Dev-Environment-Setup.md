> Note: We offer binary releases [for the TUI](https://github.com/ut-utp/tui/releases) and [for the TM4C](https://github.com/ut-utp/tm4c/releases) on their respective GitHub repos.
>
> You only need to follow these steps if you wish to make _changes_ to these repos.

## Basic Setup

First, install a Rust toolchain:

  - [Windows](Windows-Dev-Env-Setup)
  - [MacOS](macOS-Dev-Env-Setup)
  - [Linux](Linux-Dev-Env-Setup)

This should be all you need to do to be able to build [`ut-utp/core`](github.com/ut-utp/core) and [`ut-utp/tui`](github.com/ut-utp/tui).

### Recommended Extras:

  - [`cargo-expand`](https://lib.rs/crates/cargo-expand)
    + [`core`](github.com/ut-utp/core) uses macros quite heavily, this tool lets you see what they expand into
  - [`cargo-edit`](https://lib.rs/crates/cargo-edit)
  - [`cargo-update`](https://lib.rs/crates/cargo-update)

Once you have a working Rust installation you can install these with `cargo install ...` (i.e. `cargo install cargo-expand`).

#### Using `nix`?

If you're using [`nix`](https://nixos.org/) on macOS or Linux, simply run `nix develop` (or use [`nix-direnv`](https://github.com/nix-community/nix-direnv)). All our repos have [nix flakes](https://nixos.wiki/wiki/Flakes) with [shells](https://nixos.wiki/wiki/Development_environment_with_nix-shell) with all the dependencies you need provided for you.

TODO: core, tm4c, assembler

## IDE Setup

Rust has [broad support](https://areweideyet.com/) amongst the popular text editors and IDEs.

If you don't already have a favorite, we recommend using [VSCode](https://code.visualstudio.com/) with [`rust-analyzer`](https://rust-analyzer.github.io/manual.html#installation). All our repos have VSCode workspaces that include lists of helpful extensions and other useful repo-specific tooling.

TODO: core, tm4c, assembler

## Embedded Development Setup

In general this requires:
  - `openocd`
    + Windows: available [here](https://gnutoolchains.com/arm-eabi/openocd/)
      * note: you may need to grab [7-zip](https://www.7-zip.org/) to extract this file 

`lm4flash`?

Recommend:
  - `gdb`
  - `gdb-dashboard`
  - `cargo-binutils`
  - `cargo-bloat`

### For the TM4C

On Windows: TI ICDI drivers

TODO

TODO: rust-toolchain.toml so that the toolchain target gets fetched for you, etc.

## Rust WASM Development Setup

Need: node, wasm-pack, ...

Recommend:
  - 

TODO