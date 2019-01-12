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
// @saber.externals(CoolEventTracker, AwesomeLogger)
protocol AppContaining {}
```

Then to create this container you have to provide all external instances manually to its initializer.
```swift
let appContainer = AppContainer(
    coolEventTracker: CoolSDK.sharedEventTracker,
    awesomeLogger: AwesomeLogger()
)
```

# Constants as Dependencies

It's possible to provide needed constants as dependencies via externals.

Imagine there're two _string_ constants: `analyticsKey` and `filePath`. So if we try to register them as is, _Saber_ will fail to distinguish them:
```swift
// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.externals(String, String)
protocol AppContaining {}
```

Let's use `typealias`es:
```swift
typealias AnalyticsKey = String

typealias FilePath = String

// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.externals(AnalyticsKey, FilePath)
protocol AppContaining {}
```

Now we can create this container like:
```swift
let appContainer = AppContainer(
    analyticsKey: "abc123",
    filePath: "/path/to/file"
)
```

And use our externals somewhere:
```swift
// @saber.scope(App)
class MyService {
    
    // @saber.inject
    init(analyticsKey: AnalyticsKey, filePath: FilePath) {
        // ...
    }
}
```