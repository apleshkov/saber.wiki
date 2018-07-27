# Lazy Injections

Sometimes you don't want to get an instance of a dependency in the moment of its injection.

_Saber_ considers an injection as "lazy" if it's a _lambda_ with a __return value__ and __no__ arguments: `() -> Foo`.

Every type of injection supports "laziness":
```swift
// @saber.scope(App)
class Bar {
    
    // @saber.inject
    var makeFoo: (() -> Foo)!
    
    // @saber.inject
    func set(fooFactory: () -> Foo) {
        // ...
    }
    
    init(foo: () -> Foo) {
        // ...
    }
}
```

Note that containers inject such dependencies as `{ [unowned self] in return self.dependency }`, so be careful with a container instance.

For the code above _Saber_ will generate:
```swift
internal class AppContainer: AppContaining {

    // ...

    private func makeBar() -> Bar {
        return Bar(foo: { [unowned self] in return self.foo }) // initializer
    }

    private func injectTo(bar: Bar) {
        bar.makeFoo = { [unowned self] in return self.foo } // property
        bar.set(fooFactory: { [unowned self] in return self.foo }) // method
    }

}
```