# Cached Service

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