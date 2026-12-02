# Glossary

| Term | Meaning |
|---|---|
| **AST** | Abstract Syntax Tree. JDT produces one per `.java` file, rooted at a `CompilationUnit`. |
| **Association** | A Famix relationship entity: `Inheritance`, `Implementation`, `Invocation`, `Access`, `Reference`, `EntityTyping`, `Concretization`… |
| **Binding** | A JDT object (`ITypeBinding`, `IMethodBinding`, `IVariableBinding`, `IPackageBinding`) that identifies a Java element. VerveineJ uses bindings as keys in `EntityDictionary`. |
| **Candidate** | The method(s) an `Invocation` may call. With polymorphism there can be several. |
| **Concretization** | The link between a generic type parameter (`T`) and the actual type argument (`String` in `List<String>`). |
| **Context stack** | `EntityStack`: the current package → type → method during a visit. |
| **Def visitor** | A visitor in `visitors/defvisitors`. It creates entities. |
| **EntityDictionary** | The factory and registry that maps bindings to Famix entities. |
| **Fame / FM3** | Meta-metamodel and library used to define Famix and to (de)serialise models. |
| **FameJava** | The Java implementation of Fame (`org.moosetechnology:fame-java`). |
| **Famix / FamixJava** | Metamodel family of Moose / its Java flavour. |
| **Fixture** | A small Java project in `app/src/test/resources/` used as test input. |
| **Implicit variable** | `this` and `super`, modelled as `ImplicitVariable` so their accesses can be recorded. |
| **JDT** | Eclipse Java Development Tools. Only `org.eclipse.jdt.core` (parser + compiler) is used. |
| **Moose** | The Pharo-based software analysis platform that consumes VerveineJ's output. |
| **MSE** | Moose's historic S-expression model file format. |
| **Parametric entity** | `ParametricClass`, `ParametricInterface` and `ParametricMethod`: generics in Famix. |
| **Ref visitor** | A visitor in `visitors/refvisitors`. It creates associations. |
| **Requestor** | `FamixRequestor`, the JDT callback that receives each parsed AST and runs the visitors. |
| **Source anchor** | `IndexedFileAnchor`: file name + start/end position of an entity or association. |
| **Stub** | An entity whose source was not parsed (JDK, libraries, missing code). `isStub = true`. |
| **Trait** | Famix interfaces in `famixtraits` (`TNamedEntity`, `TWithMethods`…) that describe capabilities shared by entities. |
