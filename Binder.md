# Binder

In case you want to keep a dependency abstract.

```swift
protocol Logging {
    
    func log(_ message: String)
}

// @saber.scope(App)
// @saber.bindTo(Logging)
class ConsoleLogger: Logging {
    
    func log(_ message: String) {
        print(message)
    }
}

// @saber.scope(App)
class NetworkManager {
    
    init(logger: Logging) {
        // ...
    }
}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    internal init() {
    }

    internal var networkManager: PseudoTest.NetworkManager {
        let networkManager = self.makeNetworkManager()
        return networkManager
    }

    internal var consoleLogger: PseudoTest.ConsoleLogger {
        let consoleLogger = self.makeConsoleLogger()
        return consoleLogger
    }

    internal var logging: Logging {
        return self.consoleLogger
    }

    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager(logger: self.logging)
    }

    private func makeConsoleLogger() -> PseudoTest.ConsoleLogger {
        return PseudoTest.ConsoleLogger()
    }

}
```