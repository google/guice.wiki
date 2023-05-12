### Guice 6.0.0

Pre-release rc2 released May 4th, 2023.

#### Maven

Guice:

```xml
<dependency>
  <groupId>com.google.inject</groupId>
  <artifactId>guice</artifactId>
  <version>6.0.0</version>
</dependency>
```

Extensions:

```xml
<dependency>
  <groupId>com.google.inject.extensions</groupId>
  <artifactId>guice-${extension}</artifactId>
  <version>6.0.0</version>
</dependency>
```

#### Downloads

*   Guice:
    [guice-6.0.0.jar](http://search.maven.org/remotecontent?filepath=com/google/inject/guice/6.0.0/guice-6.0.0.jar)
*   Guice extensions are all directly downloadable
    [from this search page](https://search.maven.org/search?q=g:com.google.inject.extensions%20AND%20v:6.0.0).
    Just click on the "jar" link for the appropriate extension.

#### Docs

*   [API documentation](https://google.github.io/guice/api-docs/6.0.0/javadoc/index.html)
*   [API Changes from 5.1.0 to 6.0.0, by JDiff](http://google.github.io/guice/api-docs/6.0.0/api-diffs/index.html)

#### Changes since Guice 5.1.0

##### JEE Jakarta Transition

Guice 6.0 adds support for `jakarta.inject`, the new namespace for the
[JSR330](https://jcp.org/en/jsr/detail?id=330) spec (after the javax -> jakarta
JEE transition). The following links talk more about the jakarta transition:
[Jarkata EE blog post](https://jakarta.ee/blogs/javax-jakartaee-namespace-ecosystem-progress/),
[Eclipse Foundation blog post](https://eclipse-foundation.blog/2019/05/03/jakarta-ee-java-trademarks/),
[Jakarta EE Wikipedia article](https://en.wikipedia.org/wiki/Jakarta_EE),
[Oracle blog post](https://blogs.oracle.com/javamagazine/post/transition-from-java-ee-to-jakarta-ee)

Guice 6.0 is being released alongside
[Guice 7.0](Guice700) and is intended to
help users migrate their code to the jakarta namespace. Guice 6.0 continues to
fully support the `javax.inject` namespace while also mostly supporting the
`jakarta.inject` namespace. The only part of Guice 6.0 that doesn't support
`jakarta.inject` are the `bind(..).toProvider` methods. Those methods still
require `javax.inject` or `com.google.inject` Providers.

The Guice 6.0 servlet & persist extensions only support the `javax.servlet` and
`javax.persistence` namespaces respectively. If compatibility with
`jakarta.servlet` or `jakarta.persistence` is required, use Guice 7.0.

Guice 7.0 removes support for `javax.inject`, `javax.servlet` and
`javax.persistence`. Other than the namespace changes, Guice 6.0 & Guice 7.0 are
identical.

Guice 6.0 can help with incremental migrations to the `jakarta.inject`
namespace, by incrementally replacing `javax.inject` references to
`jakarta.inject`. This works everywhere, except for code where a jakarta
`Provider` is passed to `bind(..).toProvider`. Any one of the following options
can be used to workaround the `toProvider` issue.

1.  Update to Guice 7.0 instead. Guice 7.0 fully supports `jakarta.inject` (but
    does not have support for `javax.inject` anymore).
2.  Change the provider implementation to instead implement
    `com.google.inject.Provider` (which works in both 6.0 & 7.0).
3.  Change the provider implementations to instead be `@Provides` methods, or
    add a wrapper `@Provides` method that delegates to the actual provider.
4.  Call `bind(..).toProvider(Providers.guicify(myJakartaProvider))`. The
    [guicify](https://google.github.io/guice/api-docs/6.0.0/javadoc/com/google/inject/util/Providers.html#guicify\(jakarta.inject.Provider\))
    method will adapt a jakarta provider instance to a
    `com.google.inject.Provider`. This only works if binding a Provider
    *instance*. It will not work for binding provider classes, type literals, or
    keys. If using this approach, it's best to revert the `guicify` calls when
    later updating to Guice 7.0, because they otherwise mask the actual provider
    implementation (which can be accessed through the Guice SPI's
    [`ProviderInstanceBinding.getUserSuppliedProvider`](https://google.github.io/guice/api-docs/6.0.0/javadoc/com/google/inject/spi/ProviderInstanceBinding.html#getUserSuppliedProvider\(\))).

Note that even though Guice 6.0's `toProvider` methods don't support jakarta
providers, Guice 6.0 *can inject* `jakarta.inject.Provider`.

##### Details

See https://github.com/google/guice/compare/5.1.0...6.0.0 for a complete
list of changes.

###### Guice Core

*   Adds `jakarta.inject` support.
    ([#1630](https://github.com/google/guice/issues/1630),
    [#1679](https://github.com/google/guice/issues/1679),
    [#1490](https://github.com/google/guice/issues/1490),
    [#1383](https://github.com/google/guice/issues/1383), with significant
    advice & help from many people)
*   Support Java 21 (via updating ASM to 9.5 and other changes).
    ([#1671](https://github.com/google/guice/issues/1671),
    [#1657](https://github.com/google/guice/issues/1657),
    [#1654](https://github.com/google/guice/issues/1654))
*   Improve AOP support on JVMs such as Azul.
    ([#1672](https://github.com/google/guice/issues/1672), with significant help
    from [@mcculls](https://github.com/mcculls) and
    [@alsemenov](https://github.com/alsemenov))
*   Fix a deadlock or crash associated with recursively loading just-in-time
    bindings. ([#1633](https://github.com/google/guice/issues/1633),
    [#785](https://github.com/google/guice/issues/785),
    [#1389](https://github.com/google/guice/issues/1389),
    [#1394](https://github.com/google/guice/issues/1394), with significant help
    from [@swankjesse](https://github.com/swankjesse) and
    [@PaulFridrick](https://github.com/PaulFridrick))
*   Make `PrivateModule.binder()` non-private, to allow subclass customization,
    such as calling `skipSources`.
    ([#1569](https://github.com/google/guice/issues/1569),
    [#1525](https://github.com/google/guice/issues/1525), by
    [@visi](https://github.com/visi))
*   Fix an endloop loop (that can OOM) in singleton lock cycle detection.
    ([#1635](https://github.com/google/guice/issues/1635),
    [#1510](https://github.com/google/guice/issues/1510), with significant help
    from [@trancexpress](https://github.com/trancexpress) and
    [@gvisco](https://github.com/gvisco))
*   Fix tests to pass on Windows, despite the different line separator.
    ([#1213](https://github.com/google/guice/issues/1213))
*   Improvements to OSGi metadata.
    ([#1173](https://github.com/google/guice/issues/1173),
    [#1050](https://github.com/google/guice/issues/1050),
    [#1049](https://github.com/google/guice/issues/1049),
    [#1708](https://github.com/google/guice/issues/1708) by
    [@mcculls](https://github.com/mcculls),
    [@kenwenzel](https://github.com/kenwenzel), and
    [@HannesWell](https://github.com/HannesWell))
*   Mark the JSR305 dependency as optional (since it's not required at runtime).
    ([#1172](https://github.com/google/guice/issues/1172), by
    [@mcculls](https://github.com/mcculls))
*   Fix `Binder.requestInjection(TypeLiteral<T>, T)` to use the `TypeLiteral`.
    ([#1071](https://github.com/google/guice/issues/1071), by
    [@jedediah](https://github.com/jedediah))
*   Honor scoping annotations on concrete types when provisioned by their
    `@ProvidedBy` annotation
    ([#251](https://github.com/google/guice/issues/251),
    [#1319](https://github.com/google/guice/issues/1319))
*   Add a way to tell if a class is "enhanced" by Guice, and retrieve the
    original class. ([#1340](https://github.com/google/guice/issues/1340),
    [#187](https://github.com/google/guice/issues/187))
*   Ensure the order of `bind(...)` statements does not matter when referring to
    JIT bindings. ([#700](https://github.com/google/guice/issues/700),
    [#1650](https://github.com/google/guice/issues/1650), with significant help
    from [@nineninesevenfour](https://github.com/nineninesevenfour))
*   Implement `Matcher.and` and `Matcher.or` as default methods directly in
    `Matcher`, so that the `AbstractMatcher` subclass isn't required.
    ([#1716](https://github.com/google/guice/issues/1716),
    [#1177](https://github.com/google/guice/issues/1177), by
    [@kashike](https://github.com/kashike))
*   Mark the error_prone_annotations dependency as optional.
    ([#1739](https://github.com/google/guice/issues/1739), by
    [@HannesWell](https://github.com/HannesWell))

###### Servlet

*   Fix an NPE if `contextPath` is null
    ([#1656](https://github.com/google/guice/issues/1656),
    [#1655](https://github.com/google/guice/issues/1655), by
    [@kurtseebauer](https://github.com/kurtseebauer))

###### Persist

Persist had a number of changes, some of which are backwards incompatible.
Notably: injection of `EntityManager` no longer implicitly starts a unit of work
(because this led to leaks). Users can opt-in to the legacy behavior by
constructing the
[`JpaPersistModule`](https://google.github.io/guice/api-docs/6.0.0/javadoc/com/google/inject/persist/jpa/JpaPersistModule.html#%3Cinit%3E\(java.lang.String,com.google.inject.persist.jpa.JpaPersistOptions\))
with a
[`JpaPersistOptions`](https://google.github.io/guice/api-docs/6.0.0/javadoc/com/google/inject/persist/jpa/JpaPersistOptions.html)
that sets
[`setAutoBeginWorkOnEntityManagerCreation`](https://google.github.io/guice/api-docs/6.0.0/javadoc/com/google/inject/persist/jpa/JpaPersistOptions.Builder.html#setAutoBeginWorkOnEntityManagerCreation\(boolean\))
to true.

*   EntityManager provisioning no longer automatically starts a unit of work.
    ([#739](https://github.com/google/guice/issues/739),
    [#997](https://github.com/google/guice/issues/997),
    [#730](https://github.com/google/guice/issues/730),
    [#985](https://github.com/google/guice/issues/985),
    [#959](https://github.com/google/guice/issues/959),
    [#731](https://github.com/google/guice/issues/731))
*   Ignore multiple start/stop calls, rather than throwing an exception.
    ([#1214](https://github.com/google/guice/issues/1214),
    [#972](https://github.com/google/guice/issues/972),
    [#598](https://github.com/google/guice/issues/598), by
    [@chrisparton1991](https://github.com/chrisparton1991))
*   Support manually initiated rollbacks.
    ([#1137](https://github.com/google/guice/issues/1137),
    [#1136](https://github.com/google/guice/issues/1136), by
    [@Vogel612](https://github.com/Vogel612))
*   Don't wrap Object-defined methods (e.g: toString, finalize, equals,
    hashCode) in transactions.
    ([#958](https://github.com/google/guice/issues/958),
    [#788](https://github.com/google/guice/issues/788), by
    [@andresviedma](https://github.com/andresviedma))
