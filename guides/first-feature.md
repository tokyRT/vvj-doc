# Your first feature

This tutorial walks through a small but complete feature, from branch to pull request. It touches the main parts of the code base: **options → requestor/visitors → tests**.

> **The feature:** add a `-nocomments` option. Comment extraction is useful in Moose but makes models much bigger. With `-nocomments`, VerveineJ skips the `VisitorComments` pass and the model contains no `Comment` entities.

!> This is a **learning exercise**. Do the steps on a throw-away branch. Open a real PR only if the maintainers want the option. Check the open issues first, and pick a real one for your second contribution.

## Step 0: create a branch

The default branch is `v5`. By convention, branch names start with the **issue number** followed by a short slug, as in `262-implicit-type-declarations`.

```bash
git switch v5
```

```bash
git pull
```

```bash
git switch -c 000-nocomments-option
```

## Step 1: write the test first

Tests parse a small Java project from `app/src/test/resources/` and then query the resulting model. The `comments/` fixture already exists, so you can reuse it.

Create `app/src/test/java/fr/inria/verveine/extractor/java/VerveineJTest_NoComments.java`:

```java
package fr.inria.verveine.extractor.java;

import org.junit.Before;
import org.junit.Test;
import org.moosetechnology.model.famix.famixjavaentities.Comment;
import org.moosetechnology.model.famix.famixjavaentities.Method;

import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;

public class VerveineJTest_NoComments extends VerveineJTestAbstract {

    private static final String SOURCE = "src/test/resources/comments/ClassWithComments.java";

    @Before
    public void setUp() {
        parser = new VerveineJParser();
        repo = parser.getFamixRepo();
    }

    @Test
    public void testCommentsAreExtractedByDefault() {
        parser.configure(new String[] { SOURCE });
        parser.parse();

        assertFalse(entitiesOfType(Comment.class).isEmpty());
    }

    @Test
    public void testNoCommentsOptionSkipsComments() {
        parser.configure(new String[] { "-nocomments", SOURCE });
        parser.parse();

        assertTrue(entitiesOfType(Comment.class).isEmpty());
        // the rest of the model must still be there
        assertFalse(entitiesOfType(Method.class).isEmpty());
    }
}
```

Run it. The second test **must fail**, because the option does not exist yet:

```bash
./gradlew app:test --tests '*VerveineJTest_NoComments'
```

It fails with `IllegalArgumentException: ** Unrecognized option: -nocomments`. Good: the test really exercises the new code.

## Step 2: declare the option in `VerveineJOptions`

Open `app/src/main/java/fr/inria/verveine/extractor/java/VerveineJOptions.java`.

**2a. Add a field** next to the other boolean options (`commentText`, `allLocals`, …):

```java
/**
 * Option: do not extract comments at all (skips VisitorComments)
 */
protected boolean noComments = false;
```

**2b. Parse it** in `setOption(String[] args, int i)`. Add a branch **before** the final `else`, which throws "Unrecognized option":

```java
} else if (arg.equals("-commenttext")) {
    commentText = true;
} else if (arg.equals("-nocomments")) {   // ← new
    noComments = true;
} else if (arg.equals("-format")) {
```

?> Options that take a value, such as `-o <file>`, read `args[i+1]` and increment `argumentsTreated`. Ours is a simple flag, so there is nothing more to do.

!> Be careful with option names that end in `cp`: any option matching `-…cp` is treated as a classpath option (`-cp`, `-autocp`, `-filecp`).

**2c. Document it** in `usage()`. This is what users see with `-h`:

```java
System.err.println("      [-nocomments] do not extract comments (smaller models)");
```

**2d. Expose a getter** at the bottom of the class, next to `commentsAsText()`:

```java
public boolean withComments() {
    return !noComments;
}
```

## Step 3: use the option

The comments pass is started in `FamixRequestor.acceptAST`. Make it conditional:

```java
ast.accept(new VisitorVarsDef(famixDictionnary, options));
if (options.withComments()) {
    ast.accept(new VisitorComments(famixDictionnary, options));
}
```

That's the whole change. Skipping the visitor is safe here because no later visitor depends on `Comment` entities.

?> For features that change *what* a visitor extracts, rather than whether it runs, read the option **inside the visitor**, for example `if (options.withLocals())` in `VisitorVarsDef`. The visitor receives `options` in its constructor.

## Step 4: run the tests

```bash
./gradlew app:test --tests '*VerveineJTest_NoComments'
```

Then run the **whole** suite to make sure nothing else broke:

```bash
./gradlew app:test
```

The HTML report is in `app/build/reports/tests/test/index.html`.

## Step 5: try it for real

```bash
./gradlew app:run --args="-prettyPrint -o /tmp/with.json src/test/resources/comments"
```

```bash
./gradlew app:run --args="-prettyPrint -nocomments -o /tmp/without.json src/test/resources/comments"
```

```bash
grep -c '"Famix-Java-Entities.Comment"' /tmp/with.json /tmp/without.json
```

The second file should report `0`.

## Step 6: commit and open a pull request

```bash
git add app/src
```

```bash
git commit -m "Add -nocomments option to skip comment extraction"
```

```bash
git push -u origin 000-nocomments-option
```

Then open a pull request **against `v5`**. CI (`.github/workflows/main.yml`) runs the tests and reports coverage on Coveralls. See the [contributing workflow](guides/contributing.md) for the review rules, including the policy on AI-assisted contributions.

## Recap: the checklist for any feature

```mermaid
flowchart LR
    A[Small Java fixture<br/>in test/resources] --> B[Failing test<br/>VerveineJTest_X]
    B --> C[Code change<br/>options / visitor / dictionary]
    C --> D[Targeted test green]
    D --> E[Full suite green]
    E --> F[Try on a real project]
    F --> G[PR to v5]
```

For a change to **extraction logic** (a visitor), the loop is the same, with a different step 2–3:

1. Write the **smallest Java file** that shows the construct, for example `test/resources/<topic>/Foo.java`.
2. Write a test that parses it and checks the expected entities and associations (`detectFamixElement`, `getOutgoingInvocations()`, …).
3. Find the visitor responsible (see the table in [Project structure](concepts/project-structure.md)).
4. Override the right `visit(SomeNode)` / `endVisit(SomeNode)`, resolve bindings, and create entities through `EntityDictionary` (see [Visitors](concepts/visitors.md)).
5. Run with `-strict` while developing, so exceptions stop the run instead of being logged and skipped.

Next: [Writing tests](guides/testing.md).
