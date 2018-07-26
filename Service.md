# Service

Could be `class` or `struct`.

## Simple

```swift
// @saber.scope(App)
// ^ scope
class NetworkManager {}
```

Generated:

```swift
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