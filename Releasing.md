# Releasing

This page documents how to cut a release of Xepher, build distribution
packages, and publish them to GitHub.

---

## Version scheme

Xepher uses **semantic versioning** (MAJOR.MINOR.PATCH):

| Bump | When |
|------|------|
| `PATCH` | Bug fixes, performance improvements, no new user-visible features |
| `MINOR` | New user-visible features or significant behaviour changes |
| `MAJOR` | Breaking changes or major architectural rewrites |

---

## Release checklist

1. Ensure all commits are pushed and `make` passes all 15 unit tests.
2. Bump the version in the three packaging files (all must match):
   - `packaging/arch/PKGBUILD` → `pkgver=X.Y.Z`
   - `packaging/rpm/weechat-xmpp.spec` → `Version: X.Y.Z` + new `%changelog` entry
   - `packaging/debian/changelog` → new stanza at the top
3. Commit the bump:
   ```sh
   git add packaging/arch/PKGBUILD packaging/rpm/weechat-xmpp.spec packaging/debian/changelog
   git commit -m "chore: bump packaging to vX.Y.Z"
   ```
4. Tag the release:
   ```sh
   git tag -a vX.Y.Z -m "vX.Y.Z — <one-line summary>"
   ```
5. Push commits and tag:
   ```sh
   git push && git push origin vX.Y.Z
   ```
6. Build packages (see below).
7. Create the GitHub release and attach binaries (see below).

---

## Building packages

Use `packaging/distrobox-build.sh`. It spins up isolated distrobox/Docker
containers for each target distro, builds, then tears them down.

**Prerequisites:** `distrobox` + `docker` or `podman` installed and accessible
to the current user.

```sh
# Build all five formats
bash packaging/distrobox-build.sh X.Y.Z

# Build a single format
bash packaging/distrobox-build.sh X.Y.Z --debian
bash packaging/distrobox-build.sh X.Y.Z --fedora
bash packaging/distrobox-build.sh X.Y.Z --arch
bash packaging/distrobox-build.sh X.Y.Z --alpine
bash packaging/distrobox-build.sh X.Y.Z --void
```

Output is written to `packaging/build/`. The five formats produced are:

| Format | File pattern |
|--------|-------------|
| Debian/Ubuntu | `xepher_X.Y.Z-1_amd64.deb` (+ `xepher-dbgsym_…`) |
| Fedora RPM | `xepher-X.Y.Z-1.fcNN.x86_64.rpm` |
| Arch Linux | `xepher-X.Y.Z-1-x86_64.pkg.tar.zst` (+ `-debug-…`) |
| Void Linux | `xepher-X.Y.Z_1.x86_64.xbps` |
| Alpine | `xepher-X.Y.Z-r0.apk` |

> **Note:** Alpine and Void builds run via `docker run` (not distrobox) and
> execute as root inside the container — this is handled automatically by the
> script.

---

## Creating the GitHub release

Once packages are built, create the release and upload all binaries in one
command:

```sh
gh release create vX.Y.Z \
  --title "vX.Y.Z — <summary>" \
  --notes "$(cat <<'EOF'
## Changes

### Features / fixes
- ...

## Packages

| Platform | File |
|----------|------|
| Debian/Ubuntu | `xepher_X.Y.Z-1_amd64.deb` |
| Fedora | `xepher-X.Y.Z-1.fcNN.x86_64.rpm` |
| Arch Linux | `xepher-X.Y.Z-1-x86_64.pkg.tar.zst` |
| Void Linux | `xepher-X.Y.Z_1.x86_64.xbps` |
| Alpine | `xepher-X.Y.Z-r0.apk` |
EOF
)" \
  --target master \
  packaging/build/xepher_X.Y.Z-1_amd64.deb \
  packaging/build/xepher-dbgsym_X.Y.Z-1_amd64.deb \
  packaging/build/xepher-X.Y.Z-1.fcNN.x86_64.rpm \
  packaging/build/xepher-X.Y.Z-1-x86_64.pkg.tar.zst \
  packaging/build/xepher-debug-X.Y.Z-1-x86_64.pkg.tar.zst \
  packaging/build/xepher-X.Y.Z_1.x86_64.xbps \
  packaging/build/xepher-X.Y.Z-r0.apk
```

---

## Branch protection

`master` is protected on GitHub — force pushes and branch deletion are blocked.
Direct pushes from the maintainer are still allowed (no required PR reviews).

To inspect or update the protection rules:

```sh
# View current rules
gh api repos/ekollof/xepher/branches/master/protection

# Disable force pushes + deletion (current settings)
gh api repos/ekollof/xepher/branches/master/protection \
  --method PUT \
  --field "required_status_checks=null" \
  --field "enforce_admins=false" \
  --field "required_pull_request_reviews=null" \
  --field "restrictions=null" \
  --field "allow_force_pushes=false" \
  --field "allow_deletions=false"
```
