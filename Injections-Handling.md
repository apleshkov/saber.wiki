# Handling Injections

Works __only__ if there're property or method injections.

```swift
// @saber.scope(App)
class NetworkManager {
    
    // @saber.inject
    var userStorage: UserStorage? = nil
    
    // @saber.didInject
    func postInit() {
        print("injected")
    }
}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    // ...

    internal var networkManager: NetworkManager {
        let networkManager = self.makeNetworkManager()
        self.injectTo(networkManager: networkManager)
        return networkManager
    }

    private func makeNetworkManager() -> NetworkManager {
        return NetworkManager()
    }

    private func injectTo(networkManager: NetworkManager) {
        networkManager.userStorage = self.userStorage
        networkManager.postInit() // HERE!
    }

}
```