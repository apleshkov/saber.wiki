[Dependency Injection (DI) containers](https://en.wikipedia.org/wiki/Dependency_injection) or [Inversion of Control (IoC) containers](https://en.wikipedia.org/wiki/Inversion_of_control) allows to make an object graph, automates object composition and manages their lifecycle.

_Saber_ uses the term ["service"](Service) for "object".

There're __no__ limitations on how many containers and their services you want to declare.

To define a new container add a `protocol` and annotate it:
```swift
// @saber.container(AppContainer)
// @saber.scope(App)
protocol AppContaining {
}
```

After running _Saber_ you get a `AppContainer.saber.swift` file with a class named `AppContainer`, which conforms to `AppContaining`:
```swift
// NOTE: `internal` is used by default and can be changed via Saber configuration
internal class AppContainer: AppContaining {

    internal init() {
    }

}
```

To add a simple service just declare a `class`/`struct` and set its scope:
```swift
// @saber.scope(App)
class Foo {
}
```

Run _Saber_ and see how the container file has changed:
```swift
internal class AppContainer: AppContaining {

    internal init() {
    }

    // NOTE: that's the same `internal`
    internal var foo: Foo {
        let foo = self.makeFoo()
        return foo
    }

    // NOTE: a factory is always private for every service
    private func makeFoo() -> Foo {
        return Foo()
    }

}
```

Now `AppContainer` manages `Foo`:
- `Foo` can be retrieved outside the container via the `foo` property
- `Foo` can be used to resolve dependencies

Let's add another service named `Bar` and set `Foo` as its dependency:
```swift
// @saber.scope(App)
class Bar {

    // @saber.inject
    init(foo: Foo) {
        // ...
    }
}
```

Generated:
```swift
internal class AppContainer: AppContaining {

    internal init() {
    }

    internal var foo: Foo {
        let foo = self.makeFoo()
        return foo
    }

    internal var bar: Bar {
        let bar = self.makeBar()
        return bar
    }

    private func makeFoo() -> Foo {
        return Foo()
    }

    private func makeBar() -> Bar {
        return Bar(foo: self.foo) // injected!
    }

}
```

Now `AppContainer` manages `Bar` too and solves its dependency.

_Saber_ supports not only [initializer](Initializer-Injections), but also [property](Property-Injections) and [method](Method-Injections) (or setter) injections.

All container annotations:
* `@saber.container(Name)`: name of a generated container class (e.g. `@saber.container(AppContainer)`) and its filename: `%Name%.saber.swift` (e.g. `AppContainer.saber.swift`).
* `@saber.scope(ScopeName)`: name of a container scope (e.g. `@saber.scope(App)`). Every [service](Service) is attached to a container via the same annotation.
* `@saber.threadSafe`: [optional] makes a container [thread-safe](Thread-safety) when it comes to [cached services](Cached-Service).
* `@saber.dependsOn(A, B)`: [optional] comma-separated list of container [dependencies](Dependency) - other containers (e.g. `@saber.dependsOn(UserContainer, AppContainer)`).
* `@saber.externals(A, B)`: [optional] comma-separated list of container [externals](External) (e.g. `@saber.externals(Env, Analytics)`).
* `@saber.imports(A, B)`: [optional] comma-separated list of additional modules to import inside a generated container file (e.g. `@saber.imports(UIKit, Alamofire)`). `Foundation` is added by default.