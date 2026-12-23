# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A [chezmoi](https://chezmoi.io) source directory (`~/.local/share/chezmoi`) holding dotfiles for two machines:

- **darwin** — personal macOS machine (Homebrew at `/opt/homebrew`)
- **linux** — work machine, WSL2 with Linuxbrew (`/home/linuxbrew/.linuxbrew`)

Templates branch on `{{ .chezmoi.os }}`. There is no build, lint, or test step.

## Commands

```sh
chezmoi diff                 # preview what apply would change
chezmoi apply                # write managed files into $HOME
chezmoi managed              # list target paths chezmoi manages
chezmoi execute-template < file.tmpl   # render a template to check its output
brew bundle install          # install packages from ~/.Brewfile
brew bundle cleanup          # list installed packages not in ~/.Brewfile; add --force to remove them
```

Edits to source files take effect only after `chezmoi apply`.

## chezmoi Conventions That Matter Here

- `dot_` → leading `.`; `private_dot_config/` → `~/.config/` (dirs 700, files 600); `.tmpl` → Go template.
- **Source files starting with `.` are not deployed**, except chezmoi's own special files such as `.chezmoiignore` and `.chezmoidata/`, which chezmoi reads instead of copying.
- **Any other non-dot file at the repo root gets deployed to `$HOME`** unless listed in `.chezmoiignore` (which is why `CLAUDE.md` is listed there). Add new repo-only files to `.chezmoiignore`.
- Only `fish/config.fish.tmpl` and `dot_Brewfile.tmpl` are templates; everything else is copied verbatim.
- chezmoi templates fail on missing map keys, so use `get $map "key"` (not `$map.key`) for optional keys.

## Homebrew Packages

Packages are listed in `.chezmoidata/packages.yaml` under `packages.common`, `packages.darwin` and `packages.linux`; each may have `taps`, `brews` and `casks`. `dot_Brewfile.tmpl` merges `common` with the current OS's lists to produce `~/.Brewfile`, which `HOMEBREW_BUNDLE_FILE` in the fish config points at. To add a package, add it to the YAML (to `common` if both machines need it), then `chezmoi apply` and `brew bundle install`. To remove a package, delete it from the YAML, then `chezmoi apply` and `brew bundle cleanup --force`. Check the other OS's output with `chezmoi execute-template --override-data '{"chezmoi":{"os":"darwin"}}' < dot_Brewfile.tmpl`.

Don't pass `--global` to `brew bundle`: the fish config sets `HOMEBREW_BUNDLE_FILE`, and Homebrew refuses to combine the two. The variable already points every `brew bundle` command at `~/.Brewfile`.

## Theming

Everything uses **Catppuccin Mocha**, with colors set by hand in each tool:

- Alacritty: imports `~/.config/alacritty/catppuccin-mocha.toml` (managed here)
- bat: `--theme="Catppuccin Mocha"`; delta reuses it via `syntax-theme` in the `[delta "catppuccin-mocha"]` feature block of `dot_gitconfig`
- fzf: `FZF_DEFAULT_OPTS` hex colors in the fish config
- tmux: runs the catppuccin plugin from `~/.config/tmux/plugins/catppuccin/tmux/`, which this repo does not manage (it must be cloned separately). Other plugins come via TPM at `~/.tmux/plugins/tpm`.

A Tinty/Base16 theme-management setup was tried and reverted (commit `7a3b7fc`). Don't reintroduce it unless asked.

## Notes

- git aliases `l`, `r`, `hp` source shell functions from `~/.githelpers` (`dot_githelpers`). Its log format uses `}` as a column delimiter.
- tmux prefix is `C-Space`.
