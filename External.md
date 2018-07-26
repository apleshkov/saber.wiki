# External

In case you want to configure a container with some external dependencies.

```swift
class AppExternals {
    
    let analytics: Analytics = Analytics()
    
    var fileStorage: FileStorage {
        return FileStorage()
    }
    
    func environment() -> Env {
        return Env()
    }
}

// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.externals(AppExternals)
protocol AppContaining {}

// @saber.scope(App)
class NetworkManager {
    
    // @saber.inject
    var analytics: Analytics? = nil
    
    // @saber.inject
    func set(fileStorage: FileStorage) {
        // ...
    }
    
    init(env: Env) {
        // ...
    }
}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    internal let appExternals: AppExternals

    internal init(appExternals: AppExternals) {
        self.appExternals = appExternals
    }

    internal var networkManager: NetworkManager {
        let networkManager = self.makeNetworkManager()
        self.injectTo(networkManager: networkManager)
        return networkManager
    }

    private func makeNetworkManager() -> NetworkManager {
        return NetworkManager(env: self.appExternals.environment())
    }

    private func injectTo(networkManager: NetworkManager) {
        networkManager.analytics = self.appExternals.analytics
        networkManager.set(fileStorage: self.appExternals.fileStorage)
    }

}
```