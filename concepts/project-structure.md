# Project structure

```text
VerveineJ/
├── settings.gradle.kts           # Gradle settings: single sub-project "app", foojay toolchain resolver
├── gradlew, gradlew.bat, gradle/ # Gradle wrapper (do not install Gradle yourself)
├── gradle.properties             # YOUR GitHub Packages credentials (git-ignored, you create it)
├── resources/
│   └── famixJava.mse             # FamixJava metamodel, input of the model code generator
├── .github/workflows/
│   ├── main.yml                  # CI: tests + coverage on every push/PR to v* branches
│   ├── release.yml               # On GitHub release: build fat jar, attach it, notify the Docker repo
│   └── static.yml                # Publish the Javadoc to GitHub Pages
├── .run/Run All Tests.run.xml    # IntelliJ run configuration
└── app/
    ├── build.gradle.kts          # Dependencies, Java toolchain, main class, shadowJar, jacoco
    ├── lib/                      # Local jars (akuhn-util, needed by FameJava)
    └── src/
        ├── main/java/
        │   ├── fr/inria/verveine/extractor/java/      ← THE EXTRACTOR (you work here)
        │   │   ├── VerveineJMain.java
        │   │   ├── VerveineJParser.java
        │   │   ├── VerveineJOptions.java
        │   │   ├── FamixRequestor.java
        │   │   ├── EntityDictionary.java
        │   │   ├── visitors/
        │   │   │   ├── GetVisitedEntityAbstractVisitor.java
        │   │   │   ├── defvisitors/   # create entities
        │   │   │   │   ├── VisitorPackageDef.java
        │   │   │   │   ├── VisitorClassMethodDef.java
        │   │   │   │   ├── VisitorVarsDef.java
        │   │   │   │   └── VisitorComments.java
        │   │   │   └── refvisitors/   # create associations
        │   │   │       ├── VisitorInheritanceRef.java
        │   │   │       ├── VisitorTypeRefRef.java
        │   │   │       ├── VisitorAccessRef.java
        │   │   │       ├── VisitorInvocRef.java
        │   │   │       ├── VisitorAnnotationRef.java
        │   │   │       └── VisitorExceptionRef.java
        │   │   └── utils/             # EntityStack, StubBinding, NodeTypeChecker, Util, FamixJavaCodegen…
        │   └── org/moosetechnology/model/famix/       ← GENERATED Famix metamodel (don't hand-edit)
        │       ├── famixjavaentities/                  # Class, Method, Invocation, …
        │       ├── famixtraits/                        # TNamedEntity, TWithMethods, …
        │       └── moose/, moosecore/, moosequery/, tagging/, famixreplication/
        └── test/
            ├── java/fr/inria/verveine/extractor/java/
            │   ├── VerveineJTestAbstract.java          # base class + helpers (detectFamixElement, …)
            │   └── VerveineJTest_*.java                # one test class per topic
            └── resources/                              # small Java projects used as test input
                ├── exceptions/, generics/, lambdas/, inner/, annotations/, …
                └── LANModel/                           # classic "LAN" example project
```

## Where do I make my change?

| I want to… | Look at |
|---|---|
| Add or change a command-line option | `VerveineJOptions` (parsing, `usage()`, getter), then the code that reads the getter |
| Support a new Java **declaration** (a new kind of type, member or variable) | `visitors/defvisitors/` + `EntityDictionary.ensureFamix…` |
| Support a new **relationship** (call, access, reference, …) | `visitors/refvisitors/` + `EntityDictionary.addFamix…` / `createFamix…` |
| Fix wrong or missing types for generics, arrays or lambdas | `EntityDictionary.referredType(…)`, `VisitorTypeRefRef`, `StubBinding` |
| Change comments or source positions | `VisitorComments`, `EntityDictionary.addSourceAnchor` |
| Change the output format or export | `VerveineJParser.exportModel` (and FameJava itself) |
| Add a test | `app/src/test/java/…/VerveineJTest_<Topic>.java` + `app/src/test/resources/<topic>/` |

## Dependencies (from `app/build.gradle.kts`)

| Dependency | Why |
|---|---|
| `org.eclipse.jdt:org.eclipse.jdt.core` | Java parser and binding resolution |
| `org.moosetechnology:fame-java` | Model repository, metamodel runtime, MSE/JSON export (GitHub Packages) |
| `commons-codec` | Utility encoders |
| `lib/*.jar` (akuhn-util) | Utility library used by Fame |
| `junit:junit:4.13.2`, `hamcrest-core` | Tests |
| Plugins: `application`, `jacoco`, `com.gradleup.shadow` | Run, coverage, fat jar |

Next: [Visitors & the EntityDictionary](concepts/visitors.md).
