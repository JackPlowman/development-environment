# Development Environment (macOS) — AI Agent Instructions

## Project Overview

Personal macOS dotfiles, Homebrew `Brewfile`, Zed editor settings, Zsh/Oh My Zsh configuration, Oh My Posh theme, and Git helper scripts managed via **GNU Stow** (`stow -t ~/ -R .`).

## Key Files

- `.zshrc`: Oh My Zsh setup (`aws`, `terraform`, `git`, `poetry`, `poetry-env`, `thefuck`), Oh My Posh, Zoxide, FZF (`development-configuration/zsh-other-files/fzf-git-shortcuts.zsh`), `eza`, `bat`, and aliases (`commit`, `branch_cleanup`, `rebase`, `main`, `master`, `fetch-all`, `commands`, `pretty`, `reload`).
- `.config/zed/settings.json`: Zed editor configuration. Always run `mkdir -p ~/.config/zed` before `stow` so GNU Stow does not symlink all of `~/.config` into this public repository.
- `Brewfile`: Homebrew package manifest (`brew bundle install`; `brew bundle dump --force` replaces the file—review the diff before committing).
- `development-configuration/`: `commands.md`, `config/oh-my-posh.json`, `scripts/*.sh`, and `zsh-other-files/fzf-git-shortcuts.zsh`.
- `.stow-local-ignore`: lists repository-only files (`AGENTS.md`, `README.md`, `TOOLS.md`, `Brewfile`, `Justfile`, `docs`, `.github`, etc.) that GNU Stow must **not** symlink into `~/`. Whenever adding a new repo-only root file or directory, add it to `.stow-local-ignore`.
- `TOOLS.md`: catalog of fonts, terminal tools, Zsh plugins, and apps.
- `.github/tool-configurations/`: centralized linter and scanner configs.

## Commands & Workflows

### Setup & Dotfiles

```bash
brew bundle install
mkdir -p ~/.config/zed
stow -t ~/ -R .
```

### Repo-Wide Checks (Root `Justfile`)

```bash
just prettier-check       # Check formatting across the repo
just prettier-format      # Format files with Prettier
just format               # Format Justfile
just format-check         # Check Justfile formatting
just editorconfig-check   # Validate .editorconfig compliance
just gitleaks-detect      # Secret scanning
just actionlint-check     # GitHub Actions syntax/lint checks
just zizmor-check         # GitHub Actions security audit (--persona=auditor)
just prek-check           # Validate .pre-commit-config.yaml
just actions-lock-check   # Verify .github/workflows/actions.lock
just install-git-hooks    # Install git hooks via prek
just update               # Relock actions and update prek hooks
```

## Conventions & Safety

- **Public repository:** Never commit secrets, tokens, private keys, or machine-private credentials.
- **GNU Stow hygiene:** Keep repo-only root files listed in `.stow-local-ignore` so they are never symlinked into `~/`.
- **Formatting:** `.editorconfig` enforces UTF-8, LF (`\n`) line endings, 2-space indentation, trimmed trailing whitespace, and a single trailing newline across **all** files (including `*.md`).
- **CI & git hygiene:** Keep GitHub Actions SHA-pinned and tracked in `.github/workflows/actions.lock`, use signed commits, and open squash-merge PRs.
