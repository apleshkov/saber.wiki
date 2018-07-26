# Dependency

## App

```swift
// @saber.container(AppContainer)
// @saber.scope(App)
protocol AppContaining {}

// @saber.scope(App)
class NetworkManager {
}
```

## User

```swift
// @saber.container(UserContainer)
// @saber.scope(User)
// @saber.dependsOn(AppContainer)
protocol UserContaining {}

// @saber.scope(User)
class UserAPI {
    
    init(networkManager: NetworkManager) {
        // ...
    }
}
```

Generated:

```swift
internal class UserContainer: UserContaining {

    internal unowned let appContainer: AppContainer

    internal init(appContainer: AppContainer) {
        self.appContainer = appContainer
    }

    internal var userAPI: UserAPI {
        let userAPI = self.makeUserAPI()
        return userAPI
    }

    private func makeUserAPI() -> UserAPI {
        return UserAPI(networkManager: self.appContainer.networkManager)
    }

}
```