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

From the release after 0.2.4 on, this package accepts `slingshot_postgres` only up to the version whose library it
carries. Upgrade both at once, and raise their lower bounds:

```bash
dart pub upgrade --tighten slingshot_postgres slingshot_postgres_assets
```

Then check in `pubspec.yaml` that the lower bound of `slingshot_postgres_assets` is above 0.2.4. Releases up to 0.2.4
have no such limit: while the app still allows one of them, asking for a driver newer than the library of the latest
companion makes the solver pick that old release, which runs on its older library, possibly with no warning. With the
bound above 0.2.4, the solver reports the conflict instead.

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

The library links dynamically against libpq, so the machine that runs the app still needs libpq installed, version 14 or
later.

## Requirements

Dart 3.10 or later (build hooks), and `slingshot` 1.0.5 or later, whose resolver checks `bundle/lib/`. This package
depends on it, so the pub solver picks a release that has the step.
