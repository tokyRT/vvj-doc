# Troubleshooting

## Build problems

### `Class org.gradle.jvm.toolchain.JvmVendorSpec does not have member field 'IBM_SEMERU'`

```text
A problem occurred configuring project ':app'.
> Failed to notify project evaluation listener.
   > Class org.gradle.jvm.toolchain.JvmVendorSpec does not have member field '... IBM_SEMERU'
```

**Cause:** `settings.gradle.kts` uses `org.gradle.toolchains.foojay-resolver-convention` version `0.8.0`, which does not work with Gradle 9.x. The wrapper is on Gradle 9.6.1.

**Fix:** bump the plugin in `settings.gradle.kts`:

```kotlin
plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}
```

With that change, the build gets past configuration. Until the fix is merged upstream, apply it locally and don't commit it as part of an unrelated PR.

### `Could not resolve org.moosetechnology:fame-java … Username must not be null!`

Gradle cannot authenticate to GitHub Packages. Create `gradle.properties` at the **repository root** with `gpr.user` and `gpr.token`, or export `USERNAME` and `TOKEN`. See [Installation](getting-started/installation.md#_3-configure-github-packages-credentials).

### `401 Unauthorized` / `403 Forbidden` from `maven.pkg.github.com`

Your token is wrong, expired or missing the `read:packages` scope. Create a new one.

### `Cannot find a Java installation … languageVersion=25`

Gradle could not find or download JDK 25. Check your internet access or proxy, or install a JDK 25 yourself (Gradle detects common install locations).

## Test problems

### Tests pass with Gradle but fail in the IDE with "JDT did not parse any of the … files"

The working directory is wrong. Fixture paths such as `src/test/resources/...` are relative to **`app/`**. Set the working directory of your IDE run configuration to `app/`.

### A test is flaky depending on the JDK

Some tests (`JavaCore`, `JDKImport`) depend on the JDK classes found on the system library path. Run with the toolchain JDK (Gradle does that) to get the same results as CI.

## Runtime problems

### `*** VisitorXxx:NNN got exception while processing file: …`

A visitor crashed on that file, and the file is only partially modelled. Re-run with `-strict` to get the stack trace, then follow [Debugging](guides/debugging.md).

### `UnknownElementException while exporting Famix repository`

An entity refers to another entity that was never added to the repository. This is a bug, and `-debugging` prints which elements are involved.

### Lots of stubs, wrong or missing types

The classpath is incomplete. Pass the project's dependencies with `-autocp <dir>`, `-cp` or `-filecp`, and set the right Java level (`-17`, `-21`, …).

### `-i option requires mse format`

Incremental mode only works with MSE. Add `-format mse`, or drop `-format json`.
