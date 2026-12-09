# homebrew-tap

Homebrew formulae for Christian De Leon's CLI tools.

## Install `lumos`

```bash
brew install christian-deleon/tap/lumos
```

Then add this line to the end of `~/.bashrc`:

```bash
[[ -f "$(brew --prefix)/share/lumos/lumos.bash" ]] && source "$(brew --prefix)/share/lumos/lumos.bash"
```

See [christian-deleon/lumos](https://github.com/christian-deleon/lumos) for documentation.
