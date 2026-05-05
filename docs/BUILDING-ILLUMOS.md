# Building Zellij on illumos

This document covers building Zellij natively on illumos (tested on OmniOS /
OpenIndiana, SunOS 5.11, `x86_64-unknown-illumos`).

## Prerequisites

### Rust toolchain

Install Rust via rustup, then add the required targets:

```sh
rustup target add x86_64-unknown-illumos
rustup target add wasm32-wasip1
```

### System packages

You need a C compiler and standard build tools.  On OmniOS:

```sh
pkg install build-essential
```

On OpenIndiana:

```sh
pkg install gcc developer/build/gnu-make
```

curl and OpenSSL development headers are also required (for the `isahc` /
`curl-sys` dependencies).  These are usually present by default; if not:

```sh
pkg install library/security/openssl   # OpenIndiana
pkg install developer/library/libssl   # OmniOS
```

## Building

### 1. Build the WASM plugins

The default plugins are compiled to WebAssembly and embedded into the binary at
build time.  They must be built first:

```sh
cargo build --target wasm32-wasip1 \
  -p compact-bar \
  -p status-bar \
  -p tab-bar \
  -p strider \
  -p session-manager \
  -p configuration \
  -p plugin-manager \
  -p about \
  -p share \
  -p multiple-select \
  -p layout-manager \
  -p link
```

### 2. Build the Zellij binary

```sh
cargo build --release
```

The resulting binary is at `target/release/zellij`.

### Quick build (no embedded plugins)

If you only want to verify the code compiles, or you intend to supply plugins
separately at runtime, you can skip the WASM step:

```sh
cargo build --no-default-features --features disable_automatic_asset_installation
```

## Platform notes

### What works out of the box

| Component | Backend on illumos | Notes |
|---|---|---|
| Async I/O (tokio / mio) | epoll | illumos has native epoll since ~2013 |
| Waker | eventfd | illumos has native eventfd |
| PTY (`openpty`) | POSIX PTY + STREAMS | provided by libc's solarish compat layer |
| Filesystem events (notify) | poll watcher | inotify/kqueue not available; polling used |
| Signals | POSIX signals | standard; works as-is |

### Source change required: `login_tty(3)`

illumos does not provide `login_tty(3)` (a BSD/glibc extension).  The
equivalent behaviour — `setsid(2)` + `ioctl(TIOCSCTTY)` + `dup2(2)` — is
implemented inline under `#[cfg(target_os = "illumos")]` in:

```
zellij-server/src/os_input_output_unix.rs
```

`TIOCSCTTY` (value `0x7484`, from `<sys/tty.h>`) is exported by the Rust
`libc` crate for illumos targets.

This is the **only source change** needed relative to the upstream codebase.

## Running

```sh
./target/release/zellij
```

If you see `TERM` or colour-related issues, ensure your terminal emulator
reports a `$TERM` value that illumos's terminfo database knows about (e.g.
`xterm-256color`).
