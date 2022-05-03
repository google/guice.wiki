# Bindings

_Overview of bindings in Guice_

A **binding** is an object that corresponds to an entry in the
[Guice map](MentalModel.md). You add new entries into the Guice map by creating
bindings.

## Creating Bindings

To create bindings, extend `AbstractModule` and override its `configure` method.
In the method body, call `bind()` to specify each binding. These methods are
type checked so the compiler can report errors if you use the wrong types. Once
you've created your modules, pass them as arguments to `Guice.createInjector()`
to build an injector, which can then be used to
[bootstrap your application](GettingStarted.md#guice-injectors).

Use modules to create [linked bindings](LinkedBindings),
[instance bindings](InstanceBindings), [@Provides methods](ProvidesMethods),
[provider bindings](ProviderBindings),
[constructor bindings](ToConstructorBindings) and
[untargetted bindings](UntargettedBindings).

## More Bindings

In addition to the bindings you specify the injector includes
[built-in bindings](BuiltInBindings). When a dependency is requested but not
found it attempts to create a [just-in-time binding](JustInTimeBindings). The
injector also includes bindings for the [providers](InjectingProviders) of its
other bindings.
