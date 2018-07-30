If you use [cached services](Cached-Service) and want to be sure about resolving dependencies from different threads, add the `@saber.threadSafe` annotation to your containers.

```swift
// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.threadSafe
protocol AppContaining {}
```

_Saber_ uses recursive locks to avoid freezing.

What will be done _inside_ `lock()` & `unlock()`:
- creation and all injections
- storing inside a container