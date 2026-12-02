# Running VerveineJ

There are three ways to run VerveineJ. As a developer, you will mostly use the second one.

## Option A: the released jar

Download `VerveineJ-<version>.jar` from the [releases page](https://github.com/moosetechnology/VerveineJ/releases), then:

```bash
java -jar VerveineJ-v5.0.0.jar -format json -autocp path/to/dependencies path/to/src
```

This creates `output.json` in the current directory.

## Option B: your own build (from sources)

Build a fat jar that contains all dependencies:

```bash
./gradlew app:shadowJar
```

The jar is written to `app/build/libs/VerveineJ-Snapshot.jar`. The `Snapshot` suffix is replaced by `$VERSION` during a release. Use it exactly like the released jar:

```bash
java -jar app/build/libs/VerveineJ-Snapshot.jar -format json -prettyPrint path/to/src
```

You can also skip the jar and run VerveineJ directly through Gradle. Paths are resolved relative to `app/`:

```bash
./gradlew app:run --args="-format json -prettyPrint src/test/resources/exceptions"
```

## Option C: Docker

A community Docker image is maintained at [Evref-BL/VerveineJ-Docker](https://github.com/Evref-BL/VerveineJ-Docker):

```bash
docker run -v /full/path/to/src:/src -v /full/path/to/deps:/dependency ghcr.io/evref-bl/verveinej:latest -format json
```

The model is written inside the mounted source folder. The release workflow notifies that repository automatically when a new VerveineJ release is created.

## Your first model: hands-on

Use one of the small test fixtures as input:

```bash
./gradlew app:run --args="-format json -prettyPrint -o /tmp/exceptions.json src/test/resources/exceptions"
```

Open `/tmp/exceptions.json`. You will see a JSON array of entities, each one with:

- `"FM3"`: the Famix type, for example `Famix-Java-Entities.Class`, `Famix-Java-Entities.Method` or `Famix-Java-Entities.Inheritance`
- `"id"`: a number used by other entities to refer to it
- properties such as `name`, `isStub` and `sourceAnchor`, plus references to other entities (`{"ref": 12}`)

For example, the `ReadException` class has an `Inheritance` entity that links it to its superclass. Classes that come from the JDK, which VerveineJ never parsed, are marked `"isStub": true`.

?> To explore the model visually, load the file in Moose (Pharo) with *Import model from file*. To feel how the extraction works, comparing the JSON with the source files is enough.

## The options you will use most

| Option | Meaning |
|---|---|
| `-format json\|mse` | Output format (JSON is the default) |
| `-o <file>` | Output file name (defaults to `output.json` or `output.mse`) |
| `-prettyPrint` | Indent the JSON so humans can read it |
| `-autocp <dir>` | Add every jar found in `<dir>` to the classpath, which gives better type resolution |
| `-anchor none\|entity\|assoc` | How many source anchors (file and position) to export |
| `-excludepath <glob>` | Skip matching files |
| `-17`, `-21`, … | Java language level of the parsed code |

Full list: [CLI options reference](reference/cli-options.md).
