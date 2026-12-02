# Visitors & the EntityDictionary

Almost every change to VerveineJ touches two abstractions: a **visitor** (which reads the AST) and the **`EntityDictionary`** (which creates and finds Famix entities). This page explains how they fit together.

## JDT basics you need

JDT turns each `.java` file into a tree of `ASTNode`s rooted at a `CompilationUnit`. You walk it with an `ASTVisitor`:

```java
public boolean visit(MethodDeclaration node) { /* called on the way down */ return true; /* true = visit children */ }
public void endVisit(MethodDeclaration node) { /* called on the way up */ }
```

Because VerveineJ enables **binding resolution**, most nodes can tell you *what they refer to*:

| Call | Returns |
|---|---|
| `typeDecl.resolveBinding()` | `ITypeBinding` for the declared type |
| `methodDecl.resolveBinding()` | `IMethodBinding` |
| `methodInvocation.resolveMethodBinding()` | The `IMethodBinding` of the **called** method |
| `expression.resolveTypeBinding()` | The static type of an expression |
| `simpleName.resolveBinding()` | Whatever the name refers to: variable, type, method… |

A binding is **the identity of a Java element**. A declaration and all its uses share the same binding, even across files, and that is how VerveineJ connects them.

!> Bindings can be `null` when the classpath is incomplete or the code does not compile. VerveineJ code is full of `if (bnd == null)` checks and fallbacks (`StubBinding`, lookup by name). Always handle the `null` case.

?> **Tip:** to find out which `ASTNode` class matches a piece of Java syntax, use the *AST View* plugin in Eclipse, or print `node.getClass()` and `node.toString()` while debugging.

## The two families of visitors

```mermaid
flowchart TB
    subgraph def["defvisitors: create entities"]
        PD[VisitorPackageDef<br/>Package] --> CMD[VisitorClassMethodDef<br/>Class, Interface, Enum, Method, …]
        CMD --> VD[VisitorVarsDef<br/>Attribute, Parameter, LocalVariable]
        VD --> CO[VisitorComments<br/>Comment]
    end
    subgraph ref["refvisitors: create associations"]
        IR[VisitorInheritanceRef<br/>Inheritance, Implementation] --> TR[VisitorTypeRefRef<br/>Reference, EntityTyping]
        TR --> AR[VisitorAccessRef<br/>Access]
        AR --> IV[VisitorInvocRef<br/>Invocation]
        IV --> AN[VisitorAnnotationRef<br/>AnnotationInstance]
        AN --> EX[VisitorExceptionRef<br/>declared / thrown / caught exceptions]
    end
    def --> ref
```

- `VisitorPackageDef` extends `ASTVisitor` directly.
- All the other visitors extend **`GetVisitedEntityAbstractVisitor`**. This base class provides `visitTypeDeclaration`, `visitMethodDeclaration` and similar methods. They **find the Famix entity** for the node being visited and **push it on the context stack**, so subclasses always know "where they are".

## The context stack (`EntityStack`)

During a visit, `context` holds the chain *package → type → method* you are currently in:

```java
Method meth = (Method) context.topMethod();   // the enclosing method, or null
TType  type = context.topType();              // the enclosing class/interface/enum
TNamedEntity owner = context.top();           // whatever is on top
```

Every `visit(X)` that pushes must have a matching `endVisit(X)` that pops. A missing `endVisit` corrupts the context for the rest of the file, which shows up as entities attached to the wrong owner.

## The `EntityDictionary`

`EntityDictionary` is the **only** place that should create Famix entities. It keeps two maps:

```java
Map<IBinding, TNamedEntity> keyToEntity;   // binding → Famix entity
Map<TNamedEntity, IBinding> entityToKey;   // reverse
```

### Naming conventions

| Prefix | Meaning | Example |
|---|---|---|
| `ensureFamixXxx(binding, …)` | **Find or create**. If the binding is known, return the existing entity; otherwise create it, register it and add it to the repository. | `ensureFamixClass`, `ensureFamixMethod`, `ensureFamixAttribute` |
| `getFamixXxx(…)` | **Find only**. Returns `null` when the entity does not exist. | `getFamixClass`, `getFamixPackageDefault` |
| `addFamixXxx(…)` / `createFamixXxx(…)` | Create a new **association**. | `addFamixInvocation`, `addFamixAccess`, `createFamixThrownException` |
| `referredType(…)` | Turn a JDT `Type` node or `ITypeBinding` into the right Famix type: class, parametric class, primitive, type parameter, stub… | used everywhere in ref visitors |
| `addSourceAnchor(entity, node)` | Attach file and position info | |
| `getEntityByKey(binding)` | Raw lookup | |

### A real example: exceptions

This excerpt from `VisitorExceptionRef` is typical of a reference visitor:

```java
public boolean visit(MethodDeclaration node) {
    Method fmx = visitMethodDeclaration(node);          // base class: find the Method, push it on the context
    if (fmx != null) {
        for (Type excep : (List<Type>) node.thrownExceptionTypes()) {
            TThrowable excepFmx = dico.asException(
                    dico.referredType(excep, (ContainerEntity) context.topType(), true, true));
            dico.createFamixDeclaredException(fmx, excepFmx);   // add the association
        }
        return super.visit(node);                       // keep visiting the body
    }
    return false;
}

@Override
public void endVisit(MethodDeclaration node) {
    endVisitMethodDeclaration(node);                   // pop the context
}
```

The usual recipe:

1. **Find where you are**: `visitXxxDeclaration` / `context.topXxx()`.
2. **Resolve** what the node refers to: `resolveBinding()` → `dico.referredType` / `ensureFamix…`.
3. **Create** the entity or association through `dico`.
4. Optionally **anchor** it to the source (`addSourceAnchor` / `addAssociationSourceAnchor`, which respects `-anchor`).
5. **Pop** in `endVisit`.

## Reading options inside a visitor

Every visitor receives the `VerveineJOptions` object (`options` field in `GetVisitedEntityAbstractVisitor`):

```java
if (options.withLocals()) { … }          // -alllocals
if (options.commentsAsText()) { … }      // -commenttext
if (options.withAnchors(AnchorOptions.assoc)) { … }
```

You'll use this in [Your first feature](guides/first-feature.md).
