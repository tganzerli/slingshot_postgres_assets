## 0.3.0

**Upgrade together with `slingshot_postgres` 0.3.0.** A `^0.2.x` constraint does not reach it: change both to
`^0.3.0`.

- Ships the native library of `slingshot_postgres` 0.3.0 (ABI 2.12). It fixes a statement cache that, behind a pooler
  in transaction mode without prepared statement support, could return the result of another client's statement; it
  also reports the affected row count and the violated constraint. No change to the build hook.
- With `statementCacheSize` on, the library no longer kills the process on a libpq older than 17. libpq 14 is the oldest
  one supported.
- Accepts `slingshot_postgres` 0.3.0 only.
- The driver has breaking changes: see that package's changelog before upgrading.

## 0.2.8

**Upgrade together with `slingshot_postgres` 0.2.8.** The fixes are in the library this package carries: the companion
0.2.7 accepts no driver newer than 0.2.7, so an app that keeps it does not get them.

- Ships the native library of `slingshot_postgres` 0.2.8 (ABI 2.10): a statement that libpq fails to send no longer
  gets part of a batch committed or leaks into the next statement, and the cancel and `ROLLBACK` sent to a server that
  stopped answering are now bounded (a query with no timeout still waits). No change to the build hook.
- The driver also changes behaviour: see that package's changelog before upgrading.

## 0.2.7

**Upgrade together with `slingshot_postgres` 0.2.7**, which fills `ConnectionLostException.reconnected`; see that
package's changelog.

- Accepts `slingshot_postgres` up to 0.2.7. Same native library as 0.2.6; no change to the build hook.

## 0.2.6

**Upgrade together with `slingshot_postgres` 0.2.6.** Upgrading only the driver leaves the older library in the bundle,
possibly with no warning.

- Ships the native library of `slingshot_postgres` 0.2.6 (ABI 2.10), which replaces a connection that libpq left in
  pipeline mode after failing to queue a statement. No change to the build hook.
- The driver also changes behaviour: `Param.timestamp` now stores a local `DateTime`'s own fields. See that package's
  changelog before upgrading.

## 0.2.5

**Upgrade together with `slingshot_postgres` 0.2.5**, which refuses input that used to reach the server cut at a NUL
character; see that package's changelog.

- Accepts `slingshot_postgres` up to 0.2.5. Same native library as 0.2.4; no change to the build hook.

## 0.2.4+1

- Depends on `slingshot_postgres`, only up to the version whose library this package carries. Keep the lower bound of
  this package above 0.2.4 in the app: releases up to 0.2.4 have no such limit, and the solver can go back to one when
  the app asks for a newer driver.
- Same native library as 0.2.4; no change to the build hook.

## 0.2.4

**Upgrade together with `slingshot_postgres` 0.2.4.** Upgrading only the driver leaves the older library in the bundle,
possibly with no warning.

- Ships the native library of `slingshot_postgres` 0.2.4 (ABI 2.10): with several hosts, a reconnect gets past one that
  stopped answering, with the exceptions listed in that package's changelog. No change to the build hook.

## 0.2.3

**Upgrade together with `slingshot_postgres` 0.2.3.** Upgrading only the driver leaves the older library in the bundle,
possibly with no warning.

- Ships the native library of `slingshot_postgres` 0.2.3 (ABI 2.10), which fixes a process abort on Linux.
- No library for macOS on Intel any more, as in the driver: on that target the hook adds no asset.

## 0.2.1

- Ships the native library of `slingshot_postgres` 0.2.1 (ABI 2.10). No change to the build hook.

## 0.2.0

- Ships the native library of `slingshot_postgres` 0.2.0 (ABI 2.9). The dev dependency on `slingshot_postgres`
  moves to `^0.2.0`; no change to the build hook.

## 0.1.4

- The pubspec declares the supported platforms (Linux and macOS), so pub.dev no longer lists Android, iOS,
  Windows and web. Same native library as 0.1.3; no change to the build hook.

## 0.1.3

- Bundles the native library of `slingshot_postgres` 0.1.14 (ABI 2.8: several Extended statements in one
  round-trip, `executeBatch`). No change to the build hook.

## 0.1.2

- Bundles the native library of `slingshot_postgres` 0.1.13 (ABI 2.7: the per-connection prepared
  statement cache, and a timed-out statement drained instead of leaving the connection unusable). No change
  to the build hook.

## 0.1.1

- Bundles the native library of `slingshot_postgres` 0.1.11, rebuilt with the fix that reports a server FATAL
  over a dead link as a lost connection. No change to the build hook.

## 0.1.0

- Build hook that registers `native/<os>-<arch>/libnative_db.*` as a bundled
  code asset for macOS and Linux (arm64, x64). No asset on other targets or
  when the binary is missing.
