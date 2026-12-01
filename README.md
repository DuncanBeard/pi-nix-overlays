# pi-nix-overlays

A [pi](https://pi.dev) skill for fixing software with Nix overlays: patch a package once, and every dev shell, CI job, NixOS host, VM test, and container image, plus every transitive dependent, picks it up.

Based on Geoffrey Huntley's [the world hasn't figured out yet that you can literally just fix everything with a Nix overlay](https://ghuntley.com/nix/), [patch the planet](https://ghuntley.com/patch/), and the [nix-demo](https://github.com/ghuntley/nix-demo) repo.

## What the skill does

1. **Scope**: classify the change as a security fix or a customisation, and answer "are we affected?" across every output, including vendored copies the overlay can't reach.
2. **Write the override** with `override` or `overrideAttrs`, with patches under `third_party/<pkg>/`.
3. **Wire every package set**: flake, NixOS hosts and guests, devenv, VM tests.
4. **Control the blast radius**: accept the rebuild for security fixes, and pin build-time variants for customisations.
5. **Prove it** with a red/green check, usually a `runNixOSTest` VM test.
6. **Schedule the backout**: a dated `AGENTS.md` reminder so a later session removes the workaround once upstream nixpkgs ships the fix.

## Install

```sh
pi install git:github.com/DuncanBeard/pi-nix-overlays
# or, from a local checkout
pi install ./pi-nix-overlays
```

Pi loads it automatically when a task matches. To force it, run `/skill:nix-overlays <request>`.

## Layout

```
skills/nix-overlays/
├── SKILL.md                       # the six steps + backing out
└── references/
    ├── consumers.md               # flake, NixOS, devenv, VM test, docker wiring
    └── backout-reminder.md        # AGENTS.md reminder template + real example
```

## Publishing

To release to npm so the package appears in the [pi package gallery](https://pi.dev/packages), see [PUBLISHING.md](PUBLISHING.md).
