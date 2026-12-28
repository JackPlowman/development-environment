# Development Environment

This repository contains my development environment configuration files, including dotfiles for Zsh, and other tools. It is designed to be used with GNU Stow to manage the symlinks in your home directory.

## Getting Started

Install [Homebrew](https://brew.sh), then run the following commands to install the tools in the `Brewfile`:

```bash
git clone https://github.com/JackPlowman/development-environment.git
cd development-environment
brew bundle install
```

Install [Oh My Zsh](https://ohmyz.sh), which the `.zshrc` file loads:

```bash
git clone https://github.com/ohmyzsh/ohmyzsh.git ~/.oh-my-zsh
```

Stow the dotfiles in your home directory. Creating the Zed folder first stops Stow linking the whole `~/.config` folder to this public repository:

```bash
mkdir -p ~/.config/zed
stow -t ~/ -R .
```

Open the `.zshrc` file in your text editor and make any necessary changes.

Then start a new terminal session, open the terminal and run the following command:

```bash
source ~/.zshrc
```

Go back to the `development-environment` folder and install the Git hooks, which check for secrets before each commit:

```bash
just install-git-hooks
```

## Homebrew

### Update brewfile

To update the brewfile with everything installed on this machine, run the following command. It replaces the file and leaves out tools from taps you haven't trusted, so check the diff before you commit:

```bash
brew bundle dump --force
```

### Install from brewfile

To install from the brewfile, run the following command:

```bash
brew bundle install
```
