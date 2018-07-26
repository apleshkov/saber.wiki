# Handling Injections

```swift
// @saber.scope(App)
class NetworkManager {
    
    // @saber.inject
    var userStorage: UserStorage? = nil
    
    // @saber.didInject
    func didInject() {
        print("injected")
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
        networkManager.userStorage = self.userStorage
        networkManager.didInject()
    }

}
```