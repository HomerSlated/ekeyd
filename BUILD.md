# Build and Packaging Notes for ekeyd

## Upstream source

```
https://github.com/BlameOmar/ekeyd
```

The repository is archived (read-only). The last upstream release is
**v1.1.4** (the `master` branch tip). Apply the patch in `patches/`
before building.

## Required patch

`patches/0001-fix-build-compatibility-with-modern-toolchains.patch`

Apply with:
```
patch -p1 < patches/0001-fix-build-compatibility-with-modern-toolchains.patch
```

The patch fixes three issues:
- **use-after-free** in `host/keydb.c` (caught by `-Werror=use-after-free`
  in GCC 12+)
- **LuaSocket 3.x incompatibility** in `host/control.lua` and
  `host/ekeydctl.in` — the global `socket` variable is no longer set
  implicitly by `require "socket"` in LuaSocket 3.x
- **`-f` flag for `ekeydctl`** — allows overriding the config file path
  at runtime

## Build dependencies

| Package              | Purpose                        |
|----------------------|-------------------------------|
| gcc / clang          | C compiler                     |
| make                 | Build system                   |
| lua 5.1              | Runtime (ekeyd embeds Lua)     |
| lua 5.1 dev headers  | For compilation                |
| lua5.1-socket        | Network/Unix socket support    |

**Important:** The daemon is written against the Lua 5.1 API. Lua 5.2+
introduces incompatible changes (`setfenv`, `loadstring`, `unpack`,
`math.mod` are all absent or changed). Build against Lua 5.1 only.

## Build

From the `host/` subdirectory:

```
make LUA_V=5.1 LUA_INC="-I/usr/include/lua5.1"
```

### Makefile variables

| Variable      | Default              | Description                        |
|---------------|----------------------|------------------------------------|
| `LUA_V`       | `5.1`                | Lua version suffix                 |
| `LUA_INC`     | `-I/usr/include/lua5.1` | Lua include path                |
| `PREFIX`      | `/usr`               | Install prefix for binaries        |
| `SYSCONFPREFIX` | `/etc/entropykey`  | Config and keyring directory       |
| `RUNTIMEPREFIX` | `/var/run`         | Runtime socket directory           |
| `MANPREFIX`   | `$(PREFIX)/share/man/man` | Man page directory           |
| `DESTDIR`     | (empty)              | Staging root for package builds    |

Example for a staged package build:

```
make install LUA_V=5.1 LUA_INC="-I/usr/include/lua5.1" DESTDIR="$pkgdir"
```

## Installed files

| Path                                    | Description               |
|-----------------------------------------|---------------------------|
| `/usr/sbin/ekeyd`                       | Main daemon               |
| `/usr/sbin/ekey-setkey`                 | Long-term key initialiser |
| `/usr/sbin/ekey-rekey`                  | Session re-key tool       |
| `/usr/sbin/ekeydctl`                    | Daemon control utility    |
| `/usr/sbin/egd-linux`                   | EGD client (Linux only)   |
| `/usr/share/man/man8/ekeyd.8.gz`        | Man page                  |
| `/usr/share/man/man8/ekey-setkey.8.gz`  | Man page                  |
| `/usr/share/man/man8/ekey-rekey.8.gz`   | Man page                  |
| `/usr/share/man/man8/ekeydctl.8.gz`     | Man page                  |
| `/usr/share/man/man8/egd-linux.8.gz`    | Man page                  |
| `/usr/share/man/man5/ekeyd.conf.5.gz`   | Config man page           |
| `/etc/entropykey/ekeyd.conf`            | Configuration file        |
| `/etc/entropykey/keyring`               | Long-term key store (600) |

## Service files (not installed by make install)

Install from the `dist/` directory in this packaging tree:

| Source                                       | Destination                           |
|----------------------------------------------|---------------------------------------|
| `dist/etc/sv/ekeyd/run`                      | `/etc/sv/ekeyd/run` (runit)           |
| `dist/lib/systemd/system/ekeyd.service`      | `/lib/systemd/system/ekeyd.service`   |
| `dist/etc/udev/rules.d/70-entropykey.rules`  | `/etc/udev/rules.d/`                  |
| `dist/etc/entropykey/ekeyd.conf.sample`      | `/etc/entropykey/ekeyd.conf.sample`   |

## Packaging notes

- The **keyring** (`/etc/entropykey/keyring`) contains device-specific
  secret key material. It must **not** be included in packages. It is
  created by the user via `ekey-setkey` after install.
- The config file should be installed as a sample
  (`ekeyd.conf.sample`) and not overwrite an existing `ekeyd.conf`
  on upgrade.
- `ekeyd` requires `CAP_SYS_ADMIN` (or root) to inject entropy via
  `RNDADDENTROPY`. Do not attempt to run it as an unprivileged user
  unless using EGD output mode.
- The device appears as a standard CDC-ACM serial device. No kernel
  module beyond `cdc_acm` is required.
- The `ekey-ulusbd` userland USB daemon is not built on Linux
  (`BUILD_ULUSBD=no` by default). It is only needed on BSDs without
  CDC-ACM support.
