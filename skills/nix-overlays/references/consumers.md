# Wiring an overlay into consumers

Each consumer references `pkgs.<pkg>` and nothing more; none of them knows about the patch. Worked example of all of these with a patched git: <https://github.com/ghuntley/nix-demo>.

## Flake

Export the overlay and build every package set with it:

```nix
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { self, nixpkgs }:
    let
      forAllSystems = f: nixpkgs.lib.genAttrs [ "x86_64-linux" "aarch64-linux" ] (system:
        f (import nixpkgs { inherit system; overlays = [ self.overlays.default ]; }));
    in {
      overlays.default = import ./nix/overlay.nix;   # other flakes can consume this

      packages = forAllSystems (pkgs: {
        inherit (pkgs) foo;
        default = pkgs.foo;
        dockerImage = import ./nix/docker.nix { inherit pkgs; };
      });

      checks = forAllSystems (pkgs: {
        foo-patched = import ./nix/tests/foo.nix { inherit pkgs; };
      });
    };
}
```

## NixOS hosts

Put the overlay in one shared module and import it from every system: hosts, guest images, installers, kexec images.

```nix
{ nixpkgs.overlays = [ (import ./nix/overlay.nix) ]; }
```

A configuration built from its own `nixpkgs.lib.nixosSystem` call without that module still runs stock packages.

## devenv

```nix
# devenv.nix
{ pkgs, ... }: {
  overlays = [ (import ./nix/overlay.nix) ];
  packages = [ pkgs.foo ];
  enterTest = ''
    foo --version | grep "${pkgs.foo.version}"
    # assert the patched behaviour here; `devenv test` runs it
  '';
}
```

## NixOS VM test

`runNixOSTest` hands every node the read-only package set it was called on, so nodes cannot set `nixpkgs.overlays` ("nixpkgs.overlays is set to read-only"). Call it on a `pkgs` that already has the overlay (the flake's `forAllSystems` above does).

```nix
{ pkgs }:
pkgs.testers.runNixOSTest {
  name = "foo-patched";
  nodes.machine = { pkgs, ... }: { environment.systemPackages = [ pkgs.foo ]; };
  testScript = ''
    machine.wait_for_unit("multi-user.target")

    # prove the VM runs the overlaid package, not stock
    assert machine.succeed("readlink -f $(command -v foo)").strip().startswith("${pkgs.foo}")

    with subtest("normal path still works"):
        machine.succeed("foo <ordinary use>")

    with subtest("patched behaviour holds"):
        out = machine.fail("foo <the removed or fixed behaviour> 2>&1")
        assert "<expected refusal>" in out, out
  '';
}
```

Nodes can sit on separate `virtualisation.vlans`, so one test can boot several machines and assert firewall and network behaviour between them. Run with `nix build .#checks.x86_64-linux.foo-patched -L`; requires Linux with KVM. A passing result is cached until an input changes.

## Container image

No Dockerfile or base image: the image holds exactly the closure of what you list.

```nix
{ pkgs }:
pkgs.dockerTools.buildLayeredImage {
  name = "foo";
  tag = "latest";
  contents = with pkgs; [ foo cacert ];
  config = {
    Entrypoint = [ "${pkgs.foo}/bin/foo" ];
    Env = [ "SSL_CERT_FILE=${pkgs.cacert}/etc/ssl/certs/ca-bundle.crt" ];
  };
}
```

`nix build .#dockerImage && docker load < result`.
