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

## Settings of T3 Code

On a desktop, the settings files of T3 Code are links to `live/t3code/`, so each change made in the app changes this repository, which is public.
Read the changes before you commit them:

```sh
chezmoi git -- diff --word-diff-regex='[^,{}]+' live/
```

Before `chezmoi update`, commit or discard these changes and quit T3 Code, because the running app overwrites the client settings.
