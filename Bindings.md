_Overview of bindings in Guice_

### Bindings

The injector's job is to assemble graphs of objects. You request an instance of
a given type, and it figures out what to build, resolves dependencies, and wires
everything together. To specify how dependencies are resolved, configure your
injector with bindings.

#### Creating Bindings

To create bindings, extend `AbstractModule` and override its `configure` method.
In the method body, call `bind()` to specify each binding. These methods are
type checked so the compiler can report errors if you use the wrong types. Once
you've created your modules, pass them as arguments to `Guice.createInjector()`
to build an injector.

Use modules to create [linked bindings](LinkedBindings.md),
[instance bindings](InstanceBindings.md),
[@Provides methods](ProvidesMethods.md),
[provider bindings](ProviderBindings.md),
[constructor bindings](ToConstructorBindings.md) and
[untargetted bindings](UntargettedBindings.md).

#### More Bindings

In addition to the bindings you specify the injector includes
[built-in bindings](BuiltInBindings.md). When a dependency is requested but not
found it attempts to create a [just-in-time binding](JustInTimeBindings.md). The
injector also includes bindings for the [providers](InjectingProviders.md) of
its other bindings.
