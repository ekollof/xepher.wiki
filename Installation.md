# Installation

## Requirements

### Runtime dependencies

| Library | Linux | macOS (Homebrew) | Notes |
|---------|-------|-----------------|-------|
| WeeChat ≥ 4.3 | ✅ package | ✅ `brew install weechat` | Required for headers and runtime |
| libstrophe | ✅ package | ✅ `brew install libstrophe` | XMPP protocol library |
| libxml2 | ✅ package | ✅ `brew install libxml2` | XML parsing |
| lmdb | ✅ package | ✅ `brew install lmdb` | Persistent MAM / caps cache |
| libsignal-protocol-c | ✅ package | ⚠️ build from source | OMEMO signal layer |
| libomemo-c | ✅ package | ⚠️ build from source | OMEMO encryption |
| gpgme | ✅ package | ✅ `brew install gpgme` | PGP encryption |
| libfmt | ✅ package | ✅ `brew install fmt` | String formatting |
| libcurl + OpenSSL | ✅ package | ✅ `brew install curl openssl` | HTTP file upload |

### Build dependencies

| Tool | Linux | macOS (Homebrew) | Notes |
|------|-------|-----------------|-------|
| g++ / clang++ | ✅ ≥ GCC 12 | ✅ `brew install llvm` or Xcode clang | C++23 required |
| bison | ✅ package | ✅ `brew install bison` | |
| flex | ✅ package | ✅ `brew install flex` | |
| git | ✅ | ✅ | for submodules |
| doctest | ✅ | ✅ | for `make test` (optional) |

---

## Supported platforms

| Platform | Status |
|----------|--------|
| Linux (Arch, Debian/Ubuntu, Fedora, openSUSE, Void, Alpine, Gentoo) | Fully supported; CI packages for Debian, Fedora, Arch, Void, Alpine |
| macOS (Apple Silicon + Intel, Homebrew) | Best-effort; see [macOS instructions](#macos-homebrew) below |
| FreeBSD | Best-effort; use `gmake` (vendored libdiff builds with `-j1`; CMake backend) |
| OpenBSD | Best-effort; use `gmake`; some libs may need ports |
| NetBSD | Best-effort; use `gmake`; some libs may need pkgsrc |

---

## Pre-built packages (recommended)

Binary packages are published on
[GitHub Releases](https://github.com/ekollof/xepher/releases) for each version
tag. Current release: **[v1.1.1](https://github.com/ekollof/xepher/releases/tag/v1.1.1)**.
Supported formats:

| Platform | File |
|----------|------|
| Debian / Ubuntu | `xepher_*_amd64.deb` |
| Fedora / RHEL | `xepher-*-fc*.x86_64.rpm` |
| Arch Linux | [AUR `xepher`](https://aur.archlinux.org/packages/xepher), or `xepher-*-x86_64.pkg.tar.zst` from Releases |
| Void Linux | `xepher-*_x86_64.xbps` |
| Alpine Linux | `xepher-*-r0.apk` |

> Avoid v0.8.0 Fedora RPM and Alpine APK — they were oversized due to a packaging
> bug fixed in v0.8.1.

Examples:

```sh
# Debian/Ubuntu
sudo dpkg -i xepher_*_amd64.deb

# Fedora
sudo dnf install ./xepher-*-*.x86_64.rpm

# Arch (release tarball; the AUR package below is the usual path)
sudo pacman -U xepher-*-x86_64.pkg.tar.zst
```

Restart WeeChat after installing. See [Loading the plugin](#loading-the-plugin-in-weechat).

---

## Arch Linux (AUR)

[`xepher`](https://aur.archlinux.org/packages/xepher) builds the current release
tag. [`xepher-git`](https://aur.archlinux.org/packages/xepher-git) builds
`master` and replaces `xepher`.

```sh
git clone https://aur.archlinux.org/xepher.git
cd xepher
makepkg -si
```

`yay -S xepher` and `paru -S xepher` work the same way. For a rolling build,
install `xepher-git` instead. The plugin lands in
`/usr/lib/weechat/plugins/xmpp.so`. Then load it as described in
[Loading the plugin](#loading-the-plugin-in-weechat).

---

## Nix

`flake.nix` in the repository builds the plugin with dependencies from
nixpkgs (`x86_64-linux` and `aarch64-linux`). WeeChat stays your normal
install; link the plugin into its plugin directory:

```sh
git clone https://github.com/ekollof/xepher.git
cd xepher
nix build
mkdir -p ~/.local/share/weechat/plugins
ln -sfn "$(nix path-info)"/lib/weechat/plugins/xmpp.so \
  ~/.local/share/weechat/plugins/xmpp.so
```

Repeat `nix build` and the `ln` after pulling. `icat.py` and
`feed_compose.py` are at `$(nix path-info)/share/weechat/python/`.

---

## Build from source (Linux)

```sh
git clone --depth 1 https://github.com/ekollof/xepher.git
cd xepher
make install-deps        # detects distro and installs packages (needs sudo)
git submodule update --init --recursive
make
make test                # 147 doctests (handler slices, StanzaView, …)
make install             # copies xmpp.so to ~/.local/share/weechat/plugins/
```

> **Never run `make install` as root.** The plugin must be installed into your
> user WeeChat directory.

On BSD, replace every `make` with `gmake`.

---

## macOS (Homebrew)

> **Note:** `libsignal-protocol-c` and `libomemo-c` are not available in
> Homebrew core and must be compiled from source before the plugin will build.

The build system auto-detects macOS: it sets `PKG_CONFIG_PATH` to the Homebrew
prefix, uses `-dynamiclib` instead of `-shared`, and uses plain `-g` instead of
`-gdwarf-4` for Apple clang compatibility. No extra flags are needed.

### Step 1 — Install Homebrew packages

Run the bundled script (it detects macOS automatically):

```sh
./install-deps.sh
```

Or install manually:

```sh
brew install llvm make bison flex libstrophe libxml2 lmdb gpgme fmt curl openssl weechat
```

### Step 2 — Build `libsignal-protocol-c` from source

```sh
git clone https://github.com/signalapp/libsignal-protocol-c
cd libsignal-protocol-c
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$(brew --prefix) .
make && make install
cd ..
```

### Step 3 — Build `libomemo-c` from source

```sh
git clone https://github.com/gkdr/libomemo-c
cd libomemo-c
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$(brew --prefix) .
make && make install
cd ..
```

### Step 4 — Build Xepher

```sh
git clone --depth 1 https://github.com/ekollof/xepher.git
cd xepher
git submodule update --init --recursive
make
make test
make install
```

### Compiler note

The system Apple clang (shipped with Xcode Command Line Tools) is supported.
For faster builds, Homebrew LLVM can be used explicitly:

```sh
CXX=$(brew --prefix llvm)/bin/clang++ make
```

### Debugger

The `make debug` target uses `lldb` with `DYLD_INSERT_LIBRARIES` on macOS
instead of `gdb` / `LD_PRELOAD`.

---

## Distro-specific notes

### Debian / Ubuntu

```sh
sudo apt-get install build-essential g++ git bison flex \
    libstrophe-dev libxml2-dev liblmdb-dev \
    libsignal-protocol-c-dev libgpgme-dev libfmt-dev \
    libcurl4-openssl-dev libssl-dev weechat weechat-dev
```

### Fedora / RHEL / Rocky

```sh
sudo dnf install gcc-c++ git bison flex \
    libstrophe-devel libxml2-devel lmdb-devel \
    libsignal-protocol-c-devel gpgme-devel fmt-devel \
    libcurl-devel openssl-devel weechat weechat-devel
```

### Arch Linux

The [AUR packages](#arch-linux-aur) above are the install path. To build this
checkout yourself:

```sh
sudo pacman -Sy --needed gcc git bison flex \
    libstrophe libxml2 lmdb libsignal-protocol-c \
    gpgme fmt curl openssl weechat
```

### FreeBSD

```sh
sudo pkg install gcc gmake git bison flex \
    libstrophe libxml2 lmdb libsignal-protocol-c \
    gpgme libfmt curl openssl weechat
gmake install-deps   # or install packages manually as above
gmake && gmake install
```

### OpenBSD

```sh
doas pkg_add gcc gmake git bison flex \
    libstrophe libxml lmdb gpgme curl weechat
# libsignal-protocol-c and libfmt may need to be built from source/ports
```

---

## WeeChat version compatibility

WeeChat **4.3 or newer** is required for building and running Xepher. Support
for older versions has been dropped. CMake checks the installed development
package through `pkg-config weechat` and rejects versions below 4.3.

Install development headers matching your WeeChat runtime. After a WeeChat
plugin API change, rebuild Xepher; WeeChat checks API compatibility when loading
the plugin. C++23 remains the minimum language standard.

---

## Loading the plugin in WeeChat

If WeeChat is not running yet, just start it — the plugin auto-loads from
`~/.local/share/weechat/plugins/`.

If WeeChat is already running and the plugin is not loaded yet:

```
/plugin load xmpp.so
```

After rebuilding and `make install` while WeeChat is already running:

```
/plugin reload xmpp
```

Reload is supported: it disconnects accounts, closes XMPP buffers, and
re-initialises from config. Reconnect your accounts afterward (or rely on
autoconnect).

> **Note:** `make install` replaces `xmpp.so` via temp+rename so a running
> WeeChat keeps the old mapped binary until reload. Do **not** overwrite the
> installed plugin with a plain `cp` while WeeChat is loaded (that can SIGBUS).

Verify it loaded:

```
/plugin list
```

You should see `xmpp` in the list.

---

## Updating

```sh
cd xepher
git pull
git submodule update --init --recursive
make && make install
```

Then in WeeChat:

```
/plugin reload xmpp
```

(Or restart WeeChat if you prefer.) Reconnect accounts after reload.
