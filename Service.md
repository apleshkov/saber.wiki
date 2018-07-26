# Service

A brick of a container: `class` or `struct`.

## Simple

```
// @saber.scope(App)
// ^ scope
class NetworkManager {}
```

Generated:

```
internal class AppContainer: AppContaining {

    internal init() {
    }

    // Accessor to a service
    internal var networkManager: PseudoTest.NetworkManager {
        let networkManager = self.makeNetworkManager()
        return networkManager
    }

    // Making a service, uses a default initializer if none declared
    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager()
    }

}
```

## Cached

```
// @saber.scope(App)
// @saber.cached
class NetworkManager {}
```

Generated:

```
internal class AppContainer: AppContaining {

    private var cached_networkManager: PseudoTest.NetworkManager?

    internal init() {
    }

    internal var networkManager: PseudoTest.NetworkManager {
        if let cached = self.cached_networkManager { return cached }
        let networkManager = self.makeNetworkManager()
        self.cached_networkManager = networkManager
        return networkManager
    }

    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager()
    }

}
```