# AGENTS.md

## Project Overview

`nixos-config` is a multi-host Nix Flake repository managing macOS (`nix-darwin`), NixOS (`aarch64-linux`), Home Manager, and minimal NixOS installer ISO configurations using **Snowfall Lib** (`snowfall-lib` `v3.0.3`, namespace `custom`).

- **Core Stack:** Nix Flakes (`nixpkgs` `nixos-24.05`, `nixpkgs-unstable`), `home-manager` (`release-24.05`), `nix-darwin`, `disko`, `nixos-anywhere`, `nixos-generators`, `snowfall-lib` (`v3.0.3`)
- **Targets:** macOS host `mars` (`aarch64-darwin`) with Home Manager config `alex@mars`; NixOS hosts `deimos` and `phobos` (`aarch64-linux`); minimal installer ISOs (`aarch64-install-iso`, `x86_64-install-iso`)
- **Dev Environment:** Snowfall dev shells (`shells/default`, `shells/nix`) with `direnv` (`.envrc`)
- **CI/CD & Maintenance:** GitHub Actions (`.github/workflows/ci.yml`, `.github/workflows/flake.yml`), Dependabot (`.github/dependabot.yml`), `.github/CODEOWNERS`, and `.github/stale.yml`

## Repository Structure

- `flake.nix`, `flake.lock` — Snowfall Lib flake entrypoint (`namespace = "custom"`, `allowUnfree = true`, global NixOS/Darwin module wiring)
- `lib/module/default.nix` — Custom Nix helper library (`mkOpt`, `mkBoolOpt`, `enabled`, `disabled`) exposed via `lib.custom`
- `modules/darwin/` — Custom `nix-darwin` modules (`nix`, `system/defaults`, `system/fonts`, `tools/homebrew`)
- `modules/home/` — Custom Home Manager modules grouped under `development/`, `fonts/`, `programs/`, `security/`, and `shells/`
- `systems/aarch64-darwin/mars/` — macOS system configuration (`nix-darwin`, Homebrew brews/casks/taps, networking, user `alex`)
- `systems/aarch64-linux/{deimos,phobos}/` — NixOS host configurations with `hardware-configuration.nix` and `disko` `disks.nix`
- `systems/{aarch64,x86_64}-install-iso/minimal/` — Minimal NixOS installation ISO configurations
- `homes/aarch64-darwin/alex@mars/` — Home Manager configuration enabling `custom.*` modules for `alex@mars`
- `packages/dotfiles-bin/` — Custom utility scripts (`bin/git-sync`, `bin/git-update`, `bin/nix-build`, `bin/sync-forks`)
- `shells/default/` — Minimal shell (`git`, `gnupg`, `openssh`, `sops`)
- `shells/nix/` — Full Nix tooling shell (`alejandra`, `deadnix`, `statix`, `vulnix`, `deploy-rs`, `home-manager`, `nixos-anywhere`, `age`, `sops`, `ssh-to-age`)
- `.github/workflows/ci.yml` — Runs `nix flake check --show-trace --accept-flake-config` on PRs and pushes to `main`
- `.github/workflows/flake.yml` — Weekly scheduled PR to update `flake.lock`
- `.github/dependabot.yml` — Weekly `github-actions` updates with 7-day cooldown, PR limit 3, and minor/patch grouping
- `.editorconfig`, `.envrc`, `.gitignore` — Formatting rules (2-space indent, LF, UTF-8), `use flake`, and ignored build/env artifacts

## Build, Run & Verification Commands

### Flake Check & Updates

```sh
nix flake check --show-trace --accept-flake-config # CI check enforced by .github/workflows/ci.yml
nix flake update                                   # Update flake.lock inputs
nix store gc                                       # Garbage collect Nix store
```

### Dev Shells & Nix Linting / Formatting

```sh
nix develop              # Enter default dev shell (git, gnupg, openssh, sops)
nix develop .#nix        # Enter Nix tooling shell (alejandra, deadnix, statix, vulnix, home-manager, nixos-anywhere)
alejandra --check .      # Verify Nix formatting (inside nix develop .#nix)
alejandra .              # Format Nix files (inside nix develop .#nix)
deadnix                  # Scan for unused Nix bindings (inside nix develop .#nix)
statix check             # Static lint checks for Nix files (inside nix develop .#nix)
```

### System & Home Manager Builds

```sh
nix build .#darwinConfigurations.mars.system                       # Build macOS darwin system
./result/sw/bin/darwin-rebuild switch --flake .                    # Apply nix-darwin configuration on macOS
home-manager build --flake .#alex@mars                             # Build Home Manager generation
home-manager switch --flake .#alex@mars                            # Apply Home Manager configuration
nix build .#nixosConfigurations.deimos.config.system.build.toplevel # Build NixOS host (deimos or phobos)
```

## Conventions & Important Details

- **Snowfall Lib conventions & namespace:** Files under `lib/`, `modules/{darwin,home}/`, `systems/<target>/<host>/`, `homes/<arch>/<user>@<host>/`, `packages/`, and `shells/` are auto-discovered by `snowfall-lib`. Define custom options under `options.${namespace}.*` (`custom.*`) and import helpers via `with lib.${namespace};` (`mkBoolOpt`, `enabled`, `disabled`).
- **Nix flake visibility & lockfile:** Flakes only evaluate Git-tracked files; newly created files are invisible to `nix flake check` and `nix build` until staged. Never hand-edit `flake.lock`; update it with `nix flake update`.
- **Out-of-store symlinks:** Some Home Manager modules (e.g. `modules/home/programs/git/default.nix`) use `config.lib.file.mkOutOfStoreSymlink` for local dotfiles; keep relative paths valid when moving or renaming config files.
- **Formatting:** Follow `.editorconfig` (UTF-8, LF, final newline, trimmed trailing whitespace, 2-space indentation for `.nix`, `.md`, `.toml`, `.yml`/`.yaml`).
- **GitHub Actions hardening:** All third-party actions in `.github/workflows/` are pinned to 40-character commit SHAs with explicit minimal `permissions:`. Maintain SHA pinning when adding or updating actions.
- **Ignored artifacts:** `.gitignore` ignores `.direnv` and `result`. Do not commit build symlinks or local direnv caches.
- **Commit style:** Use concise, single-line English Conventional Commits (`feat(hm): ...`, `feat(darwin): ...`, `feat(dev): ...`, `ci(security): ...`, `chore(dependabot): ...`).

## Agent Guidelines

- Keep changes minimal, idiomatic to Snowfall Lib, and scoped to the requested host, module, or workflow.
- After Nix changes, run `nix flake check --show-trace --accept-flake-config` (and `alejandra --check .`, `deadnix`, `statix check` when the `nix` dev shell is available).
- Never manually edit `flake.lock` or mutate Git state unless explicitly requested.
- Update this `AGENTS.md` whenever hosts, flake inputs, shells, verification commands, or CI workflows change.
