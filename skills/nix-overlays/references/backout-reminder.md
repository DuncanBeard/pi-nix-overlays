# Backout reminder

A dated section in the repo's `AGENTS.md` that tells a future session when and how to remove a temporary overlay. The future agent has none of today's context, so the reminder must be executable on its own.

## Required fields

- **Start date** in the heading.
- **Upstream fix to watch for**: a nixpkgs commit (with the channel it must reach), or a package version in a channel. If the upstream PR isn't merged yet, name the PR and say to find its merge or backport commit.
- **Check command** that answers yes or no.
- **Recheck interval** for a "no".
- **Every file to delete and every import site** of the workaround. Step 3's wiring list is the source: guest images, kexec modules, and other separately built systems each import it.
- **Docs to remove** that mention the workaround.
- **Verification** after backout: the built outputs still carry the fix, now from upstream.
- **What to keep**: changes made alongside that are not part of the workaround (dependency bumps, hardening defaults).
- **Self-delete**: remove the section once done.

## Check commands

Commit reached the channel (run the second command inside a nixpkgs checkout, after fetching):

```sh
rev=$(nix eval --raw --refresh --impure --expr '(builtins.getFlake "github:NixOS/nixpkgs/<channel>").rev')
git merge-base --is-ancestor <fix-sha> "$rev" && echo fixed
```

Version reached the channel:

```sh
nix eval --raw --refresh github:NixOS/nixpkgs/<channel>#<pkg>.version
```

## Template

```markdown
## Temporary reminder: <workaround> (from <YYYY-MM-DD>)

On or after <YYYY-MM-DD>, check whether the `<channel>` channel contains nixpkgs
commit `<sha>` (<what it fixes>), e.g.
`nix eval --raw --refresh --impure --expr '(builtins.getFlake "github:NixOS/nixpkgs/<channel>").rev'`
then `git merge-base --is-ancestor`. If it does not, check again <N> days later.
Once it does, back out the workaround: update the `nixpkgs` pin to include it,
delete <overlay files> and their imports in <every import site>, and remove
<doc references>. Then verify that <built outputs> still <carry the fix>, and
delete this section. Keep <unrelated changes>; they are not part of the workaround.
```

## Real example

From a fleet-wide distrust of compromised eMudhra CA roots ([ghuntley.com/patch](https://ghuntley.com/patch/)):

```markdown
## Temporary reminder: eMudhra root blacklist (from 2026-10-22)

On or after 2026-10-22, check whether the `nixos-26.05` channel contains nixpkgs
commit `7816d39` (the backported `security/ca.nix` distrust of the eMudhra roots), e.g.
`nix eval --raw --refresh --impure --expr '(builtins.getFlake "github:NixOS/nixpkgs/nixos-26.05").rev'`
then `git merge-base --is-ancestor`. If it does not, check again two days later.
Once it does, back out the fleet-wide workaround: update the `nixpkgs` pin to include
it, delete `nix/domains/system/public-trust.nix` (contract `fleet-distrust-emudhra-roots`)
and its imports in `nix/domains/system/catalog.nix`,
`nix/domains/artifacts/guest/configuration.nix` and the `host-kexec` modules in
`flake.nix`, and remove the eMudhra paragraph from
`marshall/priv/hldd/12-configuration.md`. Then verify that the built host and guest
bundles still lack the four roots, and delete this section. Keep Marshall's
system-store TLS defaults (`runtime-postgres-system-trust`, `mail-smtp-system-trust`)
and the `rustls-webpki` update; they are not part of the workaround.
```
