# Provider

In case there's a dependency from not your own code.

```swift
// @saber.scope(App)
class LoggerProvider {
    
    // @saber.provider
    func provide() -> ConsoleLogger {
        return ConsoleLogger()
    }
}

// @saber.scope(App)
class NetworkManager {
    
    init(logger: ConsoleLogger) {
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

    internal var loggerProvider: PseudoTest.LoggerProvider {
        let loggerProvider = self.makeLoggerProvider()
        return loggerProvider
    }

    internal var consoleLogger: PseudoTest.ConsoleLogger {
        let consoleLogger = self.makeConsoleLogger()
        return consoleLogger
    }

    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager(logger: self.consoleLogger)
    }

    private func makeLoggerProvider() -> PseudoTest.LoggerProvider {
        return PseudoTest.LoggerProvider()
    }

    private func makeConsoleLogger() -> PseudoTest.ConsoleLogger {
        let provider = self.loggerProvider
        return provider.provide()
    }

}
```