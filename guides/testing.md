# Writing tests

VerveineJ is tested **end to end**. Each test parses a small Java project and inspects the Famix model produced. There are no mocks: if the test passes, the real extractor does the right thing.

## Anatomy of a test class

```java
public class VerveineJTest_Exceptions extends VerveineJTestAbstract {

    @Before
    public void setUp() throws java.lang.Exception {
        parser = new VerveineJParser();
        repo = parser.getFamixRepo();
        parser.configure(new String[] {"src/test/resources/exceptions"});
        parser.parse();
        // note: no exportModel(), tests read the in-memory repository directly
    }

    @Test
    public void testDeclaredExceptions() {
        Method meth = detectFamixElement(Method.class, "lire");
        assertNotNull(meth);
        assertEquals(1, meth.getDeclaredExceptions().size());
    }
}
```

- One class per topic: `VerveineJTest_<Topic>.java`.
- One fixture folder per topic: `app/src/test/resources/<topic>/`.
- Paths are **relative to `app/`**, which is Gradle's working directory for tests.
- Pass extra command-line options to `configure` exactly as on the command line, for example `new String[] {"-alllocals", "-anchor", "assoc", "src/test/resources/x"}`.

## Helpers in `VerveineJTestAbstract`

| Helper | Returns |
|---|---|
| `entitiesOfType(Class<T>)` | All entities of a Famix type |
| `detectFamixElement(Class<T>, name)` | The first entity of that type with that name, or `null` |
| `entitiesNamed(Class<T>, name)` | All entities of that type with that name |
| `firstElt(collection)` / `elementAt(collection, i)` | Convenience accessors |
| `testBelongsTo()`, `testJavaCore()`, `testMethodAndClassSourceAnchor()` | Generic sanity checks you can call from your own tests |

!> Famix has its own `Class`, `Package`, `Exception`, `Enum` and `Method`. These names clash with `java.lang`, so the tests often use the fully qualified name `org.moosetechnology.model.famix.famixjavaentities.Class`. Read the imports carefully.

## Existing test topics

`AdHoc`, `Annotations`, `Anonymous`, `ArrayTypes`, `AssociationSourceAnchors`, `ClassLiteral`, `ClassProperties`, `ClassRef`, `CommentsMethod`, `Configuration`, `EntityTyping`, `Exceptions`, `Generics`, `ImplicitVarBinding`, `Initializers`, `Inner`, `JDKImport`, `JWSBasic`, `JavaNewFeature`, `Lambdas`, `LanModel`, `RecoveredTypePromotion`, `ReferenceInstanceOf`, `Ser`, `TypeRecovery`.

Before creating a new class, check whether your case fits one of these topics. `VerveineJTest_AdHoc` collects one-off regression tests.

## Running tests

```bash
./gradlew app:test
```

```bash
./gradlew app:test --tests '*VerveineJTest_Generics'
```

```bash
./gradlew app:test --tests '*VerveineJTest_Generics.testSomething'
```

```bash
./gradlew app:jacocoTestReport
```

Reports:

- Tests: `app/build/reports/tests/test/index.html`
- Coverage: `app/build/reports/jacoco/test/html/index.html` (XML for Coveralls next to it)

## Good practices

- **Regression first**: when you fix a bug, add the smallest Java file that reproduces it to a fixture, and a test that fails before the fix.
- Fixtures do **not** need to compile perfectly. Missing classes are a valid scenario: see `missing_dependencies/` and `type_recovery/`.
- Assert on **associations**, not just entities. Most bugs are a wrong owner, a missing invocation candidate or a duplicated entity.
- Check `isStub` when it matters. A class you parsed must not be a stub.
