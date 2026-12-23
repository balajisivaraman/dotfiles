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
brew bundle install --global # install packages from ~/.Brewfile
```

Edits to source files take effect only after `chezmoi apply`.

## chezmoi Conventions That Matter Here

- `dot_` → leading `.`; `private_dot_config/` → `~/.config/` (dirs 700, files 600); `.tmpl` → Go template.
- **Source files starting with `.` are not deployed.** That is why `.Brewfile.personal` and `.Brewfile.work` exist only as inputs: `dot_Brewfile.tmpl` `include`s one of them based on OS to produce `~/.Brewfile` (which `HOMEBREW_BUNDLE_FILE` in the fish config points at).
- **Any other non-dot file at the repo root gets deployed to `$HOME`** unless listed in `.chezmoiignore` (which is why `CLAUDE.md` is listed there). Add new repo-only files to `.chezmoiignore`.
- Only `fish/config.fish.tmpl` and `dot_Brewfile.tmpl` are templates; everything else is copied verbatim. When adding a package, put it in the right per-machine Brewfile (or both).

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
