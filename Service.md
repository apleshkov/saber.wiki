# Service

Every service is a `class` or `struct` and can be attached to a needed [container](Container) via _scope_ (see the [container section](Container)).

A service may depend on other services and its container can inject such dependencies via:
- a service [initializer](Initializer_Injections)
- a service [properties](Property_Injections)
- a service [instance methods](Method_Injections)

It's possible to mark an injection as ["lazy"](Lazy_Injections) to postpone a dependency creation by a container.

You can mark a service as ["cached"](Cached_Service) to use the only one instance.

Mark a service as ["inject_only"](Inject_Only) in case you don't control its creation (e.g. a `UIViewController` from a Storyboard), but still want to inject dependencies there.

Use [bindings](Binder) if you want to keep some dependencies as abstract as possible.

See about [providers](Provider) in case you don't "own" a class (e.g. it's a third-party class), but want to use it as a dependency.