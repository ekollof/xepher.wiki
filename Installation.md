# Installation

## Requirements

### Runtime dependencies

| Library | Notes |
|---------|-------|
| WeeChat ≥ 3.0 | Tested on 4.x; recommended ≥ 4.3 |
| libstrophe | XMPP protocol library |
| libxml2 | XML parsing |
| lmdb | Persistent MAM / caps cache |
| libomemo-c (libsignal-protocol-c) | OMEMO encryption |
| gpgme | PGP encryption |
| libfmt | String formatting |
| libcurl + OpenSSL | HTTP file upload |

### Build dependencies

| Tool | Version |
|------|---------|
| g++ | ≥ GCC 12 (C++23 required) |
| bison | any recent |
| flex | any recent |
| git | for submodules |
| doctest | for `make test` (optional) |

---

## Supported platforms

| Platform | Status |
|----------|--------|
| Linux (Arch, Debian/Ubuntu, Fedora, openSUSE, Void, Alpine, Gentoo) | Fully supported |
| FreeBSD | Best-effort; use `gmake` |
| OpenBSD | Best-effort; use `gmake`; some libs may need ports |
| NetBSD | Best-effort; use `gmake`; some libs may need pkgsrc |
| macOS | Not tested |

---

## Quick install (Linux)

```sh
git clone --depth 1 https://github.com/ekollof/weechat-xmpp-improved.git
cd weechat-xmpp-improved
make install-deps        # detects distro and installs packages (needs sudo)
git submodule update --init --recursive
make
make test                # optional — runs doctest suite
make install             # copies xmpp.so to ~/.local/share/weechat/plugins/
```

> **Never run `make install` as root.** The plugin must be installed into your
> user WeeChat directory.

On BSD, replace every `make` with `gmake`.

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

WeeChat 4.3.0 (May 2024) changed the internal base64 API. This fork defaults to
the new API (`>= 4.3.0`).

If you get a compilation error like `invalid conversion from 'int' to 'const char*'`
open `src/omemo.cpp` and change:

```cpp
#if 1  // Set to 0 for WeeChat < 4.3.0
```

to:

```cpp
#if 0  // WeeChat < 4.3.0
```

Then rebuild:

```sh
make clean && make
```

---

## Loading the plugin in WeeChat

If WeeChat is not running yet, just start it — the plugin auto-loads from
`~/.local/share/weechat/plugins/`.

If WeeChat is already running:

```
/plugin load xmpp.so
```

> **Important:** Plugin reload while WeeChat is running is not supported due to
> race conditions with timer hooks. If you rebuild the plugin, close and reopen
> WeeChat rather than using `/plugin reload xmpp`.

Verify it loaded:

```
/plugin list
```

You should see `xmpp` in the list.

---

## Updating

```sh
cd weechat-xmpp-improved
git pull
git submodule update --init --recursive
make clean && make && make install
```

Then restart WeeChat.
