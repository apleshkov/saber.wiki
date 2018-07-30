Every service is a `class` or `struct` and can be attached to a needed [container](Container) via _scope_ (see the [container section](Container)).

A service may depend on other services and its container can inject such dependencies via:
- a service [initializer](Initializer-Injections)
- a service [properties](Property-Injections)
- a service [instance methods](Method-Injections)

It's possible to mark an injection as ["lazy"](Lazy-Injections) to its creation.

Also see about [providers](Provider) in case you don't "own" a class (e.g. it's a third-party class), but want to use it as a dependency.

All service annotations:
- `@saber.scope(ScopeName)`: associates a service with a corresponding [container](Container) (only one container for each service).
- `@saber.cached`: a ["cached"](Cached-Service) service __instance__ is reusable.
- `@saber.injectOnly`: tells _Saber_ to generate an [injector only](Inject-Only). It's useful if you don't control a service creation (e.g. view controllers from storyboards), but still want to inject dependencies there.
- `@saber.bindTo(TypeName)`: helps to make some dependencies abstract (more info in a corresponding [section](Binder)).