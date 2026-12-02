# Installation

This page takes you from nothing to a working build with passing tests.

## 1. Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Git | any recent | |
| A JDK | **17 or newer** | Used to *run Gradle*. CI uses Temurin 17. |
| Internet access | | The first build downloads Gradle, a JDK toolchain and the dependencies. |
| A GitHub account | | Needed to download the FameJava dependency from GitHub Packages. |

You do **not** need to install Gradle: the repository ships the Gradle wrapper (`./gradlew`), which downloads the right Gradle version (currently 9.6.1).

!> **Java versions, explained.** The JDK you install only runs Gradle. The code itself is compiled with the **JDK 25 toolchain** declared in `app/build.gradle.kts`. If you don't have JDK 25, Gradle downloads one automatically through the *foojay* toolchain resolver.

Check your JDK:

```bash
java -version
```

## 2. Clone the repository

```bash
git clone https://github.com/moosetechnology/VerveineJ.git
```

```bash
cd VerveineJ
```

The active development branch is **`v5`**, and it is also the default branch.

## 3. Configure GitHub Packages credentials

VerveineJ depends on **FameJava** (`org.moosetechnology:fame-java`), which is published on GitHub Packages. GitHub Packages requires authentication even for public packages.

1. Go to GitHub → *Settings* → *Developer settings* → *Personal access tokens* → *Tokens (classic)*.
2. Create a token with **only** the `read:packages` scope.
3. Create a file named `gradle.properties` **at the root of the repository**:

```properties
gpr.user=<your-github-username>
gpr.token=<your-token>
```

!> `gradle.properties` is listed in `.gitignore`. **Never commit it.**

Alternatively, you can export the `USERNAME` and `TOKEN` environment variables. The build script reads them when `gradle.properties` is missing, and that is what CI does.

## 4. Build and run the tests

```bash
./gradlew app:test
```

The first run is slow because it downloads Gradle, possibly a JDK, and all dependencies. Later runs are faster.

Other useful tasks:

| Command | What it does |
|---|---|
| `./gradlew app:build` | Compile + test + package |
| `./gradlew app:test --tests '*VerveineJTest_Exceptions'` | Run a single test class |
| `./gradlew app:jacocoTestReport` | Tests + coverage report in `app/build/reports/jacoco/` |
| `./gradlew app:shadowJar` | Build the standalone "fat" jar in `app/build/libs/` |
| `./gradlew app:javadoc` | Generate Javadoc in `app/build/docs/javadoc/` |
| `./gradlew app:run --args="-h"` | Run VerveineJ from sources |

If the build fails, see [Troubleshooting](reference/troubleshooting.md). One problem in particular comes up on a fresh machine with Gradle 9.6 (the *foojay* `IBM_SEMERU` error).

## 5. Set up your IDE

Any Gradle-aware IDE works:

- **IntelliJ IDEA**: *File → Open* and select the repository root. IntelliJ imports the Gradle project. A shared run configuration, `.run/Run All Tests.run.xml`, runs the whole test suite.
- **VS Code**: install the *Extension Pack for Java*. The repository contains a `.vscode/` folder.
- **Eclipse**: *File → Import → Existing Gradle Project*.

!> Tests use paths relative to `app/`, for example `src/test/resources/exceptions`. When you run them from the IDE, make sure the **working directory is `app/`**, which Gradle does by default. A wrong working directory is the most common cause of "parsed 0 files" failures in the IDE.

## Checklist

- [ ] `java -version` prints 17 or newer
- [ ] `gradle.properties` exists and is **not** tracked by Git
- [ ] `./gradlew app:test` ends with `BUILD SUCCESSFUL`

Next: [Running VerveineJ](getting-started/running.md).
