# dotfiles - my dotfiles

Shell, prompt, git, tmux, vim, Zed, GitHub CLI and Ghostty settings for my Mac.

## New Mac

1. Install [Homebrew](https://brew.sh).
2. Clone this repo and run:

   ```
   $ ./configure all
   ```

   This installs the [Starship](https://starship.rs) prompt, links the settings into place and clones [Vundle](https://github.com/VundleVim/Vundle.vim). Run `./configure link`, `./configure install_starship` or `./configure vundle` to do one step only.

3. In Vim, run `:PluginInstall`.
4. Create `~/.gitconfig.local` with the git identity for this Mac:

   ```
   [user]
     name = Your Name
     email = you@example.com
   ```

## Links

| Repo | Linked to |
|---|---|
| `zshrc` | `~/.zshrc` |
| `zprofile` | `~/.zprofile` |
| `gitconfig` | `~/.gitconfig` |
| `gitignore_global` | `~/.gitignore_global` |
| `tmux.conf` | `~/.tmux.conf` |
| `vimrc` | `~/.vimrc` |
| `config/zed/settings.json` | `~/.config/zed/settings.json` |
| `config/gh/config.yml` | `~/.config/gh/config.yml` |
| `config/ghostty/config` | `~/.config/ghostty/config` |
| `config/starship.toml` | `~/.config/starship.toml` |

An existing file is moved to `<name>.backup` before it's linked. If that backup already exists, the file is left alone.

The shell needs no framework. On a Mac that had oh-my-zsh, `~/.oh-my-zsh` can be deleted once the settings are linked.
