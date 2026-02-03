# conda-zsh-completion

Zsh completion support for the `conda` package manager.

Please see the top of the `_conda` file for detailed information about usage,
installation, and configuration options.

---

## Reloading the Completion After Modifying `_conda`

If you modify the `_conda` completion script but the changes do **not** take
effect immediately, it is usually because Zsh is still using cached completion
data or an already-loaded function definition.

You can force Zsh to reload the completion system by running the following
commands:

```shell
# Completely clear the zsh completion cache
rm -f ~/.zcompdump*

# Re-initialize the completion system
autoload -U compinit
compinit

# Force unload and reload the _conda completion function
unfunction _conda 2>/dev/null
autoload -U _conda
```

After running these commands, try invoking completion again, for example:

```shell
conda <TAB>
```
License

This project is licensed under the BSD 3-Clause License.

See: [https://opensource.org/license/BSD-3-clause](https://opensource.org/license/BSD-3-clause)
