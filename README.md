# callstack

A small proof of concept for **deadlock detection with callstack printout**:
a mutex wrapper that notices when it cannot be acquired within a timeout, and
then prints the callstack of whichever thread is holding it — so you can see
*exactly where* the lock is stuck instead of guessing.

The demo spawns two threads that race on one mutex until one of them deadlocks;
the loser then reports the winner's backtrace, once per second, forever.

## Status and platform support

* Proof of concept, not a production library.
* Linux with glibc (`backtrace()` / `execinfo.h`, `pthread_kill`, `SIGUSR2`).
* x86 / x86-64 only — extracting the instruction pointer from the signal
  context (`GetPCFromUContext`) is `#error` on any other architecture.
* Builds with plain `g++` (no external dependencies beyond pthread and librt).

## How it works

The pieces:

| File | Role |
|---|---|
| `main.cpp` | Demo: two threads race on one `CMutex` |
| `CMutex.h` / `CMutex.cpp` | `pthread_mutex_t` wrapper that tracks its owner and detects lock timeouts |
| `callstack.h` / `callstack.cpp` | Callstack capture machinery (self and remote, via signals) |
| `CLockGuard.h` | Tiny RAII lock guard |
| `ILockable.h` | `lock()` / `unlock()` interface implemented by the mutex classes |

### Detection: `CMutex::timedlock()`

`CMutex::timedlock(relative)` spins on `trylock()` until the requested
relative timeout has elapsed (measured with `CLOCK_MONOTONIC`). If the lock is
still unavailable, it reports:

```
Failed to lock in <waiting thread> locked by <owner thread>
```

and calls `print_backtrace(m_owner)` — the callstack of the thread that owns
the mutex. `m_owner` is recorded by whoever successfully acquires the mutex.

### Capture: two paths in `GetCallstack()`

1. **Self** — if the thread you ask about is the calling thread, it just calls
   `backtrace()` directly. Cheap and exact.
2. **Remote** — otherwise it performs a signal handshake:
   * the calling thread installs a `SIGUSR2` handler, records who it wants a
     stack for, then blocks in `sigsuspend()`;
   * it `pthread_kill()`s the target thread with `SIGUSR2`;
   * the target thread's signal handler runs `backtrace()` on *its own* stack,
     writes the frames into the caller's buffer, and `pthread_kill()`s the
     caller back;
   * the caller wakes from `sigsuspend()` holding the target's callstack.

`print_backtrace()` then resolves the addresses with `backtrace_symbols()`.
Symbol names only come out resolved for code built with `-rdynamic` (the
Makefile does this) — libc frames will always show as raw offsets.

## Build and run

```sh
make          # g++ -Wall -g -rdynamic ... -pthread -lrt
./callstack
```

The demo runs forever by design; stop it with `Ctrl-C`.

### What the demo does

Two identical threads (`thread1`, `thread2`) each loop: acquire the mutex,
unlock it, repeat — but once the loop counter passes 500, a thread acquires the
mutex and **never unlocks it again**. From that moment:

* the holder is stuck in a self-deadlock (a non-recursive mutex locked twice by
  the same thread) and reports `Failed to lock in <self> locked by <self>`;
* the other thread can never acquire the mutex and reports
  `Failed to lock in <victim> locked by <holder>`, printing the **holder's
  callstack** every second via the signal handshake.

A representative excerpt:

```
Failed to lock in 139593693263552 locked by 139593684870848
Backtrace for 139593684870848
_callstack_signal_handler, self: 139593684870848, target: 139593684870848, caller: 139593693263552
./callstack(+0x2830) [0x...]                       <- signal handler frame
/lib/x86_64-linux-gnu/libc.so.6(+0x45360) [...]     <- signal trampoline frame(s)
./callstack(_ZN6CMutex9timedlockERK8timespec+0x5e)  <- where the holder is stuck
./callstack(_Z7thread2Pv+0x8d)
/lib/x86_64-linux-gnu/libc.so.6(+0x9c8a4)           <- thread start machinery
```

Reading it: the bottom frames are the thread's start routine, then
`CMutex::timedlock` — i.e. the holder's stack shows exactly the lock operation
it is blocked (or spinning) in. The first one or two frames of a *remote*
backtrace are the signal-delivery machinery itself and can be ignored.
(The two threads print interleaved output; lines from different threads can
share a line — cosmetic only.)

## What this is *not*

Being honest about the limits of the approach:

* **It is not a true deadlock detector.** It detects "this mutex was not
  available within my timeout" and tells you who holds *this* mutex. It has no
  wait-for graph, so it cannot find cycles across several locks (classic
  A-locks-B / B-locks-A deadlock) on its own.
* **`m_owner` tracking is racy by design.** The owner is recorded on
  successful acquisition; between a timeout and the report, the lock may have
  changed hands, so the named owner can be momentarily stale.
* **Signal-based capture is best-effort.** The signal handler does
  non-async-signal-safe work (`iostream`, `backtrace_symbols` → `malloc`). If
  a signal lands while the target thread is inside `malloc`, the process can
  deadlock. Fine for a PoC; do not ship this in production.
* **`GetCallstack()` has one global set of state variables**, so concurrent
  callers race. The demo only ever has one detector at a time.
* The NULL-frame search in the signal handler (inherited from OpenLieroX) does
  not trigger on modern glibc/x86-64 — signal trampoline frames come back as
  real addresses, not NULL — so remote backtraces keep their signal frames.

## Provenance and license

The guts of the callstack capture (`callstack.cpp`) are based on
`Debug_GetCallstack.cpp` from [OpenLieroX](https://github.com/openlierox/openlierox)
by Albert Zeyer (2012), which is **LGPL** code. The mutex wrapper, lock guard
and demo are original to this repository. The repository as a whole is
licensed under the GNU Lesser General Public License v3 (see `LICENSE`).
