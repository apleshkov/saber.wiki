# Method Injections

```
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

```
internal class AppContainer: AppContaining {

    internal init() {
    }

    ...

    internal var networkManager: PseudoTest.NetworkManager {
        let networkManager = self.makeNetworkManager()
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