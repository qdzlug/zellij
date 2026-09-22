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

Zellij pins its toolchain in `rust-toolchain.toml` (currently 1.95.0) and
`Cargo.toml` sets `rust-version = "1.95"`, so an older compiler is refused
outright:

```
error: rustc 1.93.0 is not supported by the following packages:
  zellij@0.46.0 requires rustc 1.95
```

Note that OmniOS/OpenIndiana ship their own Rust in `/opt/ooce/bin`, which
normally comes *before* `~/.cargo/bin` on `PATH` for non-login shells.  If you
installed a newer toolchain with rustup, make sure it actually wins:

```sh
which -a cargo          # /opt/ooce/bin/cargo may shadow ~/.cargo/bin/cargo
PATH="$HOME/.cargo/bin:$PATH" cargo build --release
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

### Source change required: zero-length reads on the PTY master

illumos PTYs are STREAMS devices, and the `ptm` driver delivers **zero-length
messages** on the master side — notably while the freshly forked child is
closing the extra slave fd it used to acquire its controlling terminal.  A
`read()` returning 0 on the master therefore does **not** mean EOF, unlike on
Linux.

Upstream treats the first `Ok(0)` as EOF (`terminal_bytes.rs`), which on
illumos unwinds like this:

1. `read(master)` returns 0 while the pane's shell is still `exec`ing.
2. `TerminalBytes::listen()` breaks out of its loop and the task ends.
3. Dropping the task drops `RawFdAsyncReader`, whose `File` owns the master fd,
   so the master is **closed**.
4. Closing the master hangs up the slave, so the shell is killed by `SIGHUP`
   immediately after `execve()`.
5. The tab now has no panes, the session ends, and the client prints
   `Bye from Zellij!` about three seconds after startup.

The symptom is a session that appears to start — plugins load, `Loading
status-bar...` is drawn — and then exits on its own with no error shown to the
user.  `truss -f` shows it plainly:

```
13556:  execvex("/usr/bin/bash", ...)  argc = 1
13556:      Received signal #1, SIGHUP [default]
13554/8: ioctl(29, TIOCSWINSZ, ...)     Err#9 EBADF   <- master already closed
```

The fix, in `RawFdAsyncReader::read` in:

```
zellij-server/src/os_input_output_unix.rs
```

is to swallow a bounded number of consecutive zero-length reads on illumos
(clearing the `AsyncFd` readiness each time so we wait for a fresh event rather
than spinning) instead of reporting EOF.  Panes whose process has genuinely
exited are still torn down by the child reaper (`handle_command_exit` ->
`quit_cb`), which is what actually drives pane lifetime — the EOF path is not
needed for that.

These are the **only two source changes** needed relative to the upstream
codebase.

## Running

```sh
./target/release/zellij
```

If you see `TERM` or colour-related issues, ensure your terminal emulator
reports a `$TERM` value that illumos's terminfo database knows about (e.g.
`xterm-256color`).
