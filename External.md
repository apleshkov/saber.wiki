Sometimes it's necessary to configure a container with some _external_ dependencies:
- environment, launch arguments, ...
- third-party object _instances_
- your object _instances_
- ...

Use the `@saber.externals(One, Two, ...)` annotation to add container externals. You can add more than one externals.

```
// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.externals(AppExternals)
protocol AppContaining {}
```

Every external is a `class` or `struct` with _instance_ properties and methods describing corresponding dependencies. Then to create a container you have to provide all external instances manually to its initializer.

Note that a property should have an __explicit__ type, because _Saber_ is unable to infer it automatically, so properties like `let env = Environment(...)` will be __ignored__. Also a method should __return__ a type. Non-returning methods will be __ignored__.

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

    // - `env` will be taken from itself
    // - `appService` is an average container service
    func bar(env: Environment, appService: AppService) -> Bar {
        return Bar(env: env, appService: appService)
    }
}
```