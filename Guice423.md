### Guice 4.2.3

Released March, 19th, 2020.

#### Maven

Guice:

```xml
<dependency>
  <groupId>com.google.inject</groupId>
  <artifactId>guice</artifactId>
  <version>4.2.3</version>
</dependency>
```

Guice (No AOP):

```xml
<dependency>
  <groupId>com.google.inject</groupId>
  <artifactId>guice</artifactId>
  <version>4.2.3</version>
  <classifier>no_aop</classifier>
</dependency>
```

Extensions:

```xml
<dependency>
  <groupId>com.google.inject.extensions</groupId>
  <artifactId>guice-${extension}</artifactId>
  <version>4.2.3</version>
</dependency>
```

#### Downloads

*   Guice:
    [guice-4.2.3.jar](http://search.maven.org/remotecontent?filepath=com/google/inject/guice/4.2.3/guice-4.2.3.jar)
*   Guice (No AOP):
    [guice-4.2.3-no_aop.jar](http://search.maven.org/remotecontent?filepath=com/google/inject/guice/4.2.3/guice-4.2.3-no_aop.jar)
*   Guice extensions are all directly downloadable
    [from this search page](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.google.inject.extensions%22%20AND%20v%3A%224.2.3%22).
    Just click on the "jar" link for the appropriate extension.

#### Docs

*   [API documentation](https://google.github.io/guice/api-docs/4.2.3/javadoc/index.html)
*   [API Changes from 4.2.2 to 4.2.3, by JDiff](http://google.github.io/guice/api-docs/4.2.3/api-diffs/changes.html)

#### Changes since Guice 4.2.2

-   Java14 support (updated asm).
-   Added `Injector.getElements` API, to expose all Element SPI types from the
    Injector.
-   Added `Injector.getAllMembersInjectorInjectionPoints` API, to expose
    injection points created by arbitrary members injection.
-   Added `getAlternateKeys` to Multibinder SPI types (`MultibinderBinding`,
    `MapBinderBinding`, `OptionalBinderBinding`), to explicitly list the other
    keys these bindings are available as.
-   Scan for (and bind) @Provides-like methods in a consistent ordering, rather
    than relying on the non-deterministic Class.getDeclaredMembers ordering.
-   Update `DaggerAdapter` to work with newer dagger code.
-   Fixed a
    [subtle bug](https://github.com/google/guice/commit/f8cc1718a33a868e9951f7d3d6b4f74d8b1a1548)
    with eager singleton evaluation.
-   Updated `@RequestScope`'s scope annotation to the JSR330 `@Scope`, so it can
    be reused by non-Guice DI systems.
-   Clarified the error message when an injectable constructor is missing.
-   Add deprecated overloads to various `Modules` methods, to make it clearer
    when calling them is unnecessary.
-   Added factory methods to `Modules` for common Binder configuration methods,
    to make it easier to configure them.
