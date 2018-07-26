# Property Injections

```swift
// @saber.scope(App)
class NetworkManager {
    
    // @saber.inject
    var userStorage: UserStorage!
}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    internal init() {
    }

    ...

    internal var networkManager: PseudoTest.NetworkManager {
        let networkManager = self.makeNetworkManager()
        self.injectTo(networkManager: networkManager)
        return networkManager
    }

    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager()
    }

    private func injectTo(networkManager: PseudoTest.NetworkManager) {
        networkManager.userStorage = self.userStorage // HERE!
    }

}
```