_Saber_ uses annotations to get an info for building [containers](Container).

Simple rules to follow:

## Only single-line comments

```swift
// @saber.scope(App)
struct A {}

// WRONG: 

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

// WRONG: 

class A { // @saber.scope(App)    
    var foo: Foo! // @saber.inject
}
```
## One annotation per line

```swift
// @saber.scope(App)
// @saber.cached
class A {}

// WRONG: 

// @saber.scope(App) @saber.cached
class A {}

// @saber.scope(App) Any text on the same line breaks parsing
class A {}
```

## No line breaks between annotations and a declaration

```swift
// WRONG: all annotations will be ignored

// @saber.scope(App)
// @saber.cached

class A {}

// WRONG: scope will be ignored

// @saber.scope(App)

// @saber.cached
class A {}
```

## User comments

```swift
/* User text 
 */
// @saber.scope(App)
// Also here
// @saber.cached
/// Or even here
class A {}
```