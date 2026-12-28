# dotfiles

Managed with [chezmoi](https://www.chezmoi.io/).

Designed for Ubuntu Desktop 24.04 and Ubuntu Server 24.04.

## Install

```sh
sudo apt update && sudo apt install -y curl git
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply https://github.com/LilianBoulard/dotfiles
```

## API key of opencode

`chezmoi apply` asks for the key of `proxy.llm.boulard.fr` when `~/.config/opencode/litellm-key` does not exist, and writes it only there.
To replace the key, delete that file and run `chezmoi apply`.
