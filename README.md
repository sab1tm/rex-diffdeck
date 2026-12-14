# DiffDeck for Rex

Toggles a [DiffDeck](https://github.com/sab1tm/diffdeck) pane to the right of the current terminal, showing the uncommitted Git changes of the folder that terminal is in.

## Install

```sh
git clone https://github.com/sab1tm/rex-diffdeck ~/.config/rex/plugins/diffdeck
```

```lua
-- ~/.config/rex/init.lua
require("plugins.diffdeck").setup{ key = "alt+cmd+g" }
```

```sh
rex config reload
```

`alt+cmd+g` is not used by any built-in Rex action; pick another key or leave `key` out to use only the command palette. Then press the key, or run **Toggle DiffDeck** from the command palette. Running it again closes the pane, and so does quitting DiffDeck with `q`.

If DiffDeck itself is not installed, the action offers to install it with Homebrew (`brew install --cask sab1tm/tap/diffdeck`) or with the [install script](https://github.com/sab1tm/diffdeck/blob/main/install.sh), runs the installer in the new pane and then starts DiffDeck. The install script puts the binary in `/usr/local/bin` and may ask for your `sudo` password to write there. The Homebrew cask removes the macOS quarantine flag from the binary, since the release is not notarized.

## Options

| Option | Default | Description |
| --- | --- | --- |
| `key` | none | Key to bind the action to, such as `"alt+cmd+g"`. |
| `ratio` | `0.6` | Share of the width the current pane keeps. |

## What it runs

- `$SHELL -lc 'command -v diffdeck; command -v brew'` to check what is installed, so `PATH` matches your terminal.
- `diffdeck` in the new pane, in the folder of the program running in the current terminal.
- The installer you choose, only after you pick it.

Works on macOS and Linux. With a remote session, the installed check runs on the machine with the Rex app, while the pane runs on the remote host.

## License

[MIT](LICENSE)
