# Container

Annotations:
* `@saber.container(Name)`: name of a generated container class & its filename: `%Name%.saber.swift`
* `@saber.scope(ScopeName)`: name of a container scope. Every service should attach to a container via the same annotation (see [Service](Service))
* `@saber.threadSafe`: [optional] makes a container [thread-safe](Thread-safety)
* `@saber.dependsOn(A, B)`: [optional] comma-separated list of container [dependencies](Dependency)
* `@saber.externals(A, B)`: [optional] comma-separated list of container [externals](External)
* `@saber.imports(A, B)`: [optional] comma-separated list of additional modules to import inside a generated container file (e.g. `UIKit`), see example below.

## Simple

```swift
// @saber.container(AppContainer)
// @saber.scope(App)
protocol AppContaining {}
```

Generated:

```swift
// AppContainer.saber.swift

import Foundation

internal class AppContainer: AppContaining {

    internal init() {
    }

}
```

## Imports

```swift
// @saber.container(AppContainer)
// @saber.scope(App)
// @saber.imports(UIKit)
// ^ importing UIKit
protocol AppContaining {}
```

Generated:

```swift
import Foundation
import UIKit // imported

internal class AppContainer: AppContaining {

    internal init() {
    }

}
```