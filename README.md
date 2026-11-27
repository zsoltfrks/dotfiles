# ~/.dotfiles

This repository contains my personal configuration files managed with [chezmoi](https://www.chezmoi.io) on Windows 11 and macOS 26.

<div align="center">

[Install](#install) | [License](#license)

</div>

## Install

On Windows, install [chezmoi](https://www.chezmoi.io) and [Git](https://git-scm.com/) with winget:

```powershell
winget install twpayne.chezmoi Git.Git
chezmoi init --apply zsoltfrks/dotfiles
```

On macOS, install [Homebrew](https://brew.sh/) first:

```bash
brew install chezmoi git
chezmoi init --apply zsoltfrks/dotfiles
```

## License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for more information.
