# dotfiles

Managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Setup

```sh
git clone --recurse-submodules https://github.com/ChienNQuang/dotfiles.git ~/dotfiles
cd ~/dotfiles
stow git ghostty zed
stow --dir="$HOME/dotfiles/agents" --target="$HOME" --no-folding shared pi pi-personal pi-holistics claude
npm install -g pi-profiles
ppi set-default personal
```

Each top-level directory is a "package". `stow <pkg>` symlinks the contents into `$HOME`.

The `agents/` submodule is itself a Stow directory. The common `shared` and `pi` packages can be installed alongside either or both profile packages. Profiles live under `~/.pi/profiles/` and are launched through [`ppi`](https://github.com/chaychoong/pi-profiles). It is stowed with `--no-folding` so credentials, sessions, caches, and other runtime state remain outside the repository. See [agents/README.md](agents/README.md) for installation details.

## Pi profiles

Install the profile manager once:

```sh
npm install -g pi-profiles
```

Both profiles can coexist. Choose the default independently on each machine and
launch Pi through `ppi`:

```sh
ppi list
ppi set-default personal
ppi use personal
ppi use holistics
```

With a default selected, `ppi` launches it directly. Pass ordinary Pi arguments
after `--`:

```sh
ppi
ppi use holistics -- --model openai-codex/gpt-5.6-sol
ppi use personal -- -p "Summarize this repository"
```

Ordinary `pi` still uses the unprofiled base configuration.

## Packages

- `git/` — `.gitconfig` (with delta), `.gitignore_global`
- `ghostty/` — `~/.config/ghostty/config`
- `zed/` — `~/.config/zed/settings.json`
- `agents/` — Agent configuration submodule with shared harness packages and machine-specific Pi profiles

## Add a new package

1. Create `<pkg>/` mirroring the path under `$HOME` (e.g. `<pkg>/.config/foo/bar`).
2. `stow <pkg>` from `~/dotfiles`.
3. To remove: `stow -D <pkg>`.
