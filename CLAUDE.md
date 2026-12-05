# Fresh — personal fork

This is a personal fork of [sinelaw/fresh](https://github.com/sinelaw/fresh), a
non-modal terminal editor written in Rust. Remotes: `origin` is the fork
(`orizaruk/fresh`), `upstream` is the original. The fork's owner uses it as their
daily editor on Windows and in WSL (Ubuntu 24.04) and is adding features of their own.

Upstream's contributor rules apply to every change here; read them first:

@CONTRIBUTING.md

## What the fork is for

A snappy, uncluttered, VS Code-feeling editor: normal keyboard and mouse use,
no modal editing, with full LSP (hover types, go to definition, signature help)
for C#, C++ and Python.

Feature ideas, not yet started:

- **Yazi-style file explorer.** Miller columns (parent / current / preview),
  arrow keys and h/j/k/l plus mouse, toggled with Ctrl+B like today's sidebar.
  Today's explorer is `crates/fresh-editor/src/app/file_explorer.rs`.
- **WSL authority.** Let Windows `fresh.exe` open `wsl://<distro>/path` and run
  the filesystem, terminal and language servers inside WSL through `wsl.exe`,
  the way the SSH and devcontainer authorities already route them
  (see `docs/features/ssh.md`, `docs/features/devcontainer.md`,
  `docs/internal/remote-authority-trust.md`).

Prefer a plugin (TypeScript, `crates/fresh-editor/plugins/`, API in
`docs/plugins/`) when the plugin API can do the job; change the Rust code when
it can't. Keep fork changes in focused commits so pulling upstream stays easy,
and keep them upstreamable where that costs nothing.

## Building and installing the fork

Both machines run the fork from this one checkout. Install **without** the
`self-update` feature, so the editor can never replace itself with an upstream
release:

```sh
# Windows (PowerShell, from the repo root) -> %USERPROFILE%\.cargo\bin\fresh.exe
cargo install --locked --path crates/fresh-editor --target-dir target --no-default-features --features "plugins,runtime,embed-plugins,precompiled-plugins,tree-sitter,http,oxc"

# WSL (from /mnt/c/Users/Ori/Projects/fresh) -> ~/.cargo/bin/fresh
# A Linux-side target dir keeps the build off the slow /mnt/c filesystem.
cargo install --locked --path crates/fresh-editor --target-dir ~/.cache/fresh-fork-target --no-default-features --features "plugins,runtime,embed-plugins,precompiled-plugins,tree-sitter,http,oxc"
```

Run WSL commands from Windows with `wsl -e bash -lc '<command>'`. A cold
release build takes about 6 minutes; after a change, rebuild and reinstall on
both sides so the two installs stay the same version.

For the dev loop, `cargo check`, `cargo test` and `cargo nextest` work as
CONTRIBUTING.md describes; you don't need the release install to test a change.

## Syncing with upstream

```sh
git fetch upstream
git switch master
git merge upstream/master   # or rebase a feature branch onto it
```
