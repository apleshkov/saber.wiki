# Thread-safety

```swift
// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.threadSafe
protocol AppContaining {}

// @saber.scope(App)
// @saber.cached
class NetworkManager {
}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    private let lock = NSRecursiveLock()

    private var cached_networkManager: PseudoTest.NetworkManager?

    internal init() {
    }

    internal var networkManager: PseudoTest.NetworkManager {
        self.lock.lock()
        defer { self.lock.unlock() }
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