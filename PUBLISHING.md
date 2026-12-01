# Publishing to npm

The [pi package gallery](https://pi.dev/packages) lists npm packages that carry the `pi-package` keyword, and `package.json` already has it. Once the package is published, anyone can install it with:

```sh
pi install npm:pi-nix-overlays
```

## Before the first publish

1. **npm account**: sign up at <https://www.npmjs.com/signup> and turn on two-factor auth.
2. **Name**: check that the name is free.

   ```sh
   npm view pi-nix-overlays --registry https://registry.npmjs.org/
   ```

   A `404` means it's free. If it's taken, rename it to `@<your-npm-user>/pi-nix-overlays` in `package.json` and add `--access public` to the first `npm publish`. Scoped packages are private by default.
3. **License**: `package.json` declares MIT. Add a matching `LICENSE` file at the repo root, since npm includes it automatically.
4. **Tarball**: check what will ship.

   ```sh
   npm pack --dry-run
   ```

   The list should contain only `package.json`, `README.md`, `LICENSE`, and `skills/**`. The `files` field in `package.json` controls this.

### Registry and network

All the commands here pass `--registry https://registry.npmjs.org/` explicitly. Without that flag, npm uses whatever registry your npm config points to, such as a company mirror, and a publish would go there. If your network blocks `registry.npmjs.org` (TLS handshake errors, timeouts), publish from an unrestricted network or [from GitHub Actions](#publish-from-github-actions).

## Publish manually

```sh
npm login   --registry https://registry.npmjs.org/
npm publish --registry https://registry.npmjs.org/   # scoped name: add --access public
```

Then verify:

```sh
npm view pi-nix-overlays --registry https://registry.npmjs.org/
pi install npm:pi-nix-overlays
```

The package should show up at <https://pi.dev/packages> once the gallery indexes it. The optional `pi.image` and `pi.video` fields in `package.json` add a preview there (see pi's `docs/packages.md`).

## Release a new version

```sh
npm version patch            # or minor / major: bumps package.json, commits, tags vX.Y.Z
git push --follow-tags
npm publish --registry https://registry.npmjs.org/
```

npm refuses to publish a version number twice, so bump the version for every release. Users installed as `npm:pi-nix-overlays` get the new version with `pi update --extensions`. Installs pinned to a version (`npm:pi-nix-overlays@0.1.0`) stay on that version.

Pi shows package changelogs only for packages that contain extensions, so this skill-only package doesn't need a `CHANGELOG.md`.

## Publish from GitHub Actions

With npm **trusted publishing** (OIDC), CI can publish without a stored token. npm only lets you set up a trusted publisher on a package that already exists, so do the first publish manually or with a token (below).

1. On npmjs.com, open the package's **Settings → Trusted publishing**, choose GitHub Actions, and enter:
   - owner `DuncanBeard`
   - repository `pi-nix-overlays`
   - workflow file `publish.yml`
2. Add `.github/workflows/publish.yml`:

   ```yaml
   name: publish
   on:
     push:
       tags: ["v*"]
   permissions:
     contents: read
     id-token: write        # required for trusted publishing
   jobs:
     publish:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: 24
             registry-url: https://registry.npmjs.org
         - run: npm install -g npm@latest   # trusted publishing needs npm >= 11.5.1
         - run: npm publish
   ```

3. Release with `npm version patch && git push --follow-tags`. The pushed tag triggers the publish.

**First publish from CI** (when you can't reach npm locally):
1. Create a granular access token on npmjs.com with publish rights.
2. Save it as the repo secret `NPM_TOKEN`.
3. Add this to the `npm publish` step:

   ```yaml
   env:
     NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
   ```

4. After that first publish, switch to trusted publishing, then delete the secret and the token.
