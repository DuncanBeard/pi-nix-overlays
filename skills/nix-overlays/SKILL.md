---
name: nix-overlays
description: Patch a package once with a Nix overlay so every consumer and transitive dependent picks it up. Use when patching, customising, or version-bumping a Nix package; responding to a CVE or advisory on Nix/NixOS systems, including "are we affected?"; or backing out a temporary overlay.
---

# Nix overlays

An overlay makes one definition the **single source of truth** for a package:

```nix
final: prev: {
  foo = prev.foo.overrideAttrs (old: {
    patches = (old.patches or [ ]) ++ [ ./001-fix.patch ];
  });
}
```

Every package set built with it (dev shell, CI, NixOS hosts, VM tests, container images) resolves `pkgs.foo` to the patched one, and every derivation depending on `foo` rebuilds against it. That **ripple** is the feature: one patch fixes the package and all its transitive dependents, with no fork to build or host.

Take the package you modify from `prev` (the set before this overlay); take dependencies from `final` (the set after all overlays). Referencing `final.foo` inside the definition of `foo` recurses forever.

## Steps

### 1. Scope

Classify the change; it decides how step 4 treats the ripple:

- **Security fix** (CVE, distrusted CA, vulnerable version): the ripple *is* the fix. Usually temporary until upstream nixpkgs ships it.
- **Customisation** (add a patch, remove a feature, flip a build flag): contain the ripple to what users run.

When asked "are we affected?", answer that before patching. Run against every output the repo builds (`nixosConfigurations.*`, `packages.*`, images, dev shells):

```sh
nix eval --raw .#nixosConfigurations.<host>.pkgs.<pkg>.version
# build-time closure: everything that builds or links against it
nix path-info -r --derivation .#nixosConfigurations.<host>.config.system.build.toplevel | grep -i <pkg>
# the chain from a system to the package
nix why-depends --derivation .#nixosConfigurations.<host>.config.system.build.toplevel .#nixosConfigurations.<host>.pkgs.<pkg>
```

Then hunt **vendored copies**, which the overlay cannot reach: libraries compiled into a binary from its own lockfile (`webpki-roots`, `openssl-sys` with `vendored`, bundled npm/pip deps), prebuilt binaries pulled with `fetchurl`, and container base images not built by Nix. Grep every `Cargo.lock`, `go.sum`, `package-lock.json`, and similar lockfile for the affected library.

Done when: every output is listed as affected or not, with the version or dependency chain that decides it, plus every vendored copy and the lockfile that owns it.

### 2. Write the override

Pick the lever:

- `prev.foo.override { ... }` changes the package's *function arguments*: feature flags, swapped dependencies (`prev.git.override { perlSupport = false; }`).
- `prev.foo.overrideAttrs (old: { ... })` changes the *derivation*: `patches`, `version` + `src`, `configureFlags`, `postInstall`.

Lay it out so each patch is numbered, named by purpose, and invisible to the rest of the repo:

```
nix/overlay.nix                       # final: prev: { foo = import ../third_party/foo { inherit (prev) foo; }; }
third_party/foo/default.nix           # { foo }: foo.overrideAttrs (old: { patches = (old.patches or [ ]) ++ [ ./001-<purpose>.patch ]; })
third_party/foo/001-<purpose>.patch
```

Cover every **variant** consumers use. Variants defined as `git.override …` on the final set (`gitMinimal`, `gitFull`) inherit your change; separate attributes don't. `openssl` is an alias for one versioned attribute, while some packages pin another directly (nginx takes `openssl_4_1`), so patch the versioned attributes and let the alias follow through `final`. Find each definition under the pinned source (`nix eval --raw .#nixosConfigurations.<host>.pkgs.path`) in `pkgs/by-name/*/<attr>/package.nix` or `pkgs/top-level/all-packages.nix`, and decide each variant deliberately. When you override a variant that already inherits your patches, skip any already in `old.patches` (compare `baseNameOf`) so none applies twice.

Gotchas:

- **Version bumps**: set `version` and `src` together; start `hash = lib.fakeHash`, build, paste the `got:` hash. Re-check that `old.patches` still apply to the new source.
- **Rust and Go builders** vendor dependencies in a separate fixed-output derivation, so a new `src` also needs a matching `cargoHash`/`vendorHash`, set through the builder's own override path.
- **NixOS modules can re-`override` a package** with their own arguments, replacing yours: `security.pki` overrides `cacert`'s `blacklist` this way. When a module option exists (`security.pki.caCertificateBlacklist`), set it too, and verify through the module's output.
- **`doCheck = false`** belongs only where your patch intentionally breaks upstream's test suite; replace that coverage with your own check in step 5.

Done when: `nix build .#<pkg>` succeeds and the output shows the change (`--version`, behaviour, or the patched file).

### 3. Wire every package set

An overlay reaches only package sets instantiated with it. Grep for every instantiation: `import nixpkgs`, `nixosSystem`, `nixpkgs.overlays`, devenv `overlays`, `runNixOSTest`, and separately built guest, installer, or kexec configurations. Wiring for each consumer: [references/consumers.md](references/consumers.md).

Done when: every instantiation applies the overlay, and `<pkg>.drvPath` evaluated through each one equals the patched drvPath for that system.

### 4. Control the blast radius

```sh
nix build --dry-run .#nixosConfigurations.<host>.config.system.build.toplevel
```

"will be built" lists everything the ripple pushed out of the binary cache.

- **Security fix**: expect a long list; it is the fix. Budget the build time and keep every entry.
- **Customisation**: when the list reaches toolchains (patched `git` → `gitMinimal` → hatch-vcs → python → llvm → rustc), pin the build-time variant back to unpatched `prev` with exactly the arguments nixpkgs uses, so its hash matches upstream and comes from cache:

  ```nix
  gitMinimal = prev.git.override {
    withManual = false; pythonSupport = false; perlSupport = false; # ...copied verbatim from nixpkgs
  };
  ```

Trace any surprising entry with `nix why-depends --derivation <output> <pkg>`.

Done when: every "will be built" entry traces to the patched package through a dependency chain, and, for a customisation, none is a build tool users never run.

### 5. Prove it

Write a check that goes **red** against `prev.<pkg>` and **green** against the overlay, and expose it under `checks` so `nix flake check` runs it. For system behaviour use a NixOS VM test (`pkgs.testers.runNixOSTest`): assert the binary on the VM's `PATH` is the overlaid store path, assert the fixed or removed behaviour, and assert the normal path still works. Patterns: [references/consumers.md](references/consumers.md).

Done when: `nix flake check` passes, and the check fails when pointed at `prev.<pkg>`.

### 6. Schedule the backout (temporary fixes only)

A security workaround is debt until upstream ships the fix. Add a dated **backout reminder** to the repo's `AGENTS.md` so a future session removes it once fixed nixpkgs lands. Template and required fields: [references/backout-reminder.md](references/backout-reminder.md).

Done when: the reminder carries every field the template requires. Commit; the fleet deploys from the pin as usual.

## Backing out

When a backout reminder in `AGENTS.md` comes due, or the user asks:

1. Run its check. If upstream lacks the fix, move the date forward by the recheck interval and stop.
2. Bump the `nixpkgs` pin to a revision containing the fix (`nix flake update nixpkgs`, or the repo's pinning tool).
3. Delete the overlay entry, `third_party/<pkg>/`, every import and doc the reminder lists. Keep what it says to keep.
4. Run the reminder's verification against the built outputs: the fix must now come from upstream.
5. Delete the reminder section.

Done when: the verification passes, no workaround code remains, and the reminder is gone.
