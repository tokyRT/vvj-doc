# Debugging

## Make failures loud: `-strict`

By default, an exception in a visitor is **logged and skipped**:

```text
WARNING: *** VisitorInvocRef:312 got exception while processing file: src/Foo.java
```

The log names the visitor and line, which is often enough to start. When you need a stack trace and a breakpoint, add `-strict` so the exception propagates.

## Run under a debugger

**From the IDE**, the simplest way is to write or reuse a **test** that parses the problem code, then debug that test. You get the full model in memory to inspect.

**From the command line**:

```bash
./gradlew app:run --debug-jvm --args="-strict path/to/src"
```

Then attach your IDE's remote debugger to port 5005.

## Full stack traces

The JVM sometimes drops stack traces of exceptions thrown repeatedly ("OmitStackTraceInFastThrow"). To force full traces, add these VM options. They make the run **very slow**, so use them for debugging only:

```text
-XX:-OmitStackTraceInFastThrow -Xint
```

## `-debugging`

`-debugging` turns on extra tracing. It is used, for example, to print details of an `UnknownElementError` at export time, which happens when an entity refers to another entity that is not in the repository.

## Narrow the problem

1. Reproduce on the real project with `-strict`.
2. Use the stack trace to find the visitor and the file.
3. Copy the **smallest** part of that file that still fails into `app/src/test/resources/<topic>/`.
4. Write a failing test, fix it, and keep the test.

## Inspect the output

```bash
./gradlew app:run --args="-prettyPrint -anchor assoc -o /tmp/out.json src/test/resources/inner"
```

`-prettyPrint` makes the JSON readable. `-anchor assoc` also adds source positions to associations, which helps you see which line produced an invocation or access.
