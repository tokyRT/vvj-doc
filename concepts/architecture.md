# Architecture & extraction pipeline

VerveineJ is a **command-line batch program**. It has no server, no database and no UI. One run reads the sources, builds an in-memory model and writes it to a file.

## The whole run in one diagram

```mermaid
sequenceDiagram
    autonumber
    participant Main as VerveineJMain
    participant P as VerveineJParser
    participant O as VerveineJOptions
    participant JDT as JDT ASTParser
    participant R as FamixRequestor
    participant V as Visitors (x10)
    participant D as EntityDictionary
    participant Repo as Fame Repository

    Main->>P: new VerveineJParser()
    P->>Repo: create repository with FamixJava metamodel
    Main->>P: configure(args)
    P->>O: setOptions(args)
    O->>JDT: configureJDTParser (classpath, Java level, encoding…)
    Main->>P: parse()
    P->>JDT: createASTs(sourceFiles, requestor)
    loop for each .java file
        JDT->>R: acceptAST(path, CompilationUnit)
        R->>V: ast.accept(visitor) for each visitor in order
        V->>D: ensureFamixXxx(binding, …) / addFamixXxx(…)
        D->>Repo: add entities and associations
    end
    P->>P: compressPackagesNames()
    Main->>P: exportModel()
    P->>Repo: exportJSON / exportMSE → output file
```

## The main classes

All of them live in `app/src/main/java/fr/inria/verveine/extractor/java/`.

| Class | Responsibility |
|---|---|
| `VerveineJMain` | The `main()` method. It calls `configure` → `parse` → `exportModel`. |
| `VerveineJParser` | Owns the Fame `Repository` and the JDT `ASTParser`. It drives parsing, handles JDT failures and exports the model. |
| `VerveineJOptions` | Parses the command-line arguments, prints the usage text, collects source files and configures JDT (classpath, Java version, encoding). |
| `FamixRequestor` | A JDT `FileASTRequestor`. JDT calls `acceptAST()` once per parsed file, and the requestor then runs **all visitors** on that AST. |
| `EntityDictionary` | The central factory and registry for Famix entities. It maps JDT **bindings** to Famix entities, so the same Java element always gives the same Famix entity (about 3,400 lines). |
| `visitors/…` | One visitor per concern. Each visitor walks the AST and creates part of the model. |
| `utils/EntityStack` | A stack of the current context (package → type → method) during a visit. |
| `utils/StubBinding`, `ImplicitVarBinding` | Fake bindings for situations where JDT gives none. |
| `utils/NodeTypeChecker`, `Util` | Helpers for AST node kinds and model navigation. |

## The visitor order matters

`FamixRequestor.acceptAST` runs the visitors on **each file**, in this exact order:

```java
// 1. Definition visitors: create the entities
ast.accept(new VisitorPackageDef(famixDictionnary, options));
ast.accept(new VisitorClassMethodDef(famixDictionnary, options));
ast.accept(new VisitorVarsDef(famixDictionnary, options));
ast.accept(new VisitorComments(famixDictionnary, options));

// 2. Reference visitors: create the associations between entities
ast.accept(new VisitorInheritanceRef(famixDictionnary, options));
ast.accept(new VisitorTypeRefRef(famixDictionnary, options));
ast.accept(new VisitorAccessRef(famixDictionnary, options));
ast.accept(new VisitorInvocRef(famixDictionnary, options));
ast.accept(new VisitorAnnotationRef(famixDictionnary, options));
ast.accept(new VisitorExceptionRef(famixDictionnary, options));
```

Two consequences you must keep in mind:

1. **Within a file**, the *definition* visitors have already run when the *reference* visitors start. A reference visitor can therefore expect the classes, methods and variables of the **current file** to exist.
2. **Across files** there is no such guarantee. When file `A.java` references class `B` and `B.java` has not been processed yet, the dictionary creates `B` through an `ensure…` call. Later, when `B.java` is visited, the dictionary finds the **same** entity through its binding and completes it. This is why almost every creation method is named `ensureFamix…` ("find it or create it").

## Error handling

- If a visitor throws an exception on a file, `FamixRequestor` **logs a warning naming the visitor and the file, then continues** with the next file. The model is partial but still useful on big, messy code bases.
- With `-strict`, the exception is re-thrown and the run stops. Tests and debugging sessions often benefit from this.
- If JDT itself fails after some files were parsed, `VerveineJParser.handleJDTFailure` exports a partial model, unless `-strict` is set.

## Export

`VerveineJParser.exportModel` adds a `SourceLanguage` entity if there is none, then calls FameJava:

- `famixRepo.exportJSON(writer)` (or `exportPrettyJSON` with `-prettyPrint`)
- `famixRepo.exportMSE(writer)` for `-format mse`

!> An `UnknownElementError` at export time means an entity in the repository points to an entity that was **never added** to the repository. This is usually a bug in a visitor or in `EntityDictionary`. Run with `-debugging` to get more information.

Next: [Project structure](concepts/project-structure.md).
