By default _Saber_ creates a __new__ service instance for other dependant services. Also it affects an explicit retrieving of a service via a container getter.

To change this behaviour and make a service to be __reused__ by its container - annotate it with `@saber.cached`:
```swift
// @saber.scope(App)
// @saber.cached
class MySingletonService {}
```

Note that storing a service inside a container, used from multiple threads, can drive to race conditions or even crashes. So please take a look at a section about [thread-safety](Thread-safety).

# Example

Imagine there're two services: `ProductManager` and `UserManager`. Both of them have a dependency: `NetworkManager`:

```swift
// @saber.scope(App)
class ProductManager {

    // @saber.inject
    init(networkManager: NetworkManager) {
        // ...
    }
}

// @saber.scope(App)
class UserManager {

    // @saber.inject
    init(networkManager: NetworkManager) {
        // ...
    }
}
```

So to make them use the __same__ instance of `NetworkManager`, just annotate it with `@saber.cached`:

```swift
// @saber.scope(App)
// @saber.cached
class NetworkManager {}
```