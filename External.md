Sometimes it's necessary to configure a container with some _external_ dependencies:
- environment, launch arguments, ...
- third-party object _instances_
- your object _instances_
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