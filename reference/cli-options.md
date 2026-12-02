# CLI options

```text
java -jar VerveineJ.jar [options] <files-to-parse> | <dirs-to-parse>
```

Options must come **before** the files and directories. The arguments after the last option are paths: a path that ends in `.java` and is a file is parsed directly, and a directory is searched recursively for `.java` files.

Source of truth: `VerveineJOptions.setOption()` and `VerveineJOptions.usage()`.

## Output

| Option | Description | Default |
|---|---|---|
| `-format json\|mse` | Output format | `json` (`mse` when `-i` is used) |
| `-o <file>` | Output file | `output.json` / `output.mse` |
| `-prettyPrint` | Indented JSON | off |
| `-i` | **Incremental** parsing: load the existing output file, add to it, and save it again. Lets you parse a big project in parts. **Requires MSE.** | off |

## What to extract

| Option | Description | Default |
|---|---|---|
| `-alllocals` | Export **all** local variables, including those with a primitive type | off |
| `-anchor none\|entity\|default\|assoc` | Source anchors: none, named entities only (`entity` = `default`), or entities **and** associations | `entity` |
| `-commenttext` | Put comment **text** in the model instead of only a source anchor | off |
| `-excludepath <glob>` | Skip files whose path matches the glob. Can be repeated. | none |
| `-useMissingPackage` | Put stubs without a known package into a `<Missing Package>` | off |

## Java resolution

| Option | Description |
|---|---|
| `-cp <classpath>` | Classpath (separator `:` on Unix, `;` on Windows) used to resolve types from libraries |
| `-autocp <dir>` | Add every `*.jar` found recursively under `<dir>` to the classpath |
| `-filecp <file>` | Add the jars listed in `<file>` (absolute paths) to the classpath |
| `-1.4`, `-5`, `-8`, `-11`, `-17`, `-21`, … | Java language level of the parsed code. Old versions accept both `-1.x` and `-x`. Defaults to the latest version supported by the bundled JDT (Java 23 at the time of writing). |
| `-encoding <name>` | Encoding of the source files (default `UTF-8`) |
| `-sysLibPath <path>` | System library JDT should use (for example `rt.jar` for Java ≤ 8). By default it is the JVM running VerveineJ. |
| `-jdkMode` | **Must** be set when you build a model of the JDK itself |

## Behaviour

| Option | Description |
|---|---|
| `-strict` | Stop at the first error instead of logging and skipping the file |
| `-debugging` | Extra tracing, for example on export errors |
| `-h` | Print usage and exit |

## Known quirks

?> The `-h` text is maintained by hand and has drifted from the code in a few places:
- it says `-format` defaults to `MSE`, while the code defaults to **JSON**;
- it lists `-summary`, which is **not** recognised by the parser (it throws "Unrecognized option").

Fixing these is a good small first contribution.

## Examples

```bash
java -jar VerveineJ.jar -autocp ~/.m2/repository -17 -o model.json src/main/java
```

```bash
java -jar VerveineJ.jar -format mse -anchor assoc -excludepath "**/generated/**" src
```
