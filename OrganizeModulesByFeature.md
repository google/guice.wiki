# Organize modules by feature, not by class type

Group bindings into features. Don't just make a `FiltersModule` that has
bindings for my classes that implement `Filter` in it, and a `GraphsModule` that
has all my classes that implement `Graph`, etc.

Preferably it should be possible to enable/disable an entire working feature by
simply installing or not installing a single module in the injector.

This is also known as "organize modules vertically, not horizontally".
