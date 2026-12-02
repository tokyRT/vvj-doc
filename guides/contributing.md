# Contributing workflow

## Branches

| Branch | Role |
|---|---|
| `v5` | **Default** branch, current development, Moose 10+ |
| `v3`, … | Older lines. The Javadoc publishing workflow is still bound to `v3`. |
| `<issue-number>-<slug>` | Your work, for example `262-implicit-type-declarations` |

## The flow

```mermaid
flowchart LR
    I[GitHub issue] --> B["branch<br/>123-short-slug"]
    B --> T[test + fix]
    T --> P[PR → v5]
    P --> CI[CI: tests + coverage]
    CI --> R[human review]
    R --> M[merge]
```

1. Pick or open an **issue** on [GitHub](https://github.com/moosetechnology/VerveineJ/issues).
2. Branch from `v5`, naming the branch after the issue.
3. Keep commits small, with imperative messages, as in the existing history:
   - `Model implicitly declared classes`
   - `Register parametric inheritances before concretization`
   - `Handle name-qualified parameter types`
4. Open a PR **targeting `v5`** and link the issue.
5. CI must be green.

## Continuous integration

`.github/workflows/main.yml` runs on pushes to `v*` branches and on PRs to `v*`:

1. Set up JDK 17 (Temurin) and Gradle.
2. Run `./gradlew app:test`.
3. Run `./gradlew app:build jacocoTestReport`.
4. Upload coverage to [Coveralls](https://coveralls.io/github/moosetechnology/VerveineJ).

CI authenticates to GitHub Packages with the workflow's `GITHUB_TOKEN`, exposed as the `USERNAME` and `TOKEN` environment variables.

## Releases

Creating a **GitHub release** triggers `.github/workflows/release.yml`:

1. `./gradlew app:shadowJar` with `VERSION=<tag>`, which produces `VerveineJ-<tag>.jar`.
2. The jar is attached to the release.
3. The [VerveineJ-Docker](https://github.com/Evref-BL/VerveineJ-Docker) repository is notified so it can publish a new image.

## AI-assisted contributions

The project accepts AI contributions **on conditions** (from the README):

- They must be **clearly identified** as made by AI.
- They must be **reviewed by a human**.
- The reviewer **takes responsibility** for accepting the change, exactly as if they had written it.

## Housekeeping

- Never commit `gradle.properties`, build outputs (`build/`, `bin/`), generated models (`*.json`, `*.mse`) or IDE files. Most of these are already in `.gitignore`.
- Do not hand-edit generated model classes in `org/moosetechnology/model/famix/` (see [Project context](concepts/context.md)).
