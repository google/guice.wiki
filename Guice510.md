### Guice 5.1.0

Released Jan, 24th, 2022.

#### Maven

Guice:

```xml
<dependency>
  <groupId>com.google.inject</groupId>
  <artifactId>guice</artifactId>
  <version>5.1.0</version>
</dependency>
```

Extensions:

```xml
<dependency>
  <groupId>com.google.inject.extensions</groupId>
  <artifactId>guice-${extension}</artifactId>
  <version>5.1.0</version>
</dependency>
```

#### Downloads

*   Guice:
    [guice-5.1.0.jar](http://search.maven.org/remotecontent?filepath=com/google/inject/guice/5.1.0/guice-5.1.0.jar)
*   Guice extensions are all directly downloadable
    [from this search page](https://search.maven.org/search?q=g:com.google.inject.extensions%20AND%20v:5.1.0).
    Just click on the "jar" link for the appropriate extension.

#### Docs

*   [API documentation](https://google.github.io/guice/api-docs/5.1.0/javadoc/index.html)
*   [API Changes from 5.0.1 to 5.1.0, by JDiff](http://google.github.io/guice/api-docs/5.1.0/api-diffs/index.html)

#### Changes since Guice 5.0.1

This minor release adds support for Java 17.

##### Details

See https://github.com/google/guice/compare/5.0.1...5.1.0 for a complete list of
changes.

###### Guice Core

-   Java 17 support: updated asm version and fixed unsafe class defining to work
    with Java 17.
-   Support `TYPE_USE` type `@Nullable` annotations.
-   Improved multibinding to avoid unnecessary linked binding.
-   Added API to access `InterceptorBindings` in SPI.
-   Removed `COMPLETE` option for `guice_include_stack_traces` flag.

###### AssistedInject

-   Fixed JDK17+ private lookup behavior.

###### Dagger Adapter

-   Instantiate modules if necessary in `DaggerAdapter`.

###### Servlet

-   Fixed bug in `UriEncoder` that interpreted and stripped numeric prefixes.

#### Migrating from 5.0.1

See the
[JDiff change report](http://google.github.io/guice/api-docs/5.1.0/api-diffs/index.html)
for complete details.
