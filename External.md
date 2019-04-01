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

# Weak & Unowned Externals

_NOTE: This feature is available from 0.2.1_

By default externals are **strong** inside a container, but there are cases you don't want to retain them. _Saber_ provides such functionality by attributing externals inside the annotation as `weak` or `unowned`. Also _any_ external could be _optional_ or _force unwrapped_ and it doesn't matter what attribute you use.

- Every `weak` external is stored as `var` due to the nature of weak references. Keep in mind _Saber_ **doesn't** mark a `weak` external as optional automatically, so you have to add `?` at the end by yourself (see example below).
- Every `unowned` is stored as `let` - the same way a container stores every non-attributed (or `strong`) external.

```swift
// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.externals(weak Foo, weak Bar?, unowned Baz, unowned Qux!)
protocol AppContaining {}
```

Thus it'll be generated as:
```swift
// NOTE: `internal` is used by default and can be changed via Saber configuration
class AppContiner: AppContaining {
    internal weak var foo: Foo // WON'T compile - should be optional (see `bar`)
    internal weak var bar: Bar?
    internal unowned let baz: Baz
    internal unowned let qux: Qux!

    internal init(foo: Foo, bar: Bar?, baz: Baz, qux: Qux!) {
        self.foo = foo
        self.bar = bar
        self.baz = baz
        self.qux = qux
    }
}
```