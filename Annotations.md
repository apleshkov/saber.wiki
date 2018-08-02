_Saber_ uses annotations to get an info for building [containers](Container).

Simple rules to follow:

## Only single-line comments

```swift
// @saber.scope(App)
struct A {}
```

Wrong:
```swift
/* @saber.scope(App) */
struct A {}
```

## All annotations above

```swift
// @saber.scope(App)
class A {
    // @saber.inject
    var foo: Foo!
}
```

Wrong:
```swift
class A { // @saber.scope(App)    
    var foo: Foo! // @saber.inject
}
```
## One annotation per line

```swift
// @saber.scope(App)
// @saber.cached
class A {}
```

Wrong:
```swift
// @saber.scope(App) @saber.cached
class A {}

// @saber.scope(App) Any text on the same line breaks parsing
class A {}
```