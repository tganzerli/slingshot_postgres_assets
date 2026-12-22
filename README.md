# slingshot_postgres_assets

Opt-in companion of [`slingshot_postgres`](https://github.com/tganzerli/slingshot_postgres) that carries one thing: a
build hook that bundles the driver's pre-built native library, so an app built with `dart build cli` runs without
copying `libnative_db` by hand or setting `DART_DB_CONNECTOR_NATIVE_LIB_PATH`.

```bash
dart pub add slingshot_postgres slingshot_postgres_assets
dart build cli -o out
./out/bundle/bin/<app>         # finds out/bundle/lib/libnative_db.*
```

There is nothing to import. The hook registers `native/<os>-<arch>/libnative_db.*` as a code asset, and the
`slingshot` library resolver looks in `bundle/lib/` right after the executable's own directory.

Upgrade it together with `slingshot_postgres`: the bundle carries the library of this package's version, and nothing
warns when the driver is newer but the native ABI is the same.

## When not to add it

Any package with a build hook makes `dart compile exe` refuse to build the app:

```
'dart compile' does not support build hooks, use 'dart build' instead.
```

Apps compiled with `dart compile exe` (the container recipe in the `slingshot_postgres` README) should leave this
package out. That is why the hook lives here and not in the driver.

## Platforms

macOS on arm64, and Linux on arm64 and x64: the same matrix as the driver's pre-built binaries. On any other target the
hook adds no asset and the build goes on. For macOS on Intel, build the library from the driver's source; iOS, Android
and Windows are not supported by the driver.

The library links dynamically against libpq, so the machine that runs the app still needs libpq installed.

## Requirements

Dart 3.10 or later (build hooks), and `slingshot` 1.0.5 or later, whose resolver checks `bundle/lib/`. This package
depends on it, so the pub solver picks a release that has the step.
