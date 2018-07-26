# Inject Only

In case you don't control the creation of a service.

```swift
// @saber.scope(App)
// @saber.injectOnly
class NetworkManager {
    
    // @saber.inject
    var userStorage: UserStorage? = nil
}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    // ...

    internal func injectTo(networkManager: PseudoTest.NetworkManager) {
        networkManager.userStorage = self.userStorage
    }

}
```

## Usage

```swift
AppContainer().injectTo(networkManager: NetworkManager())
```