# Property Injections

```
// @saber.scope(App)
class NetworkManager {
    
    // @saber.inject
    var userStorage: UserStorage!
}
```

Generated:

```
internal class AppContainer: AppContaining {

    internal init() {
    }

    internal var userStorage: PseudoTest.UserStorage {
        let userStorage = self.makeUserStorage()
        return userStorage
    }

    internal var networkManager: PseudoTest.NetworkManager {
        let networkManager = self.makeNetworkManager()
        self.injectTo(networkManager: networkManager)
        return networkManager
    }

    private func makeUserStorage() -> PseudoTest.UserStorage {
        return PseudoTest.UserStorage()
    }

    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager()
    }

    private func injectTo(networkManager: PseudoTest.NetworkManager) {
        networkManager.userStorage = self.userStorage
    }

}
```