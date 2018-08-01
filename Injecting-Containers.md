_Saber_ supports an injection of containers to your services. It could be [parent](Container-Inheritance) containers or even a container which a service belongs to.

```swift
// @saber.container(AppContainer)
// @saber.scope(App)
protocol AppContaining {
}

// MARK: Service

// @saber.scope(App)
// @saber.cached
class Foo {

    // @saber.inject
    unowned var appContainer: AppContainer!
    // ^ avoiding a ref cyclic
}
```