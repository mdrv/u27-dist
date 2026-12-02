# u27-dist — install u27 on a fresh device

Public, read-only distribution of **u27** (`mdrv/u27`, private). Every
`just publish` in the source repo uploads the current `HEAD` here as a
source tarball, so a brand-new device can install without `git` and
without access to the private repo. Nothing here is edited by hand: the
README and the tarball are both generated from u27.

## Bootstrap (fresh OS)

Fresh Arch Linux? [`alx`](https://github.com/mdrv/alx) runs the whole
post-install checklist first and installs u27 as one of its tasks:

```sh
curl -fsSL https://mdrv.github.io/alx/alx.sh | sh
```

Only u27, by hand:

```sh
sudo pacman -S --needed just prek curl
sudo install -d -o "$USER" /g && cd /g
curl -fsSL https://github.com/mdrv/u27-dist/releases/latest/download/u27.tar.gz | tar xz
cd u27 && just bootstrap
```

`/g` is where u27 expects to live (git repos, `@g` subvolume in the mdrv
layout). Pick another directory if this device differs — the manager only
cares about the path it is run from.

To verify the download first:

```sh
curl -fsSLO https://github.com/mdrv/u27-dist/releases/latest/download/u27.tar.gz.sha256
sha256sum -c u27.tar.gz.sha256
```

## What `just bootstrap` does

1. installs `nushell` through pacman when it is missing;
2. runs `prek install` — the commit and push gates (prek missing → a
   notice, gates stay off until it is installed);
3. writes a `~/.u.nuon` skeleton: `DEVICE.TYPE` from `uname -m`, empty
   `ENV` / `NVIM` / `DB` / `SYNC` / `WP` sections;
4. runs `u27 bootstrap` — the first apply of every path in `apps.nuon`
   that is compatible with this device.

## After bootstrap

- `~/.u.nuon` is device-local and never enters the repo. Fix
  `DEVICE.TYPE` if the autodetect is wrong, and add `KEYS` for the API
  keys referenced by `@u27:NAME@` placeholders in
  `configs/opencode/opencode.jsonc`. A missing key stays literal and is
  visible in every diff — that is intended.
- `just status` or `just dash` — what is linked and what needs attention.
- `just apply` — TUI picker, repo → home. `just resolve` — conflicts,
  keep-both, missing paths.
- `just fix` before committing; the hooks run `check`, `dprint-check` and
  `lint` for you.

## Updating

Re-run the bootstrap block: the newest release simply overwrites the tree.
`.state/` (sync bookkeeping) is not part of the tarball and survives. To
start over cleanly, delete `/g/u27` except `.state/`.

With access to the private repo, clone instead — `git clone
git@github.com:mdrv/u27.git /g/u27` — and this tarball is only the
fallback for devices without `git` or without access.
