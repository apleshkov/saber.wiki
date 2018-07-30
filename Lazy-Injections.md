There're some cases when you want to get a dependency _on demand_. For example it's too "heavy" to create, so you don't want to slow your app launch.

_Saber_ considers any injection as _lazy_ if it's a __lambda__ with a __return value__ and __no__ arguments: 
```swift
() -> Dependency
```

Every type of injection supports laziness.

```swift
// @saber.scope(App)
// @saber.cached
class UserStorage {

    init() {
        // very heavy initialization
    }
}

// @saber.scope(App)
class UserManager {
    
    // @saber.inject
    // It's better to inject via initializer,
    // but we use a property injection here
    // for the sake of demonstration how to
    // use lazy + force unwrapping
    var userStorage: (() -> UserStorage)!
    
    func userName(id: String) -> String? {
        // NOTE: UserStorage is *cached* (see above), so
        //       we don't need to store its instance here
        return userStorage().user(id: id).name
    }
}
```

Note that containers inject lazy dependencies as `{ [unowned self] in return self.dependency }`, so please be careful.