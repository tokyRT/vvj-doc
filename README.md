# VerveineJ — Developer Guide

Welcome! This guide is for **people who want to work on VerveineJ's code**: fix a bug, support a new Java construct, add a command-line option.
If you only want to *use* VerveineJ, the [Running VerveineJ](getting-started/running.md) page covers that.

## What is VerveineJ in one sentence?

VerveineJ reads **Java source code** and writes a **Famix model** of it (a `.json` or `.mse` file) that the [Moose](https://modularmoose.org/) software-analysis platform can load.

```mermaid
flowchart LR
    A["Java sources<br/>(.java files + jars)"] --> B["VerveineJ<br/>(Java, Eclipse JDT)"]
    B --> C["Famix model<br/>output.json / output.mse"]
    C --> D["Moose<br/>(Pharo) analysis,<br/>visualisation, queries"]
```

## Reading path for newcomers

Follow these pages in order. Expect about an hour of reading plus the time to build.

| Step | Page | You will learn |
|---|---|---|
| 1 | [Installation](getting-started/installation.md) | Getting a JDK, a GitHub token and a green build |
| 2 | [Running VerveineJ](getting-started/running.md) | Producing your first model from a small Java project |
| 3 | [Project context](concepts/context.md) | What Moose, Famix, Fame and MSE are, and why they matter here |
| 4 | [Architecture](concepts/architecture.md) | The extraction pipeline, from `main()` to the exported file |
| 5 | [Project structure](concepts/project-structure.md) | Where each kind of code lives in the repository |
| 6 | [Visitors & EntityDictionary](concepts/visitors.md) | The two abstractions you will touch in almost every change |
| 7 | [Your first feature](guides/first-feature.md) | A complete walkthrough: option + code + test + PR |

## Key facts at a glance

| | |
|---|---|
| Repository | [moosetechnology/VerveineJ](https://github.com/moosetechnology/VerveineJ) |
| Default / development branch | `v5` (compatible with **Moose 10+**) |
| Language | Java, built with **Gradle** (Kotlin DSL) |
| Java parser | [Eclipse JDT Core](https://www.eclipse.org/jdt/core/) (`org.eclipse.jdt.core`) |
| Model library | [FameJava](https://github.com/moosetechnology/FameJava) (hosted on GitHub Packages, needs a token) |
| Tests | JUnit 4, ~25 test classes, Java fixtures in `app/src/test/resources` |
| Entry point | `fr.inria.verveine.extractor.java.VerveineJMain` |
| Output formats | JSON (default) and MSE |
| License | MIT |

?> **Tip:** use the search box (top left) to find any class name or option mentioned in this guide.
