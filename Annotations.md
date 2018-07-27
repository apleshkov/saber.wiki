# Annotations

There're some requirements to follow:

## Only single-line comments

```swift
// CORRECT:
// @saber.scope(App)
struct A {}

// WRONG:
/* @saber.scope(App) */
struct A {}
```

## All annotations above

```swift
// CORRECT:
// @saber.scope(App)
class A {
    // @saber.inject
    var foo: Foo!
}

// WRONG:
class A { // @saber.scope(App)    
    var foo: Foo! // @saber.inject
}
```
## One annotation per line

```swift
// CORRECT:
// @saber.scope(App)
// @saber.cached
class A {}

// WRONG:
// @saber.scope(App) @saber.cached
class A {}

// WRONG:
// @saber.scope(App) Some text on the same line breaks parsing
class A {}
```