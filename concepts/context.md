# Project context: Moose & Famix

VerveineJ is a small piece of a larger ecosystem. Knowing that ecosystem explains most of the design decisions in the code.

## The ecosystem

```mermaid
flowchart LR
    subgraph Java["Java side (this repo)"]
        SRC[Java project] --> VVJ[VerveineJ]
        JDT[Eclipse JDT<br/>parser + type resolution] --- VVJ
        FAME[FameJava<br/>model repository + export] --- VVJ
    end
    VVJ -->|output.json / .mse| MOOSE
    subgraph Pharo["Pharo side"]
        MOOSE[Moose platform] --> TOOLS[Queries, metrics,<br/>visualisations, migrations]
    end
```

| Name | What it is |
|---|---|
| **[Moose](https://modularmoose.org/)** | An open-source platform for software analysis, written in **Pharo** (a Smalltalk). You load a model of a program into Moose and then query it, compute metrics, draw visualisations, and so on. |
| **Famix** | The family of **metamodels** Moose uses to describe programs. **FamixJava** is the metamodel for Java: `Package`, `Class`, `Method`, `Attribute`, `Invocation`, `Access`, `Inheritance`, … |
| **Fame / FM3** | The meta-metamodel used to define Famix, plus the libraries that implement it. **FameJava** is the Java implementation, and VerveineJ uses it to hold the model in memory and export it. |
| **MSE / JSON** | The two file formats Fame can write. MSE is a historic S-expression format. JSON is now the default. |
| **Eclipse JDT** | The Eclipse Java compiler front-end. VerveineJ uses it to parse Java into ASTs **and to resolve bindings**, that is, to work out which declaration a name refers to. |
| **VerveineJ** | The bridge between the two worlds. It walks JDT ASTs and creates Famix entities. |

## What a Famix model contains

A Famix model is a graph made of **entities** and **associations**.

```mermaid
classDiagram
    direction LR
    class Package
    class Class
    class Method
    class Attribute
    class Invocation
    class Access
    class Inheritance
    Package "1" o-- "*" Class : types
    Class "1" o-- "*" Method : methods
    Class "1" o-- "*" Attribute : attributes
    Method --> Invocation : outgoingInvocations
    Invocation --> Method : candidates
    Method --> Access : accesses
    Access --> Attribute : variable
    Inheritance --> Class : superclass
    Inheritance --> Class : subclass
```

- **Entities** are named things such as packages, types, methods, variables, parameters and comments.
- **Associations** are relationships between entities: `Inheritance`, `Implementation`, `Invocation`, `Access`, `Reference`, `EntityTyping`, and the `Concretization` of generics.
- **Stubs**: when your code uses something whose source was not parsed, such as `java.lang.String` or a library class, VerveineJ still creates an entity for it and sets `isStub = true`. A good classpath (`-autocp`) gives more accurate stubs.
- **Source anchors** record the file and start/end position of an entity in the source code. Moose uses them to display the code.

## Where the metamodel lives in this repo

The Java classes for every Famix entity are **generated code** in `app/src/main/java/org/moosetechnology/model/famix/`:

| Package | Contents |
|---|---|
| `famixjavaentities` | Concrete Java entities: `Class`, `Method`, `Invocation`, `ParametricClass`, … |
| `famixtraits` | **Traits** (interfaces) shared by entities: `TNamedEntity`, `TWithMethods`, `TThrowable`, … |
| `moose`, `moosecore`, `moosequery`, `tagging`, `famixreplication` | Supporting metamodels imported in the repository |

They were generated from `resources/famixJava.mse`, the FamixJava metamodel exported from Moose, by `fr.inria.verveine.extractor.java.utils.FamixJavaCodegen`.

!> **Do not hand-edit the generated model classes** unless you know what you are doing. To change the metamodel, change it in Moose, re-export `famixJava.mse` and regenerate the classes. See the comments in `FamixJavaCodegen.java`.

## Version compatibility

The **v5** line of VerveineJ produces models for **Moose 10 and later**. Older versions of Moose cannot load them because the metamodel changed. When you change what VerveineJ exports, keep in mind that the Pharo side must understand it too.
