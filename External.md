Sometimes it's necessary to configure a container with some _external_ dependencies:
- environment, launch arguments, ...
- third-party object _instances_
- your object _instances_
- some constants
- ...

Use the `@saber.externals(One, Two, ...)` annotation to add container externals. You can add _more than one_ external.

```
// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.externals(AppExternals)
protocol AppContaining {}
```

Every external is a `class` or `struct` with _instance_ properties (`let` or `var`) and methods describing corresponding dependencies. Then to create a container you have to provide all external instances manually to its initializer.
```swift
AppContainer(appExternals: AppExternals())
```

What will be ignored:
- Non-instance (`static` or `class`) properties/methods will be ignored.
- Private (`private` or `fileprivate`) properties/methods will be ignored.
- No type inferring is supported, e.g. `let env = Environment(...)` will be ignored. Re-write it as `let env: Environment = Environment(...)`.
- A method should return a type. Non-returning methods will be ignored.

```swift
class AppExternals {

    let env: Environment = Environment(...)

    var userDefaults: UserDefaults {
        return UserDefaults.standard
    }
}
```

It's also possible to make externals with any needed services via instance methods:
```swift
class AppExternals {

    // ... (see above)

    // - `env` will be taken from the `AppExternals`
    // - `appService` is a service from the `AppContainer`
    func bar(env: Environment, appService: AppService) -> Bar {
        return Bar(env: env, appService: appService)
    }
}
```

# Constants as Dependencies

It's possible to provide needed constants as dependencies via externals.

Imagine there're two string constants: `analyticsKey` (a `String`) and `filePath` (a `String` too). So if we put them to an external as is, _Saber_ will fail to resolve them correctly due to the same type:
```swift
struct AppExternals {
    
    let analyticsKey: String = "..."
    
    let filePath: String = "/path/to/file"
}

// @saber.scope(App)
class MyService {
    
    // @saber.inject
    init(analyticsKey: String, filePath: String) {
        // ...
    }
}
```

One of the solution is to use `typealias`es:
```swift
typealias AnalyticsKey = String

typealias FilePath = String
```

Then we have to change the code above to use the typealiases instead of `String`:
```swift
struct AppExternals {
    
    let analyticsKey: AnalyticsKey = "..."
    
    let filePath: FilePath = "/path/to/file"
}

// @saber.scope(App)
class MyService {
    
    // @saber.inject
    init(analyticsKey: AnalyticsKey, filePath: FilePath) {
        // ...
    }
}
```

Now _Saber_ is able to distinguish our constants and a `MyService` instance will get proper values.