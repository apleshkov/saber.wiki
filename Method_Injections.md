# Method Injections

```swift
// @saber.scope(App)
class NetworkManager {
    
    private var userStorage: UserStorage? = nil
    
    // @saber.inject
    func set(userStorage: UserStorage) {
        self.userStorage = userStorage
    }
}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    // ...

    internal var networkManager: PseudoTest.NetworkManager {
        let networkManager = self.makeNetworkManager()
        self.injectTo(networkManager: networkManager)
        return networkManager
    }

    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager()
    }

    private func injectTo(networkManager: PseudoTest.NetworkManager) {
        networkManager.set(userStorage: self.userStorage) // HERE!
    }

}
```