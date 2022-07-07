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
  - [`cargo-update`](https://lib.rs/crates/cargo-update)

Once you have a working Rust installation you can install these with `cargo install ...` (i.e. `cargo install cargo-expand`).

#### Using `nix`?

If you're using [`nix`](https://nixos.org/) on macOS or Linux, simply run `nix develop` (or use [`nix-direnv`](https://github.com/nix-community/nix-direnv)). All our repos have [nix flakes](https://nixos.wiki/wiki/Flakes) with [shells](https://nixos.wiki/wiki/Development_environment_with_nix-shell) with all the dependencies you need provided for you.

To set up `nix` (for use with VSCode):
  - [install Nix](https://nixos.org/download.html)
    * be sure to pick the "multi-user installation"
  - [enable Flakes](https://nixos.wiki/wiki/Flakes)
    * add `experimental-features = nix-command flakes` to `~/.config/nix/nix.conf`
      + i.e. run `mkdir -p ~/.config/nix/; echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf`
  - install `direnv`:
    * i.e. run `nix-env -f '<nixpkgs>' -iA direnv`
    * [add the direnv shell hook](https://direnv.net/docs/hook.html)
  - [install `nix-direnv`](https://github.com/nix-community/nix-direnv#installation)
    * run `nix-env -f '<nixpkgs>' -iA nix-direnv`
    * and add `source $HOME/.nix-profile/share/nix-direnv/direnvrc` to `$HOME/.direnvrc`
      + i.e. run `echo 'source $HOME/.nix-profile/share/nix-direnv/direnvrc' >> ~/.direnvrc`
  - restart your terminal to load `nix`
    * depending on your setup you may need to run log out and log in again for all processes (like VSCode) to see things in your Nix profile
    * if you're not sure how applications pick up environment variables on your system, logging out and logging in again is the best option
  - [install VSCode](https://code.visualstudio.com/)
  - [install the VSCode direnv extension](https://marketplace.visualstudio.com/items?itemName=mkhl.direnv)

Then, for any UTP repo, open the `.code-workspace` file (for example, [`.vscode/tm4c.code-workspace](https://github.com/ut-utp/tui/blob/main/.vscode/workspace.code-workspace) for the `utp/tm4c` repo) in VSCode and follow the prompts to install the recommended extensions.

`direnv` should prompt you to "allow" the `.envrc` in the repo and once you do it will prompt you to reload your extensions. Once you do so you should have a fully functional development environment for the repo.

TODO: core, assembler

## IDE Setup

Rust has [broad support](https://areweideyet.com/) amongst the popular text editors and IDEs.

If you don't already have a favorite, we recommend using [VSCode](https://code.visualstudio.com/) with [`rust-analyzer`](https://rust-analyzer.github.io/manual.html#installation). All our repos have VSCode workspaces that include lists of helpful extensions and other useful repo-specific tooling.

TODO: core, assembler

## Embedded Development Setup

If you wish to debug embedded programs, you'll need to install some extra tools.

> We _strongly_ recommend [using `nix`](#using-nix) + [VSCode](#ide-setup) if you are on macOS or Linux; it will handle managing all of these tools for you.

In general this requires some common packages as well as board specific tools (i.e. the TI ICDI drivers for the TM4C).

The common packages are:
  - [`openocd`](https://openocd.org/pages/about.html)
    + Windows: available [here](https://gnutoolchains.com/arm-eabi/openocd/)
      * note: you may need to grab [7-zip](https://www.7-zip.org/) to extract this file
      * add the `bin` directory to your `PATH` ([this guide](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/) may be helpful)
    + macOS: outside of [using `nix`](#using-nix), [`brew`](https://brew.sh/) is probably the best way to install `openocd` on macOS
      * first [install brew](https://brew.sh/) if you haven't already 
      * then, [this](https://formulae.brew.sh/formula/open-ocd) is the package; running `brew install open-ocd` will install it
    + Linux: installation will vary with your distribution
      * your distribution's package manager likely has `openocd` (i.e. `apt install openocd`)
      * if not, the OpenOCD website [has some suggestions](https://openocd.org/pages/getting-openocd.html)
  - [`gdb`](https://sourceware.org/gdb/)
    + Windows: unofficial binaries are available [here](https://github.com/adamrehn/gdb-multiarch-windows/releases)
      * be sure to add the extracted gdb folder to your `PATH`
      * alternatively, the source is available [here](https://sourceware.org/gdb/download/) if you'd rather build it yourself
    + macOS: once again, brew is likely your best option
      * once you [install `brew`](https://brew.sh): run [`brew install gdb`](https://formulae.brew.sh/formula/gdb)
      * **Note:** Apple Silicon users will need to install the `x86_64` version of this package since the `gdb` package [does not run on aarch64 yet](https://formulae.brew.sh/formula/gdb)
        - To do so, first follow [these instructions](https://medium.com/mkdir-awesome/how-to-install-x86-64-homebrew-packages-on-apple-m1-macbook-54ba295230f) to set up `brew` for `x86_64` installation
        - Then run `arch -x86_64 /usr/local/homebrew/bin/brew install gdb`
        - Alternatively, [use `nix`](#using-nix); it handles all of this for you 
    + Linux: check your distro's package manager first (i.e. `apt install gdb-multiarch`)
      * **Note:** our repos are configured to expect `gdb-multiarch` to be present in `$PATH`, if your repo only offers a `gdb` binary with ARM support you'll need to use `update-alternatives` or a symlink to expose `gdb-multiarch` 
  - (optional) the [LLVM binutils](https://llvm.org/docs/CommandGuide/#gnu-binutils-replacements):
    + VSCode's [Cortex Debug extension](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug) uses this; feel free to skip installing this if you're not using that extension
    + Windows: 
    + macOS: [`brew install llvm`](https://formulae.brew.sh/formula/llvm#default)
    + Linux: varies per distro (i.e. [`apt install llvm-13-tools`](https://packages.ubuntu.com/search?keywords=llvm&searchon=names&suite=jammy&section=all))
      * be sure to use `update-alternatives` or your distro's equivalent to get `llvm-objdump` and `llvm-nm` aliases (if, for example, you package exposes versioned binary names like `llvm-13-nm`).
      * see [this page](https://releases.llvm.org/download.html) for alternate ways to get and install a release

Recommended, but not required:
  - [`gdb-tools`](https://github.com/vuvova/gdb-tools/)
  - [`gdb-dashboard`](https://github.com/cyrus-and/gdb-dashboard)
  - [`screen`](https://linux.die.net/man/1/screen)
    + the UTP projects do _not_ use serial to transport human readable data but for experiments where you want to log things, having a [serial monitor](https://learn.adafruit.com/adafruit-arduino-lesson-5-the-serial-monitor) can be handy
  - [`cargo-binutils`](https://lib.rs/crates/cargo-binutils)
    + handy for analyzing the final binary
  - [`cargo-bloat`](https://lib.rs/crates/cargo-bloat)
    + useful for keeping binary size in check

### For the TM4C

For the TM4C specifically, you'll also need:
  - [TI ICDI drivers](https://www.ti.com/tool/STELLARIS_ICDI_DRIVERS) (only needed on Windows)
    + Download [here](https://www.ti.com/litv/zip/spmc016a); detailed installation instruction [here](https://www.ti.com/lit/ml/spmu287c/spmu287c.pdf)

##### `udev` rule

You may also want to configure a [udev rule](https://wiki.debian.org/udev) (Linux only). This will allow you to interact with the board (i.e. `screen`, the UTP TUI) without needing to run as root.

To install:
  - on NixOS:
    + add this:
      ```nix
      services.udev.extraRules = ''
        # We can only alias, not rename, so: we change the permissions of `ttyACM0` too.  
        KERNEL=="ttyACM0", MODE:="0666"
        # TI Stellaris Launchpad
        SUBSYSTEM=="usb", ATTR{idVendor}=="1cbe", ATTR{idProduct}=="00fd", GROUP:="plugdev", MODE:="0666", SYMLINK+="tm4c"
      '';
      ```
      to your `configuration.nix`
    + run `sudo nixos-rebuild switch`
  - on other Linux distros:
    + put the above (or a different udev rule like [this one](https://github.com/rrbutani/tm4c-llvm-toolchain/blob/bb36dba9d52a9b51350ff8c035fdc91e87cc8b90/misc/99-tiva-launchpad.rules)) in `/etc/udev/rules.d`
    + i.e. run something like:
      ```bash
      echo 'KERNEL=="ttyACM0", MODE:="0666"' | sudo tee /etc/udev/rules.d/99-tiva-launchpad.rules
      echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="1cbe", ATTR{idProduct}=="00fd", GROUP:="plugdev", MODE:="0666", SYMLINK+="tm4c"' | sudo tee -a /etc/udev/rules.d/99-tiva-launchpad.rules
      ```

Finally:
  - run:
    ```bash
    sudo udevadm control --reload
    sudo udevadm trigger
    ```
    so that the new udev rule will take effect
  - with your board plugged in, run:
    ```
    ls -l /dev/tm4c
    ```
    to verify that you now have permission to access your board

#### `lm4flash`

If you're just looking to flash binaries onto your TM4C you can use [`lm4flash`](https://github.com/utzig/lm4tools) instead of OpenOCD.

TODO: link to the nixpkg [once it's up](https://github.com/NixOS/nixpkgs/pull/175052)

For Windows:
  - here's an [x86_64 binary](https://github.com/ut-utp/.github/wiki/assets/binaries/windows/lm4flash.exe)

For macOS:
  - here's a [universal binary](https://github.com/ut-utp/.github/wiki/assets/binaries/macos/lm4flash)
  - alternatively you can [install it with `brew`](https://formulae.brew.sh/formula/lm4tools) (`brew install lm4tools`)
  - or [with `nix`](TODO): `nix-shell -p lm4tools`

For Linux:
  - here's an [x86_64 binary](https://github.com/ut-utp/.github/wiki/assets/binaries/linux-amd64/lm4flash) and an [arm64 binary](https://github.com/ut-utp/.github/wiki/assets/binaries/linux-arm64/lm4flash)
  - alternatively you can install it from [your distro's package manager](https://launchpad.net/ubuntu/+source/lm4tools) (i.e. `apt install lm4tools`)
  - or [with `nix`](TODO): `nix-shell -p lm4tools`

## Rust WASM Development Setup

Need: node, wasm-pack, ...

Recommend:
  - [`twiggy`](https://lib.rs/crates/twiggy)

TODO